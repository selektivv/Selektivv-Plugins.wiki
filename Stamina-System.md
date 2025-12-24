# Stamina System

Stamina limits how long a player can wallrun continuously. When stamina is enabled, a wallrun ends after `wallrun.max_duration_ms` and stamina is depleted until the player touches the ground.

## Key Settings
- `wallrun.stamina_enabled` ù Enables stamina limiting.
- `wallrun.max_duration_ms` ù Max continuous wallrun duration.
- `wallrun.stamina_display` ù Where to show stamina: `title`, `bossbar`, or `none`.

## Display Customization
- Title:
  - `wallrun.stamina_title_format` ù Supports `{percent}` and `{bar}`.
  - `wallrun.stamina_title.fade_in`, `.stay`, `.fade_out` ù Timing in ticks.
- Bar styling:
  - `wallrun.stamina_bar.length`, `.filled`, `.empty`, `.open`, `.close`, `.bold`.
  - `wallrun.stamina_colors.*` ù ChatColor values.
- Bossbar:
  - `wallrun.stamina_bossbar_format` ù Supports `{percent}`.
  - `wallrun.stamina_bossbar.style` ù BarStyle enum.
  - `wallrun.stamina_bossbar.colors.*` ù BarColor enums.

## Player Control
Players can toggle their own stamina display without affecting others:
- `/wallrun stamina on`
- `/wallrun stamina off`

