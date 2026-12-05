# Shuffle Engine

How shuffle works in PixelPlayer. This was put together by reading the code, not by running the app. Line numbers are as of commit `63cb59b9`.

## TL;DR

- PixelPlayer does **not** use ExoPlayer's built-in shuffle (`shuffleModeEnabled`). It **physically reorders the queue**, so the player always plays index 0 → N in order. Code comments say this was done to fix crossfade problems: `DualPlayerEngine` needs to know which track is "next", and that is simple when queue order equals play order.
- The shuffle itself is a Fisher–Yates shuffle over integer indices, with an **anchor**, meaning one song whose position is fixed (`utils/QueueUtils.kt`).
- The order the queue had before shuffling is kept in memory in `QueueStateHolder` so that turning shuffle off can restore it.
- ExoPlayer's own shuffle flag still gets set by the notification, widget, Wear OS watch and Cast paths. A listener turns it straight back off and runs the manual shuffle instead.

## Components

| Piece | File | Role |
|---|---|---|
| Algorithm | `utils/QueueUtils.kt` | Fisher–Yates with an anchor; versions that yield to other coroutines for large queues |
| Original-order store | `presentation/viewmodel/QueueStateHolder.kt` | `originalQueueOrder` / `originalQueueName`; entry points for "shuffle all", favorites, random album or artist |
| Toggle | `presentation/viewmodel/PlaybackStateHolder.kt:921` `toggleShuffle()` | Turns shuffle on or off on a running queue, rewrites the player's timeline, debounces |
| Start playback | `presentation/viewmodel/PlaybackDispatchStateHolder.kt` | `playSongsShuffled()` (`:577`), `playSongs()` with persistent shuffle (`:498`), Quick Settings tile (`:652`) |
| UI entry | `presentation/viewmodel/PlayerViewModel.kt:2236` `toggleShuffle()` | Collects the current queue and song, then calls the state holder |
| Session sync | `PlayerViewModel.kt:1173`, `:2225`; `MediaControllerSyncStateHolder.kt:787` | Keeps the service's flag and the UI's flag in agreement |
| Service side | `data/service/MusicService.kt` `isManualShuffleEnabled`, `updateManualShuffleState()` (`:2565`) | Notification, widget and Wear buttons; saved playback snapshot |
| Preferences | `data/preferences/UserPreferencesRepository.kt:317` | `IS_SHUFFLE_ON`, `PERSISTENT_SHUFFLE_ENABLED` |
| Random sample | `data/database/MusicDao.kt:582` `getRandomSongs()` | `ORDER BY RANDOM() LIMIT :limit` |

## 1. The algorithm (`QueueUtils`)

All variants shuffle an `IntArray` of indices and then map those indices back to `Song`s. Each runs in O(n) time, and every ordering of the non-anchor songs is equally likely.

| Function | Anchor handling | Used by |
|---|---|---|
| `fisherYatesCopy(list)` | none: plain shuffle of a copy | `QueueStateHolder.createShuffledQueue` (has no callers) |
| `buildAnchoredShuffleQueue(list, anchor)` | anchor **stays at its original index** | `prepareShuffledQueue*` variants that don't suspend (no callers) |
| `buildAnchoredShuffleQueueSuspending(list, anchor, startAtZero=false)` | anchor **stays at its original index** | `toggleShuffle()`, persistent shuffle in `playSongs()` |
| `buildAnchoredShuffleQueueSuspending(list, anchor, startAtZero=true)` | anchor **moved to index 0**; the other songs follow in shuffled order | every "Shuffle" button, via `playSongsShuffled(..., startAtZero = true)` |

How the anchored shuffle works (`generateShuffleOrder`):

```
pool  = [0 .. size-1] minus anchor
shuffle(pool)                      // Fisher–Yates, i from last down to 1, j = nextInt(i+1)
order[i] = anchor  if i == anchor  // anchor keeps its slot
         = pool[k++] otherwise
```

`startAtZero` uses the same steps but builds `order = [anchor] + pool`.

The suspending versions call `yield()` every `SHUFFLE_YIELD_BATCH = 512` operations, and their callers run them on `Dispatchers.Default`. This is so that shuffling 10k+ songs doesn't freeze the UI (ANR). `app/src/test/.../utils/QueueUtilsTest.kt` checks with 10k songs that no song is lost, that the work yields, and that `startAtZero` puts the anchor first.

## 2. Starting shuffled playback (the "Shuffle" buttons)

```
Screen / tile / QueueStateHolder.shuffle*()
  └─ PlayerViewModel.playSongsShuffled(songs, name, startAtZero = true)
      └─ PlaybackDispatchStateHolder.playSongsShuffled()
          ├─ QueueStateHolder.prepareShuffledQueueSuspending()
          │     startSong = songs.random()
          │     saveOriginalQueueState(songs, name)          // unshuffle target
          │     buildAnchoredShuffleQueueSuspending(startAtZero) on Dispatchers.Default
          ├─ stablePlayerState.isShuffleEnabled = true (optimistic)
          ├─ setShuffleOn(true)                              // always written, see note 6
          └─ internalPlaySongs(shuffledQueue, startSong)
```

