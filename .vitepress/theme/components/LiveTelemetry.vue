<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref } from 'vue'

type Provider = { name: string; status: string; detail?: string; checkedAt?: number }
type GatewaySample = { time: number; ping: number | null }
type Incident = { name: string; startedAt: number; endedAt: number | null }
type Status = {
  status: string
  checkedAt: string
  discord: { connected: boolean; gatewayPingMs: number | null; gatewaySampledAt?: number | null }
  database: { status: string }
  providers: Provider[]
  lastSuccessfulChecks?: Record<string, number>
  incidents?: Incident[]
  gatewayHistory?: GatewaySample[]
}

const status = ref<Status | null>(null)
const samples = ref<GatewaySample[]>([])
const hoveredTime = ref<number | null>(null)
const reportTime = ref<number | null>(null)
const unavailable = ref(false)
const loading = ref(false)
let timer: ReturnType<typeof setInterval> | undefined
let retry: ReturnType<typeof setTimeout> | undefined
let cancelled = false

const pollMs = 30_000
const windowMs = 10 * 60_000
const maxConnectionGapMs = 90_000
const cacheKey = 'june:gateway-history:v2'
const latestSample = computed(() => samples.value.filter(sample => sample.ping !== null).at(-1))
const chart = computed(() => {
  const readings = samples.value.filter((sample): sample is { time: number; ping: number } => sample.ping !== null)
  const end = reportTime.value
  if (end === null) return null
  const start = Math.min(readings[0]?.time ?? end, end - 120_000)
  const low = readings.length ? Math.min(...readings.map(sample => sample.ping)) : null
  const high = readings.length ? Math.max(...readings.map(sample => sample.ping)) : null
  const bottom = Math.max(0, Math.floor(((low ?? 0) - 20) / 20) * 20)
  const top = Math.max(bottom + 60, Math.ceil(((high ?? 0) + 20) / 20) * 20)
  const ticks = low === null ? [] : [bottom, Math.round((bottom + top) / 2), top]
  const y = (ping: number) => (top - ping) / (top - bottom) * 100

  const points = readings.map(sample => ({
    ...sample,
    x: (sample.time - start) / (end - start) * 100,
    y: y(sample.ping)
  }))
  const byTime = new Map(points.map(point => [point.time, point]))
  const segments: (typeof points)[] = []
  let segment: typeof points = []
  for (const sample of samples.value) {
    const point = byTime.get(sample.time)
    const last = segment.at(-1)
    if (!point || (last && point.time - last.time > maxConnectionGapMs)) {
      if (segment.length) segments.push(segment)
      segment = []
    }
    if (point) segment.push(point)
  }
  if (segment.length) segments.push(segment)
  const bridges = segments.slice(1).flatMap((segment, index) => {
    const from = segments[index].at(-1)!
    const to = segment[0]!
    return to.time - from.time <= maxConnectionGapMs ? [{ from, to }] : []
  })
  const latest = points.at(-1)
  return {
    start, end, low, high, points, latest, bridges,
    yTicks: ticks.reverse().map(value => ({ value, top: y(value) })),
    xTicks: [start, start + Math.round((end - start) / 2), end],
    lines: segments.filter(part => part.length > 1).map(part => part.map(point => `${point.x},${point.y}`).join(' '))
  }
})

const activePoint = computed(() => chart.value?.points.find(point => point.time === hoveredTime.value) ?? chart.value?.latest)
function hoverChart(event: PointerEvent) {
  if (!chart.value?.points.length || !(event.currentTarget instanceof Element)) return
  const bounds = event.currentTarget.getBoundingClientRect()
  if (!bounds.width) return
  const x = (event.clientX - bounds.left) / bounds.width * 100
  const nearest = chart.value.points.reduce((best, point) => Math.abs(point.x - x) < Math.abs(best.x - x) ? point : best)
  hoveredTime.value = nearest.time
}

function axisTime(time: number, range: number) {
  return new Date(time).toISOString().slice(11, range < 240_000 ? 19 : 16)
}

