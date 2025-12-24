# Configuration

Global configuration lives in `src/main/resources/config.yml` (runtime copy in the plugin data folder). Player overrides are stored in `players.yml`.

## Core Movement
- `wallrun.speed` ù Horizontal speed while wallrunning.
- `wallrun.push` ù Push amount away from the wall while wallrunning.
- `wallrun.wall_check_distance` ù How far to check for a wall beside the player.
- `wallrun.move_threshold_sq` ù Minimum movement length to consider as moving.
- `wallrun.dir_threshold_sq` ù Minimum direction length required for normalization.
- `wallrun.forward_dot_threshold` ù Dot threshold to treat movement as forward.

## Timing
- `wallrun.sprint_jump_window_ms` ù Time window after sprint jump to start wallrun.
- `wallrun.move_grace_ms` ù Grace period after stopping forward input.
- `wallrun.wallrun_jump_cooldown_ms` ù Cooldown after walljump before wallrun resumes.
- `wallrun.max_duration_ms` ù Maximum continuous wallrun duration (stamina).
- `wallrun.fall_damage_grace_ms` ù Time after wallrun where fall damage is cancelled.

## Stamina
- `wallrun.stamina_enabled` ù Enables stamina limiting.
- `wallrun.stamina_display` ù Display mode: `title`, `bossbar`, or `none`.
- `wallrun.stamina_title_format` ù Title format with `{percent}` and `{bar}`.
- `wallrun.stamina_bossbar_format` ù Bossbar format with `{percent}`.
- `wallrun.stamina_title.fade_in` / `stay` / `fade_out` ù Title timing (ticks).
- `wallrun.stamina_bar.*` ù Character bar styling (length, filled, empty, open, close, bold).
- `wallrun.stamina_colors.*` ù ChatColor settings for title display.
- `wallrun.stamina_bossbar.*` ù Bossbar style and colors.

## Walljump
- `wallrun.jump_boost_y` ù Upward boost on walljump.
- `wallrun.wallrun_jump_push` ù Horizontal push on walljump.

## Re-grab Prevention
- `wallrun.regrab_radius` ù Radius where re-grabbing the same wall is blocked.
- `wallrun.same_wall_dot` ù Dot threshold to decide if two walls are the same.

## Sounds
- `sounds.enabled` ù Master switch for wallrun sounds.
- `sounds.wallrun_start.*` ù Sound name, volume, pitch for wallrun start.
- `sounds.wallrun_jump_main.*` ù Sound name, volume, pitch for the main walljump sound.
- `sounds.wallrun_jump_accent.*` ù Sound name, volume, pitch for the accent walljump sound.

## Particles
- `particles.wallrun_jump.type` ù Particle enum name.
- `particles.wallrun_jump.count` ù Particle count.
- `particles.wallrun_jump.offset_x/y/z` ù Spawn spread offsets.
- `particles.wallrun_jump.speed` ù Particle speed.

## Update Check
- `update_check.enabled` ù Enables Modrinth update checks.
- `update_check.notify_ops_on_join` ù Notify ops when they join.
- `update_check.notify_on_startup` ù Log update info at server start.
- `update_check.channel` ù Channel: `release`, `beta`, or `alpha`.
- `update_check.project_id` ù Modrinth project id.
- `update_check.interval_minutes` ù Minimum time between checks.
- `update_check.timeout_ms` ù HTTP timeout for update checks.

## Player Overrides
Per-player overrides are stored in `players.yml`:
- Overrides apply only to that player.
- Reset per player via `/wallrun config self reset` or `/wallrun config player reset`.
- If a per-player override matches the global value, the override is removed.