Where the songs come from:

- **Shuffle all / play random / Quick Settings tile:** `musicRepository.getRandomSongs(limit = 500)`, which runs SQLite `ORDER BY RANDOM()` and respects the folder filter. So "shuffle all" plays a **random sample of 500 songs**, not the whole library. This keeps memory bounded. The tile, if it gets no songs back (cold start), triggers a library sync and retries every 500 ms for up to 30 s. If the MediaController isn't connected yet, the action is queued in `pendingPlaybackAction`.
- **Favorites:** `getFavoriteSongsOnce(storageFilter)`.
- **Random album / artist:** picks `albums().random()` or `artists().random()` from the in-memory library, then loads that album's or artist's songs.
- **Screens** (Home "Your Mix", Daily Mix, Artist, Playlist, Recently Played): the list on screen, always with `startAtZero = true`.

`internalPlaySongs` plays the start song by itself right away (`setMediaItem` + `play`). It then builds the rest of the queue on a background thread and inserts it around the start song in batches of 200 (`attachPreparedQueueSegmentsIfCurrent`). With `startAtZero`, nothing goes before the start song, so every song in the list plays.

On Cast, `internalPlaySongs` sends the already-shuffled list to the Cast device via `CastTransferStateHolder.playRemoteQueue`.

## 3. Toggling shuffle on a running queue (`PlaybackStateHolder.toggleShuffle`)

Guards: a toggle already in progress is ignored, as is a toggle within `SHUFFLE_TOGGLE_COOLDOWN_MS = 400` ms of the last one finishing. `isShuffleTransitionInProgress` is set while it runs so the UI can show that it's busy.

### Cast session
No local reordering. It switches the Cast queue's repeat mode between `REPEAT_ALL` and `REPEAT_ALL_AND_SHUFFLE`, so the Cast device does the shuffling.

### Local: turning shuffle ON
1. If no original order is stored, store the current queue as the original.
2. Work out the current index: use the player's `currentMediaItemIndex` if the song at that index matches; otherwise look the song up by id; otherwise use 0.
3. `buildAnchoredShuffleQueueSuspending(currentSongs, currentIndex)`. The current song **keeps its index**, and every other song, including ones that come before it, is shuffled.
4. Apply the new order to the player without interrupting the current song (section 4).
5. Push the new queue to the UI, set `isShuffleEnabled = true`, call `play()` again if playback stopped, and save `IS_SHUFFLE_ON` **only if** persistent shuffle is on.

### Local: turning shuffle OFF
1. Save `IS_SHUFFLE_ON = false` (if persistent).
2. If there's no stored original, or the current song isn't in it, just set the flag to off and leave the queue order alone.
3. Otherwise apply `originalQueueOrder` to the player, with the current song at its index in the original order.

## 4. Rewriting the player's queue without a glitch

Reordering has to keep the current track playing; crossfade and gapless playback depend on it. There are three strategies, tried in order. Queues with more than `BULK_REPLACE_THRESHOLD = 80` items skip step 1.

1. **`reorderQueueInPlace`:** only works if the player's items and the new list contain exactly the same ids (compared as a multiset). It walks the target order and calls `moveMediaItem` for each song that's out of place. Each call is a separate cross-process call (IPC) to the player, which is why large queues skip it.
2. **`buildQueueSegments` + `replacePlayerQueuePreservingCurrent`:** builds `MediaItem`s for the songs before and after the current index on a background thread. Then it calls `replaceMediaItems(0, cur)` and `replaceMediaItems(cur+1, count)` on `dualPlayerEngine.masterPlayer`, leaving the current item alone. It checks that `currentMediaItemIndex == cur` afterwards.
3. **`buildQueueReplacement` + `replacePlayerQueue`:** a single `setMediaItems(items, targetIndex, currentPosition)` call that reuses the current `MediaItem` object, then resumes if playback was running. This always works, but it can be heard.

Steps 2 and 3 talk to the engine's master player directly instead of going through the `MediaController`. This avoids `TransactionTooLargeException` (the IPC message being too big) on large queues.

## 5. Keeping the shuffle flag in sync across processes

ExoPlayer's own flag is kept **off**. The real state is `StablePlayerState.isShuffleEnabled` in the UI process, which `MusicService.isManualShuffleEnabled` mirrors.

```
UI toggle ──► PlaybackStateHolder (reorder + isShuffleEnabled)
                │ (PlayerViewModel collects isShuffleEnabled)
                ▼
        syncShuffleStateWithSession(enabled)
                │ custom command SET_SHUFFLE_STATE
                ▼
MusicService.updateManualShuffleState(broadcast = false)
     isManualShuffleEnabled = enabled; player.shuffleModeEnabled = enabled
                │ (onShuffleModeEnabledChanged reaches the controller)
                ▼
MediaControllerSyncStateHolder: if true → set it back to false
     (the UI state is already true, so it doesn't toggle again)

Notification / widget / Wear button ──► MusicService
     TOGGLE_SHUFFLE / SHUFFLE_ON / SHUFFLE_OFF / PlayerActions.SHUFFLE
     → updateManualShuffleState(broadcast = true)
     → broadcast SET_SHUFFLE_STATE ──► PlayerViewModel.mediaControllerListener
           if enabled != UI state → toggleShuffle()   (does the real reorder)
```

