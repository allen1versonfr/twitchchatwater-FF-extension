# Changelog

## 3.10.2

- **Fixed 7TV channel emotes never loading on big channels.** 7TV's v3 API sends a channel's whole emote set with every
  image variant (2+ MB for a 1000-emote channel) and often took 15–40 seconds, or gave up with a 504. The extension stopped
  waiting after 10 seconds, so the lookup failed every time and the retry added in 3.10.0 couldn't help. Channel emotes
  now come from 7TV's v4 API, which returns only the fields the extension uses (about 140 KB) in a few seconds. v3 is
  kept as a fallback, and 7TV requests now wait up to 60 seconds.

## 3.10.1

- **Fixed streams getting muted on their own.**
  - Remembering each channel's volume also saved mutes Twitch made by itself (for example when Firefox blocks autoplay
    with sound), so that channel opened muted on every later visit. Now only changes you make are remembered, and only
    the volume level comes back, never "muted" (this also clears mutes saved by mistake before).
  - Middle-clicking a link or button over the player (to open it in a new tab) no longer mutes the stream.
  - With stable volume, the compressor, boost or mono on, the stream could go silent (while the player said unmuted) if
    Firefox paused the add-on's audio, for example when you switched headphones. It now starts again right away.

## 3.10.0

- **Fixed 7TV emotes that stopped working.** Emote lists are refreshed every 10 minutes; if 7TV (or Twitch's channel
  lookup) didn't answer during a refresh, the channel's 7TV emotes were replaced by an empty list and every emote turned
  back into plain text, and the open page never picked them up again. Now a failed refresh keeps the emotes you had and
  tries again a minute later; a failed first load is retried after 10 seconds; global and personal emote lookups that
  fail are retried instead of being remembered as "no emotes"; and each open chat checks once a minute that its emotes
  match and repairs itself if it missed an update.
- **A roomier, easier-to-navigate menu.**
  - Settings now opens on a list of categories (Alerts & read aloud, Chat, Emotes, Highlights & filters, Player & audio,
    Moderation, Auto-claim, Nametag paints, Watch time, Sync & data), each with an icon and a summary of what's inside.
    Pick one to see just its options, with a back button. In a full tab the categories stay in a sidebar.
  - The old Chat tab is gone: its options are in Settings with everything else, and one search box finds any of them
    (with the category it's in).
  - Fewer, bigger tabs with icons: People, Activity, Pins, Paints, Settings. Status moved to the header, with a green
    dot when chat is being read.
  - Wider popup, options shown as cards with more space between them and easier-to-read descriptions.

## 3.9.0

**Pins**
- **Fixed missed pins.** Pinned messages are now read from Twitch's own data behind the pinned card (the message, who
  sent it and who pinned it), so pins are caught even when the card is collapsed, truncated or stacked behind a poll or
  hype train. The old text reading is kept as a fallback, pinned cards are no longer mistaken for chat rows, and new
  pins are noticed within a moment instead of every few seconds. Hype Chats are also saved from the chat connection.
- Each pin shows how long it stayed up ("Pinned for 50 min") or "Pinned now"; Hype Chats are labeled.
- **📌 button in chat** (next to the chat settings) lists this channel's pins without leaving Twitch.
- **Export** the pinned history (or just what your search/filter shows) as a text file.

**Stable volume**
- Loudness is measured the way loudness meters do (bass counts less, presence a bit more), so it matches what you hear.
- Sudden very loud moments (jump scares, alert sounds) are turned down at once instead of over a second.
- Each channel's settled level is remembered, so a new stream, a refresh or your next visit starts at the right volume.

**Read aloud**
- New "When the Twitch tab isn't in view" option (another tab, minimized, or another app).
- Emote names are left out by default ("hype KEKW KEKW" is read as "hype"; emote-only messages are skipped); turn on
  "Read emote names" to hear them.
- "Say who wrote it" can be turned off; the channel is only said when it changes.
- The same message is never read twice within a minute.

## 3.8.0

