# Read temporary mail

Create an inbox from Discord or the dashboard. Use the dashboard's copy button
or `/tempmail address` in Discord to copy the address.

<!-- task-example:start -->
```text
/tempmail create
/tempmail check email:inbox@example.com
```
<!-- task-example:end -->

Replace the example address with your own. Select a message in the dashboard or
use `/tempmail read` with the displayed message ID. Add a label to recognize the
inbox later. **DM on new mail** is optional and sends only an inbox notification,
with no subject, sender, or preview. The dashboard keeps a short record of
expired addresses for up to 24 hours. Expired inboxes can't be opened.

See the [temporary mail command reference](/commands/tempmail).