function mergeSamples(recent: GatewaySample[], reference: number) {
  const byTime = new Map<number, GatewaySample>()
  for (const sample of [...samples.value, ...recent]) {
    if (sample && Number.isSafeInteger(sample.time) && sample.time >= reference - windowMs && sample.time <= reference &&
        (sample.ping === null || (Number.isSafeInteger(sample.ping) && sample.ping >= 0))) {
      if (sample.ping !== null || !byTime.has(sample.time)) byTime.set(sample.time, sample)
    }
  }
  samples.value = [...byTime.values()].sort((a, b) => a.time - b.time)
}

function updateSamples(result: Status) {
  const time = Date.parse(result.checkedAt)
  const { gatewayPingMs: ping, gatewaySampledAt: sampledAt } = result.discord
  const incoming = Array.isArray(result.gatewayHistory) ? [...result.gatewayHistory] : []
  if (result.discord.connected && typeof ping === 'number' && Number.isSafeInteger(ping) && ping >= 0) {
    if (typeof sampledAt === 'number') incoming.push({ time: sampledAt, ping })
    else if (sampledAt === undefined && !incoming.some(sample => sample?.ping === ping) && latestSample.value?.ping !== ping)
      incoming.push({ time, ping })
  } else if (!result.discord.connected) {
    incoming.push({ time, ping: null })
  }
  reportTime.value = time
  mergeSamples(incoming, time)
  try { sessionStorage.setItem(cacheKey, JSON.stringify(samples.value)) } catch {}
}

const ping = computed(() => unavailable.value || !status.value?.discord.connected ? null : status.value.discord.gatewayPingMs)
const headline = computed(() => {
  if (unavailable.value) return 'Status feed unavailable'
  if (!status.value) return 'Checking bot status'
  if (!status.value.discord.connected) return 'Discord gateway disconnected'
  if (status.value.status !== 'operational' || status.value.providers.some(provider => provider.status === 'unavailable' || provider.status === 'degraded'))
    return 'Service degraded'
  return 'Bot operational'
})

const names: Record<string, string> = { stalwart_jmap: 'Temporary mail', cobalt: 'Media processing', virustotal: 'VirusTotal' }
const label = (name: string) => names[name] || name
const date = (timestamp: number | string) => new Date(timestamp).toISOString()
const displayDate = (timestamp: number | string) => `${date(timestamp).slice(0, 10)} ${date(timestamp).slice(11, 19)} UTC`
const stateLabel = (state: string) => ({ operational: 'Operational', unavailable: 'Unavailable', degraded: 'Degraded', standby: 'Standby' }[state] || state)
function lastSuccessful(provider: Provider) {
  return status.value?.lastSuccessfulChecks?.[provider.name] ||
    (provider.status === 'operational' ? provider.checkedAt : undefined)
}

async function fetchStatus() {
  if (loading.value) return
  clearTimeout(retry)
  loading.value = true
  try {
    for (const endpoint of ['https://june.4ofl.dev/api/status', '/v1/status']) {
      try {
        const response = await fetch(endpoint, { headers: { Accept: 'application/json' }, signal: AbortSignal.timeout(8000) })
        if (!response.ok && response.status !== 503) continue
        const result: Status = await response.json()
        if (!result.discord || !result.database || !Array.isArray(result.providers) || !Number.isFinite(Date.parse(result.checkedAt))) continue
        if (cancelled) return
        status.value = result
        unavailable.value = false
        updateSamples(result)
        return
      } catch {
        // Try the same-origin endpoint when the main API is unreachable.
      }
    }
    if (!cancelled) {
      unavailable.value = true
      retry = setTimeout(fetchStatus, 12_000)
    }
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  reportTime.value = Date.now()
  try {
    const cached = JSON.parse(sessionStorage.getItem(cacheKey) || '[]')
    if (Array.isArray(cached)) mergeSamples(cached, reportTime.value)
  } catch {}
  void fetchStatus()
  timer = setInterval(fetchStatus, pollMs)
})
onUnmounted(() => {
  cancelled = true
  clearInterval(timer)
  clearTimeout(retry)
})
</script>

