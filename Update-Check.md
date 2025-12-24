# Update Check

Wallrun can check Modrinth for new versions.

## Settings
- `update_check.enabled` ù Master switch.
- `update_check.notify_ops_on_join` ù Notify ops when they join.
- `update_check.notify_on_startup` ù Log update info at server start.
- `update_check.channel` ù `release`, `beta`, or `alpha`.
- `update_check.project_id` ù Modrinth project id.
- `update_check.interval_minutes` ù Minimum time between checks.
- `update_check.timeout_ms` ù HTTP timeout.

## Notifications
If enabled, ops receive a chat message with the latest version and a download URL.