- **Stable volume** (Settings → Player & audio, or the player's 🎚 menu): evens out loud and quiet moments so you don't
  have to keep adjusting the volume. Loud jumps are pulled down within a fraction of a second (a limiter catches the first
  instant), quiet parts are raised gently after a short hold, silence is never boosted, and your own volume slider keeps
  working. Gentle / Normal / Strong; the 🎚 menu shows the adjustment live. Off by default.
- **Read aloud** (Settings → Read aloud): text-to-speech for highlighted messages, by default only while Firefox isn't
  in focus. Optionally also watchlist messages and @mentions/replies. Choose the voice, speed and volume, and test it.
  Links are read as "link" and emote spam is collapsed; if messages pile up it skips to the newest.
- **Pins tab**: a history of pinned chat messages. Messages pinned in Twitch chat are saved automatically, and you can
  pin any message yourself (right-click → Pin this message). Search, filter by channel or by who pinned it, copy, jump
  back to the message, remove, clear. Stored only on this computer.

## 3.7.0

- **Emote suggestions learn from you.** `;`, as-you-type, Tab completion and emote-menu search now rank by:
  what you send (recent use counts more, old use slowly fades), what you send **in this channel**, which emote you
  picked for what you typed (pick KEKHeim after typing `ke` and it comes first for `ke` next time), and what chat is
  spamming right now. Each suggestion says why: "your pick", "used 6× here", "used 20×", "popular in chat".
  Everything stays on this computer; Reset emote usage clears it.
- **Emote-only chat:** Twitch's servers only accept Twitch emotes from viewers there, so 7TV/BTTV/FFZ emotes can't be
  sent by any extension. Suggestions now put Twitch emotes first and mark the others "won't send in emote-only", and the
  emote-spam button only offers emotes you can send. **Moderators and the broadcaster** are exempt from emote-only, so
  for them 7TV emotes and the duplicate-message bypass keep working as normal.

## 3.6.0

- **Bypass duplicate message check** (like 7TV): send the same message again within 30 seconds. Every other repeat
  gets an invisible character at the end so Twitch accepts it. Works with Enter and the Chat button. It's skipped in
  emote-only chat, where Twitch would reject the invisible character as text (the emote-spam button now does the
  same). On by default; Chat → Emotes → Bypass duplicate message check.
- **Suggest emotes as you type** (like 7TV): matching emotes pop up for every word, no `;` needed. Tab inserts the
  highlighted one, ↑/↓ pick, Esc hides them for that word, and Enter still sends your message as typed. Off by
  default; Chat → Emotes → Suggest emotes as you type. Commands (`/ban …`) and @mentions are left alone.

## 3.5.2

- **Fixed VOD unmute not working.** It now also listens on Twitch's newer video hosts (twitchcdn.net and others), works
  for requests from Twitch's player worker, swaps every muted segment right away instead of checking each stretch
  first, and restores fMP4 VODs' muted init segment too. Originals that are already gone still fall back to the muted
  audio. Turn on Debug logging (Settings → Data) to see what it restored in the add-on's console.
- Needs permission for the extra Twitch video hosts, so Firefox asks once when updating.

## 3.5.1

- **Easier settings**: a search box on the Chat and Settings tabs filters every option as you type (press `/` to jump
  to it), and points you to matches on the other tab. Section chips at the top jump straight to a section, and every
  section folds open or closed with one click (remembered), plus Collapse all / Expand all.
- **VOD unmute is now in Settings**, in its own **VODs** section, next to **Player & audio** (moved from the Chat tab).
- A dismissible **"New in this version"** card links to the new options, which carry a **New** tag.
- Clearer section names: **Watchlist alerts** and **Watchlist highlight**.

## 3.5.0

- **VOD unmute**: muted parts of VODs play with their original audio when Twitch still has the unmuted segments
  (usually within about a day of the stream). The first segment of each muted stretch is checked before swapping, and
  any swapped segment that fails to load falls back to the muted one, so playback never breaks. On by default
  (Player → Unmute VODs). Needs new permissions to read Twitch's VOD playlists on its video CDNs (CloudFront, Akamai, ttvnw).
- **Emote suggestions now open with `;`** instead of `:` (type `;kek`, or just `;` for your most used emotes).
- **Spam popup opacity**: new slider in settings, from almost clear to solid. The popup turns solid while you hover it.

## 3.4.3

- **Personalized emote autocomplete:** typing `:` opens suggestions for your most-used emotes, ranked from your own emote usage history.
- Continue typing after the colon to filter suggestions; matching emotes are prioritized by how often you use them, with usage counts shown beside them.
- New installs without usage history fall back to favorites and recently used emotes.
- Uses the existing emote autocomplete setting and local usage statistics; no new permissions or external services.


## 3.4.2

- Stabilized the emote-spam popup by reusing its rows instead of rebuilding the interface on every chat message.
- Kept popup position synchronized with chat input while scrolling, resizing, and returning to the tab; constrained its height so it stays compact and scrollable when space is limited.
- Retained usable emote image URLs when Twitch's first DOM pass has no image source.
- Refreshed suggestions when any active spam wave expires and cleared stale suggestions when the feature is toggled off.
- Verified the chat editor actually clears before reporting a burst as sent; when Twitch rejects or disables sending, the text remains available for manual recovery.
- Automated tests pass. Live Twitch chat behavior still requires a real-browser check.


## 3.4.1

- **Smarter "Join in on emote spam" suggestions**: refreshes as the chat wave changes and shows up to three currently active emotes, ranked by activity, participation, and recency.
- **Compact one-click sending**: select an emote suggestion to send a burst without a separate Send button. Burst size is based on observed spam and capped to avoid oversized messages.
- Suggestions expire when the spam wave fades, and the popup uses a more compact, less intrusive layout.
- Added tests for active-suggestion ranking, expiry, duplicate handling, and login normalization.

## 3.4.0

- **Join in on emote spam** now shows up to **3 emotes** at once (newest on top), each with its own Send button.
- **Send as often as you like**: the button stays after you press it and counts how many times you sent it.
  Repeats get an invisible character at the end so Twitch doesn't block them as duplicate messages.
  The box closes 12 seconds after the last spam or click.

## 3.3.0

- **Deleted messages Twitch removes from chat come back**: when a moderator deletes a message or times someone out and
  Twitch takes the line out of chat entirely (or never draws it, because it was deleted within a split second or while
  chat was paused), the add-on puts it back where it was, marked "deleted" or "timed out", with links still clickable.
  Follows the "When a message is deleted" setting (show, crossed out, Twitch default, hide).
- Deleted and timed-out messages now have a **red background** (and a red edge on the left) so they stand out,
  instead of being faded. The "has been timed out / banned" lines in chat are red too.
- **Refresh button** ⟳ in the player's control bar: reloads the stream when it freezes or keeps buffering, without
  reloading the page (VODs keep their position). Turn it off in Chat → Player & audio.

## 3.2.1

- Fix: the stream delay didn't show. It's now also shown in the player's control bar (next to 🎚), so it appears even when
  Twitch's viewer count isn't found, and the delay is read from Twitch's player more reliably (with Twitch's own Video Stats
  and the buffer size as fallbacks).