<template>
  <section class="telemetry" aria-label="June bot status">
    <header class="status-top">
      <div class="status-summary">
        <span class="status-dot" :class="{ online: !unavailable && status?.status === 'operational' && headline === 'Bot operational' }" aria-hidden="true"></span>
        <div>
          <strong>{{ headline }}</strong>
          <p v-if="status">Last status report <time :datetime="status.checkedAt">{{ displayDate(status.checkedAt) }}</time></p>
        </div>
      </div>
      <button type="button" :disabled="loading" @click="fetchStatus">{{ loading ? 'Checking…' : 'Refresh' }}</button>
    </header>

    <div class="status-graph">
      <div class="graph-heading">
        <span>Discord gateway latency</span>
        <strong>{{ ping === null ? '—' : Math.round(ping) + ' ms' }}</strong>
      </div>
      <div class="chart-frame">
        <div class="axis-values" aria-hidden="true">
          <span v-for="tick in chart?.yTicks || []" :key="tick.value" :style="{ top: tick.top + '%' }">{{ tick.value }} ms</span>
        </div>
        <div class="chart-plot" @pointermove="hoverChart" @pointerleave="hoveredTime = null">
          <svg
            viewBox="0 0 100 100"
            preserveAspectRatio="none"
            role="img"
            :aria-label="chart?.low != null ? `Measured gateway latency from ${displayDate(chart.start)} to ${displayDate(chart.end)}, ${chart.low} to ${chart.high} milliseconds${chart.bridges.length ? '. Dashed lines connect readings across brief gaps' : ''}` : 'No gateway latency recorded in this window'"
          >
            <line v-for="tick in chart?.yTicks || []" :key="tick.value" x1="0" x2="100" :y1="tick.top" :y2="tick.top" class="gridline" />
            <path v-if="!chart?.yTicks.length" d="M0 0H100 M0 50H100 M0 100H100" class="gridline" />
            <line v-if="hoveredTime !== null && activePoint" :x1="activePoint.x" :x2="activePoint.x" y1="0" y2="100" class="chart-cursor" />
            <line v-for="{ from, to } in chart?.bridges || []" :key="to.time"
              :x1="from.x" :y1="from.y" :x2="to.x" :y2="to.y" class="plot-bridge" />
            <polyline v-for="line in chart?.lines || []" :key="line" :points="line" class="plot-line" />
          </svg>
          <span v-for="point in chart?.points || []" :key="point.time" class="plot-point" aria-hidden="true"
            :style="{ left: point.x + '%', top: point.y + '%' }"></span>
          <span v-if="activePoint" class="plot-point current-point" aria-hidden="true"
            :style="{ left: activePoint.x + '%', top: activePoint.y + '%' }"></span>
        </div>
        <div v-if="chart" class="axis-times" aria-hidden="true">
          <span v-for="time in chart.xTicks" :key="time">{{ axisTime(time, chart.end - chart.start) }}</span>
        </div>
      </div>
      <p v-if="chart?.bridges.length" class="chart-gap-key">Dashed lines connect readings across brief gaps.</p>
      <p v-if="unavailable" class="chart-caption">
        Status feed unavailable. {{ latestSample ? 'Showing the readings already collected.' : 'Retrying…' }}
      </p>
      <p v-else-if="activePoint" class="chart-caption">
        {{ hoveredTime === null ? 'Last recorded heartbeat' : 'Selected heartbeat' }}:
        {{ activePoint.ping }} ms at <time :datetime="date(activePoint.time)">{{ displayDate(activePoint.time) }}</time>
      </p>
      <p v-else>{{ status ? 'No Discord heartbeat has been recorded in this window.' : 'Loading gateway history…' }}</p>
    </div>

    <div class="status-details">
      <div>
        <h3>Providers</h3>
        <p v-if="!status?.providers.length">Provider data is unavailable.</p>
        <ul>
          <li v-for="provider in status?.providers || []" :key="provider.name">
            <strong>{{ label(provider.name) }}</strong>
            <span>{{ stateLabel(provider.status) }}</span>
            <small v-if="lastSuccessful(provider)">Last successful check {{ displayDate(lastSuccessful(provider)!) }}</small>
            <small v-else>Successful check pending</small>
          </li>
        </ul>
      </div>
      <div>
        <h3>Recent incidents</h3>
        <p v-if="status?.incidents === undefined">Incident history is unavailable.</p>
        <p v-else-if="!status.incidents.length">No recent provider incidents recorded.</p>
        <ul v-else>
          <li v-for="incident in status.incidents" :key="incident.name + incident.startedAt">
            <strong>{{ label(incident.name) }}</strong>
            <span>{{ incident.endedAt ? 'Recovered' : 'Ongoing outage' }}</span>
            <small>Started {{ displayDate(incident.startedAt) }}</small>
            <small v-if="incident.endedAt">Recovered {{ displayDate(incident.endedAt) }}</small>
          </li>
        </ul>
      </div>
    </div>
  </section>