Other places:

- **Startup:** if persistent shuffle is on, both `PlayerViewModel` (`:1669`) and `MusicService` (`:548`) load `IS_SHUFFLE_ON` into their flag. Once the controller connects, the ViewModel sends its state to the service.
- **Playback snapshot** (`MusicService` `:1725`, `:1795`): `shuffleEnabled` is saved along with the queue, which is already in shuffled order. On restore the service sets `player.shuffleModeEnabled = false` and restores only the manual flag.
- **`DualPlayerEngine`** copies `shuffleModeEnabled` to the incoming player during a crossfade (`:1414`) and when it rebuilds the player (`:950`). Normally that value is `false`.
- **Cast hand-off:** local → Cast maps `localPlayer.shuffleModeEnabled` to `REPEAT_ALL_AND_SHUFFLE` (`CastTransferStateHolder.kt:562`). Cast → local sets `shuffleModeEnabled = queueData.isShuffleEnabled` (`:1164`), which the controller listener then turns into a manual toggle.
- **Wear OS:** buttons that control the phone send `TOGGLE_SHUFFLE` to the phone's session. Playback local to the watch (`wear/.../WearLocalPlayerRepository.kt:402`) uses ExoPlayer's built-in shuffle, because the watch has no crossfade engine.

## 6. Persistent shuffle

`PERSISTENT_SHUFFLE_ENABLED` (a setting) controls whether shuffle stays on from one queue to the next:

- **Off (default):** `playSongs()` resets `isShuffleEnabled = false` every time a new list starts playing, and toggling doesn't save `IS_SHUFFLE_ON`.
- **On:** if shuffle is on when the user taps a song, `playSongs()` shuffles the new list with the tapped song **anchored at its original index** (not `startAtZero`), and the shuffle state survives app restarts.

## 7. Observations and possible issues

These come from reading the code and have not been reproduced on a device.

1. **When the anchor keeps its original index, part of the queue is skipped going forward.** Both `toggleShuffle()` and persistent shuffle in `playSongs()` keep the current song where it was and shuffle every other song into any position. Example: tap song #30 of a 50-song album with persistent shuffle on. Playback starts at index 30, so only 19 songs come after it. The other 30 are now *before* it and only play if repeat-all wraps around or the user goes back. The same happens when turning shuffle on mid-queue. The "Shuffle" buttons don't have this problem because they use `startAtZero = true`. A fix could be an anchored shuffle that only reorders the songs after the current one (or moves the current song to index 0) for these two paths.
2. **The original order isn't updated when the queue is edited.** `setOriginalQueueOrder` / `saveOriginalQueueState` are only called by `playSongs()`, `prepareShuffledQueue*()` and the toggle (and the toggle only when nothing is stored). `addSongToQueue`, `addSongNextToQueue`, removals and drag-reorders never update it. After such an edit, turning shuffle off ends in fallback 3 (`setMediaItems(originalQueue)`), which **drops songs that were added and brings back songs that were removed**. Also, because `playSongs()` always stores an original, the toggle's "store the current queue if nothing is stored" branch almost never runs. So turning shuffle on after editing the queue still records the queue as it was when playback started.
3. **Turning shuffle off on queues over 80 items uses the wrong index in step 2.** `replacePlayerQueuePreservingCurrent(originalIndex, …)` keeps the player's item at `originalIndex`. While shuffled, though, the current song sits at its *shuffled* index, and `originalIndex` holds some other song. The current track can end up inside a replaced range, so the player may briefly jump to another track. The check after the replace then fails and step 3 restores the queue, but the audio may already have glitched. `buildQueueSegments` only checks that the song is at that index in the *new* list, not in the player. (Turning shuffle on is fine: the anchor keeps its index, so the two match.)
4. **"Shuffle all" plays 500 songs.** `SHUFFLE_SAMPLE_LIMIT = 500` and the tile's `limit = 500` cap the queue. Libraries larger than that never get a full shuffle.
5. **The Cast toggle and the local flag can disagree.** On Cast, `toggleShuffle` only changes the receiver's repeat mode and never updates `isShuffleEnabled`. `cycleRepeatMode()` maps `REPEAT_ALL_AND_SHUFFLE` to `REPEAT_OFF`, so cycling repeat also turns Cast shuffle off.
6. **Shuffle buttons save `IS_SHUFFLE_ON` even when persistent shuffle is off.** `playSongsShuffled` always calls `setShuffleOn(true)`, while `toggleShuffle` only does so when persistent shuffle is on. This is harmless today, because `IS_SHUFFLE_ON` is only read when persistent shuffle is on, but it is inconsistent.
7. **Unused code.** `QueueStateHolder.createShuffledQueue`, `prepareShuffledQueue`, `prepareShuffledQueueWithStart`, `clearOriginalQueue` and `getOriginalQueueForRestore` have no callers outside the class, so the stored original order is never cleared.