## 3.2.0

- **BTTV and FFZ emotes** in chat, the emote menu, `:` suggestions and Tab completion, next to 7TV's
  (channel emotes win over global ones on a name clash: 7TV, then BTTV, then FFZ).
- **7TV personal emotes**: 7TV subscribers' personal emotes show on their messages.
- **Live emote updates**: added, removed and renamed 7TV and BTTV emotes change right away (FFZ within 10 minutes),
  with a line in chat saying what changed. Removed emotes turn back into text.
- Each provider can be switched on or off without reloading.

## 3.1.0

- **Stream delay** (⏳) next to the viewer count and watch time, colored by how far behind live you are. Click it to catch up.
- **Audio compressor** with light / medium (like 7TV's) / strong presets, makeup gain, a limiter against clipping and a live meter.
- **Volume boost** up to 400% and **mono**, from a new 🎚 button in the player or the Chat tab.
- **Better volume control**: scroll over the video (Shift for fine steps), middle-click to mute, on-screen volume, and each channel
  remembers its own volume.
- **No reloads needed**: Twitch tabs that were already open start working right after installing, updating or re-enabling
  the add-on (Status → Connect open tabs does it by hand), and turning 7TV emotes off takes them out of chat immediately.

## 3.0.0

- **7TV emotes** in chat (channel + global, zero-width emotes stack), with a big preview on hover. No 7TV extension needed.
- **Emote menu** (☺ next to the chat box): favorites, recently used, your most used, popular in this chat, 7TV, with search.
  Right-click any emote to favorite it. Your emote usage is counted on this computer and shown in the Chat tab.
- **`:` emote suggestions** and a **Tab completion carousel** while typing.
- **Join in on emote spam**: a button that sends the emote chat is spamming (only when you click it).
- **Message history**: ↑/↓ in an empty chat box.
- **Highlight words** (with color, sound, title flashing, optional notification; shown in Activity) and **highlight by badge**.
- **Filters** for words and people, **timestamps**, text size, alternating backgrounds, separators,
  **message details** on hover + Shift, and **hide shared chat**.
- **Deleted-message and deleted-link recovery**: see what a deleted or timed-out message said (links stay clickable),
  crossed out or hidden if you prefer.
- **Moderation**: ban/timeout lines in chat, a 🛡 moderation panel, Activity → Mod log, first-time / returning /
  timed-out-before marks, a copy of chat when it's cleared, and for moderators: hover purge/timeout/ban buttons and bulk removal
  (sent as Twitch's own chat commands). With "Twitch's mod tools first", moderators get Twitch's own card on name clicks.
- **Auto-claim** the channel-points bonus, Moments and Drops (plus an optional background Drops check every 30 minutes).
- The add-on now keeps a logged-out, read-only connection to Twitch chat for the channels you have open (can be turned off).
- Removed the active chatters counter next to the viewer count.

## 2.5.0

- **Active chatters** next to the viewer count (💬): how many different people chatted in the last 10 minutes
  (or 5 / 30 / 60 minutes, or since you opened the channel). Hover for both numbers. Twitch doesn't show who's
  connected to chat, so this counts people who actually sent a message in the chat your tab shows.
- Fix: dropdown settings that hold numbers (Activity history size, chatter window) were saved incorrectly;
  changing Activity history could clear the Activity log.

## 2.4.0

- **Mention & reply alerts**: a sound (Chime by default, your choice) when someone @mentions you or replies to you in chat,
  plus an optional desktop notification. They show in Activity with an "@ you" / "replied to you" tag and can be filtered.
- Your Twitch username is detected automatically from twitch.tv (or type it in Settings → Mentions & replies to you).
- Doesn't fire for your own messages, chat history, look-alike names (@alison ≠ @ali), or replies to other people;
  a burst of pings plays one sound.

## 2.3.0

- **Watch time**: tracks how long you watch each streamer (only while their stream is actually playing on their channel page)
  and shows it next to the live viewer count. Activity → Watch time lists every streamer with today / 7 days / all-time
  totals and a 7-day chart. The profile card shows your watch time on that streamer.
- Stored only on this computer (never synced or sent anywhere), with daily totals and viewing sessions kept for future features.
  Export, import (merges without double-counting) and reset in Settings → Watch time.
- Several tabs on the same stream count once; a sleeping computer doesn't add time; optional "only while the tab is visible".
- Paint and watch-time import/export open in the full page, because Firefox closes the toolbar popup for file pickers.

## 2.2.0

- **Nametag paints**: free custom name styles — solid colors, multi-stop and radial gradients, static or animated rainbows,
  glow/shadow, outline and weight — with a live Twitch-style preview, 12 presets, favorites, import/export.
- **Share paints**: publish your paint (verified with Twitch sign-in) so other Chat Watcher users see it. Needs the paint
  server in `server/` to be deployed. Viewers opt in to seeing others' paints.
- Hide any one person's paint from their profile card; turn animation or paints off; reduced-motion respected;
  7TV-painted names left alone by default.
- Profile card now uses the extension's own stylesheet, so it renders even on pages with strict style policies.

## 2.1.1

- Security hardening: the add-on now asks only for access to twitch.tv instead of all browser tabs.
- Badge images shown in the profile card are copied without any page attributes.
- Release workflow: Mozilla signing keys are only visible to the signing step, actions are pinned to exact versions.

## 2.1.0

- **Profile card**: click a name or @mention in chat to see that person's recent messages, watch or unwatch them, change their color, or open Twitch's own card. Configurable in Settings (click, Ctrl+click, or off).
- **Jump to message**: Activity entries, profile-card messages and desktop notifications scroll chat to the exact message and flash it.
- **Firefox Sync**: the watchlist and settings sync across computers signed in to Firefox. Message counts and activity stay local.
- Installable signed releases with automatic updates.
- Requires Firefox 140 or newer.

## 2.0.0

- Popup and settings page with People, Activity, Settings and Status tabs.
- Per-person colors, sounds, notes and pause switch; message counts and last-seen.
- Sound choices, volume, cooldown, desktop notifications, tab-title flashing.
- Highlight styles, channel filter, backlog skipping, backup import/export.
- Right-click "Watch this chat user".
- Sturdier chat detection (live, VOD, 7TV, FrankerFaceZ) that ignores mentions and replies.