</template>

<style scoped>
.telemetry { border: 1px solid var(--vp-c-divider); border-radius: 14px; overflow: hidden; background: var(--vp-c-bg-soft); }
.status-top, .graph-heading { display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: .75rem 1rem; }
.status-top, .status-graph, .status-details { padding: 1rem 1.2rem; }
.status-summary { display: flex; align-items: flex-start; min-width: 0; gap: .65rem; }
.status-summary p, .status-graph p, .status-details p { margin: .25rem 0 0; color: var(--vp-c-text-2); font-size: .8rem; }
.status-dot { width: .55rem; height: .55rem; flex: none; margin-top: .48rem; border-radius: 50%; background: var(--vp-c-warning-1); }
.status-dot.online { background: var(--vp-c-green-1); }
.status-top button { border: 1px solid var(--vp-c-divider); border-radius: .4rem; padding: .2rem .65rem; font-size: .8rem; }
.status-top button:disabled { opacity: .65; }
.status-graph, .status-details { border-top: 1px solid var(--vp-c-divider); }
.graph-heading strong { font-variant-numeric: tabular-nums; }
.chart-frame {
  display: grid;
  grid-template-columns: max-content minmax(0, 1fr);
  gap: .65rem .8rem;
  margin: 1rem 0 .75rem;
  padding-inline-end: .35rem;
}
.axis-values { position: relative; min-width: 3.5rem; }
.axis-values span { position: absolute; right: 0; transform: translateY(-50%); white-space: nowrap; }
.axis-values, .axis-times { font-size: .72rem; font-variant-numeric: tabular-nums; color: var(--vp-c-text-2); }
.axis-times { grid-column: 2; display: flex; justify-content: space-between; }
.chart-plot { position: relative; height: clamp(6rem, 15vw, 8rem); }
.chart-plot svg { display: block; width: 100%; height: 100%; overflow: visible; }
.gridline, .chart-cursor { stroke: var(--vp-c-divider); vector-effect: non-scaling-stroke; }
.chart-cursor { stroke-dasharray: 3 3; stroke: var(--vp-c-text-2); }
.plot-line { fill: none; stroke: var(--vp-c-green-1); stroke-width: 2; vector-effect: non-scaling-stroke; stroke-linejoin: round; }
.plot-bridge { stroke: var(--vp-c-green-1); stroke-width: 2; stroke-dasharray: 4 4; opacity: .65; vector-effect: non-scaling-stroke; }
.status-graph .chart-gap-key { font-size: .72rem; }
.plot-point { position: absolute; pointer-events: none; width: 4px; height: 4px; border-radius: 50%; transform: translate(-50%, -50%); background: var(--vp-c-green-1); }
.current-point { width: 8px; height: 8px; box-shadow: 0 0 0 2px var(--vp-c-bg-soft); }
.status-graph .chart-caption { min-height: 1.4em; }
.status-details { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 1rem 2rem; }
.status-details h3 { margin: 0 0 .5rem; font-size: .9rem; }
.status-details ul { list-style: none; margin: 0; padding: 0; }
.status-details li { display: flex; flex-wrap: wrap; align-items: baseline; justify-content: space-between; gap: .15rem .75rem; padding: .45rem 0; font-size: .82rem; }
.status-details small { width: 100%; color: var(--vp-c-text-2); }
@media (max-width: 560px) { .status-details { grid-template-columns: 1fr; } .status-top, .status-graph, .status-details { padding: .85rem; } }
</style>
