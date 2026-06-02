```
# Music Player – spec.md

## Features
- Play/pause audio
- Show progress bar
- Display current track info
- Volume control
- Load songs dynamically

## States (Loading / Empty / Error)
- Loading
  - Show a loading indicator in `SongList` while fetching/parsing songs.
  - Disable `AudioControls` actions that require a selected/loaded track until ready.
- Empty
  - If the songs source returns 0 items, show an empty state message and keep controls disabled.
- Error
  - If songs fail to load (network / JSON parse / non-200), show an error state with a Retry action.
  - If audio fails to play (missing file, unsupported format, autoplay blocked), show an inline error near controls and keep the UI responsive.
  - Always fail softly: the app should not crash; it should remain usable for retry/selection.

## UI Components
- Header with logo + title
- SongList
- AudioControls
- ProgressBar

## UI Behavior
- SongList
  - Shows one of: loading state, error state (with Retry), empty state, or list of songs.
  - Selecting a song updates “current track info” immediately; playback starts only on user Play (unless you explicitly choose autoplay).
- AudioControls
  - Disabled states are visually obvious and reflected via `disabled` attributes where applicable.
  - Play button reflects actual state (playing/paused/loading/buffering when available).
- ProgressBar
  - While audio metadata is loading / duration unknown, show an indeterminate or 0% state and disable seeking.
  - When seeking, clamp to [0, duration] and update the UI immediately.

## API/Assets
- Songs from local JSON or streaming API

## Error Handling (Requirements)
- Songs source
  - Handle fetch errors (offline, timeout), HTTP errors (non-200), and invalid JSON/schema.
  - Validate minimum song fields: `title`, `src` (audio URL/path). Optional: `artist`, `duration`, `cover`.
  - On validation failures, treat as an error and show a user-readable message.
- Audio element
  - Handle audio events: `error`, `stalled`, `waiting`, `ended`.
  - If `audio.play()` is rejected, show a message like “Playback was blocked — press Play to start.”
- Retry
  - Retry reloads the songs source and clears prior errors once a request starts.

## Core Functions
- `playSong()`
- `pauseSong()`
- `updateProgressBar()`

## Keyboard Shortcuts
- Scope
  - Shortcuts work when the player is focused/active, but must NOT hijack typing inside inputs.
  - Provide a clear focus target (e.g., player container) so keyboard users can “enter” the player.
- Shortcuts
  - Space / K: Play/Pause
  - Left Arrow / J: Seek -5s (or -10s, choose one)
  - Right Arrow / L: Seek +5s (or +10s, choose one)
  - Up Arrow: Volume +5%
  - Down Arrow: Volume -5%
  - M: Mute/Unmute
  - Esc: Clear transient messages (errors/toasts) if shown
- Accessibility
  - Buttons remain usable with Enter/Space via native HTML behavior.
  - Announce state changes (loading/error/playing) via an `aria-live="polite"` region if implementing accessible messaging.
```

