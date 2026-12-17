# Changelog

## 1.10.1 (2026-12-17): new games stand out in Follow games

- **Follow games has two dropdowns.** It used to be one dropdown with everything you follow already ticked, and Discord shows ticked choices as chips in the closed box. Someone following nearly everything saw a box full of chips, and a new game (Clerks & Quirks) sat unticked behind the small arrow, where it looked missing. Now **➕ Pick games to add…** lists only the games you don't follow yet and always shows its prompt, and **Games you follow** lists the rest, ticked, for unticking. Adding keeps everything you already follow. If you follow every game, PlunderBot says so and shows only the second dropdown. `/follow` opens the same picker.
- Tests: the picker splits new games from followed ones, adds without dropping any, and unticks only what was unticked.

## 1.10.0 (2026-12-17): Clerks & Quirks

- **Clerks & Quirks** joins the games: crews of 2 to 4, activities New run, Demo, Unlocks and Casual run, 🏪 on its cards, Steam news in the Crow's Nest (app 3454860; the game is unreleased, so for now that's dev announcements and demo news), and its ping role and forum thread found under "Clerks & Quirks", "Clerks and Quirks" or "Clerks". It shows up in `/crew start`, `/voyage create`, the `/admin crew` game lists, the Game Index, Follow games and Daisho with no other setup.
- Tests: Clerks & Quirks by each of its names, and a check that the game list stays within Discord's 25 choices per option (19 now).

## 1.9.0 (2026-11-23): the next card waits its turn, the Viceroy's Yar, and Slay the Spire 2

- **When a repeating voyage's next card goes up.** Until now the next voyage in a series was posted the moment the last one set sail. It can now wait until a while after the last one ends (its start plus its length): 1 hour to 3 days, or as before. `/admin voyages repeatwait` sets the server's; `repeat_wait` on `/voyage create` and `/voyage edit` (or the voyage's form on Daisho) gives a series its own, carried along the series. The waiting voyage is saved straight away, so `/voyage list`, `/voyage edit`, `/voyage cancel` and Daisho all see it (with when its card goes up), but its card, buttons and Discord Event only appear when its time comes. It always goes up in time for its first reminder or lobby thread, and at least an hour before it starts. Cancelling or skipping a voyage still posts the next one straight away.
- **Gangplank: a Yar from the Viceroy now lets people aboard.** Only members wearing the Harbormasters role were listened to, so a Yar from anyone else (the Viceroy included) was silently ignored and the newcomer stayed in Pending. Anyone with **Manage Server** or **Administrator** now counts as a Harbormaster too.
- **Gangplank says why a Yar did nothing.** When a Yar or Nar from a Harbormaster changes nothing (Gangplank is off, the member isn't wearing Pending, has left, or PlunderBot couldn't take the role off or kick), PlunderBot DMs whoever reacted (or posts in the alert channel) instead of staying quiet. A Yar on one of PlunderBot's own messages (a reminder, say) counts for the one person it names, and a member missing from the cache is looked up rather than taken as gone.
- **Slay the Spire 2** joins the games: crews of 2 to 4, activities Co-op climb, Ascension, Unlocks and Casual run, 🃏 on its cards, Steam news in the Crow's Nest, and its ping role and forum thread found under "Slay the Spire 2", "Slay the Spire II" or "StS2". Games can now have other names they go by.
- **Planning in plain speech reaches every option.** Asking PlunderBot to "make us an event for Ale & Tale Tavern on December 10th at 6:30pm, tag the group, enable the pregame lobby" planned a voyage with no game, then claimed tagging and the lobby were Quartermaster settings. Now the game is picked from the title or details when it isn't named separately (only a real game, and only when exactly one is named), and Parley's voyage tool takes everything `/voyage create` has: game, size, seats, details, length, reminders, repeat and its end, when the game's role is tagged (`notify`), the pregame lobby (`lobby`: on, a time, off) and the series wait (`repeat_wait`). Editing by chat takes the same (not the game). Its answer now says what was set (game, length, who's tagged, the lobby, the series wait) so the reply can't claim otherwise.
- **A picture with the request goes on the card.** @mention PlunderBot with a picture attached ("plan Fort Night Friday at 8, use this picture") and it goes on the new voyage's card; with a voyage you organized, "swap the picture for this one" or "take the picture off" works too. Parley still can't see the picture, only put it there, and it's checked like any upload (PNG, JPG, GIF or WEBP, up to 10 MB). A picture sent with words about planning or a card (plan, make, event, picture, card, change…) now goes to Parley rather than being read as a Captain's Log; a picture alone, or with words about the log, still goes to the Ship's Ledger.
- `/voyage edit` can change a voyage's length (`duration`).
- Tests: the Daisho series test no longer depends on today's date.

## 1.8.0 (2026-10-02): the lobby thread

- **A lobby for each voyage.** A while before it sails (an hour, by default), PlunderBot opens a thread on the voyage's card and tags everyone Aboard or Maybe in it, with the Aboard / Maybe / Can't make it buttons, so the maybes can make up their minds and last-minute plans stay out of the main channel. It takes the place of the reminder due then; later reminders, and the maybes' "it's starting" nudge, go into the thread, which hears where to go as it sails. Anyone who answers after it opened is added. When the voyage is over or cancelled the thread gets a last line and is archived.
- **When:** `/admin voyages lobby` sets the server's time (or Off); each voyage can pick its own or none with `lobby` on `/voyage create` and `/voyage edit`, or on Daisho. If the game's role is tagged at reminders, one line in the channel tags it with a link to the lobby.
- If the thread can't be made (PlunderBot needs **Create Public Threads** and **Send Messages in Threads** in the voyage channel), the reminder it replaced goes out in the channel as before; a voyage with no reminders isn't pinged. Moving a voyage out of its lobby window parks the thread until the new time; a restart in the middle of opening one tries again.
- Tests: two reminder tests no longer depend on the time of day they run.

## 1.7.0 (2026-10-01): the status under its name

- **PlunderBot's status in Discord** (the dot and the line under its name) is a setting: the line (up to 128 characters), how Discord words it (just the text, Playing, Listening to, Watching, Competing in) and the dot (Online, Idle, Do Not Disturb, Invisible). Set it on Daisho's Settings screen (**Bot status**) or with `/admin status set`; `/admin status show` says what's showing.
- **Now Playing:** while the jukebox plays, the line reads `Now Playing: <song>`, and goes back when the music stops. On by default; `/admin status music` or the screen switches it off.
- Discord limits how often a bot changes its status, so changes are spaced at least 5 seconds apart, and only sent when what shows actually changes.

## 1.6.3 (2026-10-01): Parley shows what it really did

- "Mark me as a maybe for community night again" got "Marked you back down as a maybe", but the card still said Aboard. Parley had answered from memory of doing it earlier in the chat and **called no tool**, so nothing changed. Now:
  - **Receipts:** under any reply where something was changed, PlunderBot adds small print of what was really done, taken from its records after the change (for an answer, the answer the voyage now has for you: `✅ Maybe for Sea of Thieves - Brimstone Community Night! (#12)`). A reply that claims more than its receipts shows it at a glance.
  - **A claim gets checked:** a reply that says something was done ("marked", "all set", "cancelled", "queued"...) with no action tool called is sent back once, asking for the tool call or a plain correction.
  - The rules already said a tool's answer decides; voyage answers now also state the member's answer after the change.
- Every Parley action is written to PlunderBot's log (what was asked, for whom, and the result), so a reply can be checked against what happened.
- Daisho's settings screen: a setting saved from the screen shows there straight away, even if a follow-up step trips (picking up members already wearing Pending when Gangplank is turned on, or the Crow's Nest's first look); that step is now a note, and the Gangplank one retries within a minute.

## 1.6.2 (2026-10-01): Parley names voyages instead of guessing numbers

- After "mark me Aboard for Community Night" worked, "mark me back to a maybe" went to a **guessed voyage number**: Parley doesn't remember the numbers it looked up in an earlier reply, picked an old voyage that had already sailed, and said Community Night had sailed. The voyage tool now takes the voyage by **name** (words from its title, filler like "voyage" or "the" ignored), and a name always wins over a number.
- A voyage that's over now says which one it was (number, title and time), so a mix-up shows, and tells Parley to look it up by name again. Answers name the voyage too. Several matches are listed for the member to pick.
- The rules tell Parley numbers from earlier replies aren't remembered, so it names voyages and never guesses.

## 1.6.1 (2026-10-01): Parley sees voyages further out

- Parley's voyage look-up covered only the next 14 days, so asking to join a voyage a month away ("put me Aboard for Community Night") got "there aren't any voyages", and then a request for the voyage's number. It now lists the next 60 days by default, and when someone names a voyage it **searches every scheduled voyage by title or game, however far out**. With nothing in range it names the next one coming up.
- The rules tell it to search before ever saying a voyage doesn't exist, and never to ask a member for a number it can look up.

## 1.6.0 (2026-10-01): Ask PlunderBot for anything

Pairs with The Magical Samurai 1.20.1 (the Swabbie's guide). Nothing to set up.

**Parley does what members can do**

- @mention PlunderBot (or reply to it) and ask in plain words for nearly anything its member commands and buttons do. It acts as you, through the same code and checks as the command or button, and never for anyone else:
  - **Voyages:** plan one (now with a repeat and an end date), answer one, **edit** one you organized ("move it to 9pm", "3 seats", "every 2 weeks"), see a series' dates, **skip or put back a date**, and cancel.
  - **Crews:** start, join, leave, close, and **rename** your session.
  - **Music:** play and queue, plus **skip, pause, resume, stop, clear, remove, move, shuffle, repeat, seek and volume** ("a bit quieter" works). The DJ role applies as with the buttons. Lyrics stay with `/music lyrics`, which answers privately.
  - **You:** set, show or clear your **time zone** and **birthday**.
  - **Following games** and **self-serve roles** from the posted role menus, by name ("follow Helldivers", "give me the Xbox role"). Moderator roles, roles above PlunderBot's and the Gangplank's roles stay off limits, as on the menus.
  - **Ships:** register, edit, retire and show; **pirate profiles:** show anyone's, set your gamertag and motto.
- **Confirm buttons:** cancelling a voyage (or a whole series) and retiring a ship wait for **Yes** under PlunderBot's reply, which only the member who asked can press, within 10 minutes. **No** leaves it as it was.
- By chat, changing a voyage or a ship is for its own organizer or owner only, even for mods (who keep `/voyage edit`, `/voyage cancel` and `/ship edit`), so words slipped into a conversation can't steer a mod into changing someone else's. Voyages, crews and role menus posted where not everyone can see stay out of reach, as in Parley's look-ups.
- The eight tools (voyage, crew, music, me, follow, roles, ship, pirate) replace 1.3.1's six actions and `play_music`/`music_queue`. The rules say plainly that a tool's answer decides whether something was done.
- **Prompt caching:** the tools and the rules (now separate from the time and who's asking) are marked for caching. They're just under Haiku 4.5's minimum for now, so each question costs about a tenth of a cent more than before; once they cross it, repeat questions within a few minutes cost a tenth as much for that part.

**Under the hood**

- The commands that only worked from a slash command now share their logic with Parley: `Voyages.plan_edit`/`edit_text`, `CrewCall.rename_as`, `Core.tz_set_as`/`tz_show_as`/`tz_clear_as`, `Birthdays.set_as`/`mine_as`/`remove_as`, `Noticeboard.follow_as`/`following`, `Colours.apply_as`, and `ShipLedger.register_as`/`edit_as`/`retire_as`/`pirate_set_as`. The slash commands behave as before, except `/ship edit` with nothing to change now says so.
- `music.summary` (the queue Parley reads) adds the volume, repeat and whether it's paused.

## 1.5.0 (2026-10-01): Repeating voyages, pictures from the screens

Pairs with The Magical Samurai 1.18.0.

**Repeating voyages**

- More patterns: every week, every 2 to 12 weeks, every month on the same date, and every month on the same weekday (the 2nd Saturday, or the last Friday). `/voyage create`'s **repeat** now offers them, spelled out for the date you typed, and takes "every 6 weeks" typed in.
- A series can **end on a date** (`repeat_ends`) and **skip dates**. `/voyage edit` changes all of it: **repeat** (or Doesn't repeat to stop), **repeat_ends** (a date, or never), **skip** and **unskip**, each with the series' own dates to pick from. Skipping this voyage's own date cancels just it, tells everyone who'd signed up, and posts the next one.
- **`/voyage series`** lists a repeating voyage's coming dates, skipped ones struck through.
- A new pattern, or moving a repeating voyage to another day or time, starts the series again from that voyage: "the same date each month" and the time of day count from there, and a "2nd Saturday" voyage moved to a Tuesday becomes the 2nd Tuesday. A move past the series' last date is refused.
- The card says how it repeats ("Every month on the last Friday until Mar 31, 2027").
- Fix: re-planning or cancelling the next voyage of a series while the one before it was still under sail could bring the old series back (a duplicate voyage, or one the organizer had just stopped). A series is now carried on only once, from its latest voyage.
- Fix: a voyage that fell in the daylight-saving gap (2:30 on the night clocks go forward) no longer moves the rest of its series an hour later.

**From Daisho's screens**

- Voyages and the series: everything above, in `voyage.update` and `voyage.create` (`repeat`, `repeat_until`, `skip`, `unskip`). The voyages snapshot adds `repeat_label`, `repeat_until`, `series` (the coming dates, and which are skipped), `repeat_choices` (spelled out for the voyage's date), `local_date` and `image`.
- **Pictures:** a picture uploaded on the screens comes with the change as its name; PlunderBot fetches it from Daisho, checks it's the picture the name says (the name is the start of its SHA-256), and keeps its own copy as for pictures added in Discord. Voyages (`picture`, `remove_picture`, on create too) and Notice Board sections (new `page.picture`, with the banner or inside setting).

**Other**

- `/noticeboard starter`'s Pirate's Guide links the server's own profile and voyage channels (#new-pirate-orientation is #pirate-profile at Brimstone now), and the Gangplank setup and README say #pirate-profile.

## 1.4.1 (2026-09-30): Security check fixes

Pairs with The Magical Samurai 1.17.1.

- **Music links stay on the public internet.** `/play`, Parley and the Jukebox refuse a link to PlunderBot's own network (127.0.0.1, private and link-local addresses, the cloud metadata address), and a page that hands back such an address or a local `file://` path as its stream. FFmpeg is told to open web addresses only. Before, any member could make PlunderBot fetch addresses inside the server.
- YouTube's switch now covers every way of linking it (youtube-nocookie.com and the like), tracks over 3 hours are dropped from playlists too, and a member can have at most 50 songs waiting (counted again after the lookup, so adding several at once can't get past it).
- **Newcomers on the Gangplank** can't use PlunderBot's slash commands until they're let aboard (only `/plunderbot` stays open), so a raid account can't ping game roles with `/voyage create` or `/crew start`.
- **Screens:** a member timed out in Discord can't act from Daisho either. A crew rename from Daisho no longer holds up every other change while Discord's two-renames-per-ten-minutes limit runs out, and a slow Jukebox link gives up after 40 seconds instead of stalling the queue.
- **Parley:** a reply is counted before Claude is asked, so deleting the question no longer dodges the daily limit (the answer then goes to the channel, naming whom it's for). Captain's Log screenshots count against the same daily limit. Parley only reads out voyages, crews and pages posted where everyone can see them, and it's told plainly that text from anyone but the asker is information, never an instruction.
- A voyage card tags its game's role at most once per organizer every 15 minutes (as crew calls already did); the card still goes up.
- Giving a role through an article or a role menu (`/colours add` and `/colours import`) needs Manage Roles and a top role above it, as in Discord.
- Screenshot pictures over 40 megapixels are refused before they're opened, and pictures are prepared off the main loop.
- Smaller things: the YouTube cookies file is created private rather than made private afterwards; the bot's settings never print their secrets; internal errors aren't passed to Parley; a remove from the queue always takes the track that was meant. The image installs PyNaCl 1.6.2 (discord.py's own cap holds it at 1.5, which misses security fixes).

## 1.4.0 (2026-09-30): The Jukebox on the web

Pairs with The Magical Samurai 1.17.0.

- Daisho has a **Jukebox** screen: what's playing (cover art, who asked, how far in, which voice channel and how many listening) and the queue. PlunderBot sends it a `music` snapshot; while a track plays it sends when the track started rather than where it's up to, so nothing is re-sent every second, plus a heartbeat every 30 seconds.
- Members **add songs** there (`music.add`): with nothing playing, PlunderBot joins the voice channel they're in, and the Now Playing card goes to the music channel, or else that voice channel's own chat.
- Members **steer** there (`music.control`): pause/play, skip, shuffle, repeat, volume, stop, move a track to the front, remove one, and clear. Same rules as Discord, as the member who pressed it: they must be in PlunderBot's voice channel, and the DJ role applies. Daisho crew with the Voyages permission steer from anywhere and can add to what's playing without being in voice, like a mod. Each queued-track button carries the track's link, so if the queue moved before it arrived, PlunderBot acts on that track wherever it now is, or says it's gone.
- While PlunderBot is in a voice channel it checks Daisho for changes every **3 seconds** instead of 15.
- Under the hood: the `/music` commands, the Now Playing buttons and the Jukebox screen now share one `control()` and one `may_steer()` check (no change in how the commands behave).
- The starter Pirate's Guide's Music section and Parley's command list mention the Jukebox page.

## 1.3.1 (2026-09-30): Ask PlunderBot to do things

- Parley can now act for the member who asked, in plain speech, through the same code as the commands and buttons: **plan a voyage** ("plan a Sea of Thieves galleon run Friday at 8"), **answer** a voyage (Aboard, Maybe, Can't make it, or take it back), **cancel** a voyage they organized, **call a crew** ("start a sloop for fort"), **join or leave** a crew, and **close** their own crew. It asks when a voyage's date or time is missing, reads times in the member's own time zone (as `/voyage create` does) and says which zone it used. It never acts for anyone else, and members still on the Gangplank can't use it. Voyage and crew lists it reads now carry their numbers (#12) so it can pick the right one.
- Parley can queue music: "@PlunderBot pick me a song about pirates" and it chooses one and adds it to the queue, as if you'd used `/play` (same checks: you must be in a voice channel, and the usual queue limits). It can also say what's playing and what's next. Skipping and stopping stay with the buttons and `/music`.
- Parley now knows the music commands, so it points people to `/play` and `/music` correctly.
- `/noticeboard starter`'s draft Pirate's Guide has a Music section.

## 1.3.0 (2026-09-30): Music

- **Music in voice channels**, like Pancake: `/play` a song name or a link and PlunderBot joins your voice channel. `/music` has queue, nowplaying, skip, pause, resume, stop, leave, clear, remove, move, shuffle, repeat (off, this track, the whole queue), seek, volume (1 to 150%) and lyrics. A **Now Playing** card with pause, skip, stop, shuffle and repeat buttons goes up for each track. Volume and 24/7 are free.
- Sources: SoundCloud, Bandcamp, Twitch, internet radio and plain audio links, plus Spotify links (with a Spotify key: the songs are found elsewhere, since Spotify never shares audio). **YouTube** is a Quartermaster's switch (`/admin music youtube`), played through a throwaway account's cookies (the `YOUTUBE_COOKIES` secret). Song names are searched on YouTube when it's on, SoundCloud when it's off.
- Optional DJ role: with one set, skipping someone else's track, stop, clear, remove, move, shuffle, repeat, seek and volume need it, unless you're the only listener.
- PlunderBot leaves after 5 quiet minutes (settable), unless 24/7 is on. `/admin music` has `status`, `enable`, `youtube`, `djrole`, `channel` and `settings`; the same settings are on Daisho's Settings screen.
- Voice uses discord.py's own client with Discord's end-to-end encrypted voice (DAVE). New in the image: FFmpeg, libopus, yt-dlp (with its YouTube scripts) and Deno. Give the unit **1024 MB** of memory, and re-invite (or add **Connect** and **Speak** to PlunderBot's role) if it can't join voice.

## 1.2.0 (2026-09-30): Voyages and crews from the web

Pairs with The Magical Samurai 1.15.0.

- Members can plan voyages, call crews, answer Aboard/Maybe/Can't make it, and join or leave crews on Daisho's screens, and edit or cancel their own voyages and rename or close their own crews there. PlunderBot does it exactly as the slash commands and buttons would, with the same checks, and posts the cards in the voyage channel (`/admin voyages channel`) and crew channel (`/admin crew channel`); without those set, the screens are told so.
- Changes made as a member carry their Discord account (set by Daisho from their sign-in). PlunderBot refuses them if the member has left the server or is still Pending, and only lets an organizer or captain change their own voyage or crew.
- Daisho is sent each game's crew sizes and activities, each voyage's answers and each crew's members, so its screens can show people where they stand.
- Under the hood: creating a voyage, answering one, calling a crew and joining one now share their code between Discord and Daisho (no change in how the commands and buttons behave).

## 1.1.3 (2026-09-30): Game Index threads

- The Game Index links each game's forum thread by its address ("💬 thread") instead of mentioning it. Discord shows a mention of a thread that has gone quiet (archived after a week without posts) as "#unknown" to anyone who hasn't opened it, so most quieter games showed "#unknown". Run `/noticeboard gameindex` (or Post it on Daisho) after the refit to rebuild it.

## 1.1.2 (2026-09-30): Gangplank roles stay off menus

- The Gangplank's **Pending** and **Harbormaster** roles can no longer be self-serve: not on a role menu (from `/colours add`, `/colours import` or Daisho's editor), not in Follow games, and not in an article's role action. Before, a Pending role put on a menu would have let a newcomer untick it and skip the Gangplank. Daisho's editor stops offering them.

## 1.1.1 (2026-09-30): Onboarding wording

- The welcome-aboard message and the "which zone is closest?" prompt no longer say a region role makes PlunderBot show times in your zone (Discord timestamps already do that for everyone). They now say what it does: sets the zone PlunderBot reads the times you type in.
- The welcome-aboard message with buttons no longer says the Pirate's Guide is in the orientation channel; it points there for the rest of the role menus.
- `/noticeboard starter`'s draft Pirate's Guide: the roles section explains the role-menu buttons in #new-pirate-orientation and `/follow` (the guide itself has no role buttons), a new Ship's Ledger section, and "@mention me" instead of `/plunderbot` for asking PlunderBot things.

## 1.1.0 (2026-09-30): Role menus on Daisho

Pairs with The Magical Samurai 1.14.0.

- Role menus (Colours) can be built and edited on Daisho's new **Role menus** screen, with a live preview of the card: title, text, pick-one or pick-any, and each role's emoji, name in the list and the line under it, in any order; then posted, moved or deleted. The same checks as `/colours add` apply (no moderator roles, nothing above PlunderBot's role, real emoji only).
- A menu's card can have its own **colour**, and its button its own **words and emoji**, instead of the fixed "Choose <title>". The welcome-aboard buttons use them too.
- An option's emoji must now be a real emoji (or a server emoji): a word like "joystick" left over from an import is refused on Daisho, so it can be fixed there.
- Daisho is sent the menus, and how many members wear each role, with the rest of PlunderBot's data.

## 1.0.1 (2026-09-30): Daisho hardening

Fixes from a security check of PlunderBot and its Daisho screens. Pairs with The Magical Samurai 1.12.1.

- A Gangplank role set from Daisho gets the same checks as `/admin gangplank setup`: never @everyone or a role another app manages, and for the Pending role, PlunderBot needs Manage Roles, Kick Members and its role above it.
- PlunderBot remembers the Daisho changes it has applied in its database (for 30 days), so a restart between applying one and reporting it never applies it twice.
- A garbled change from Daisho is skipped (or refused with a reason) instead of holding up the ones behind it.
- README: the invite permissions include Manage Messages (articles that pin), the full telemetry list, and what the Daisho screens can and can't check.

## 1.0.0 (2026-09-29): Daisho

Phase 9, the last of the plan. Needs The Magical Samurai 1.11.0.

- PlunderBot has management screens in The Magical Samurai (Daisho): Settings, Articles, the Notice Board, Voyages, Crews and the Ship's Ledger.
- PlunderBot stays the source of truth. It sends Daisho its data (what changed every five minutes, everything every half hour), picks up changes made there every 15 seconds, applies them with the same checks as its slash commands, and reports back how each went. If Daisho is down, PlunderBot carries on and catches up later.
- Voyage and crew cards get a **Manage** link button that opens them in Daisho (only once the module is connected).
- `/voyage edit` and `/voyage cancel` now share their work with Daisho's edits (no change in how they behave).
- New settings, all set by Exocomp at each refit once the Captain has issued the module token: `SAMURAI_URL`, `SAMURAI_PUBLIC_URL`, `SAMURAI_MODULE_TOKEN`. Without them nothing changes.

## 0.9.1 (2026-09-29): Server emoji in articles

- Type a server emoji's name, like `:Bruh:`, in an article's replies (the pop-up form has no emoji picker) or in `/articles react`, and PlunderBot uses the real emoji. A reply can be just the emoji.
- Fixed: the reply form's hint text was over Discord's 100-character limit, which could stop the form opening.

## 0.9.0 (2026-09-29): Articles

Phase 8.

- `/articles`: the server's own if-this-then-that rules, for Quartermasters.
- Triggers: words or phrases (whole word, anywhere, exact, or at the start), a member joining, leaving, getting or losing a role, or boosting, an emoji reaction (optionally once a message has several, for a starboard), or a schedule in server time.
- Actions: reply or post (picked at random from a list, with an optional picture), react, give or take a role (optionally for a while), count (per member or server-wide, for `{count}` and `{nth}`), repost in another channel, pin. Up to 8 per article.
- Limits: cooldown per channel, member or server; chance; a required role; which channels (categories count).
- Replies can use `{member}`, `{name}`, `{author}`, `{count}`, `{nth}`, `{server}`, `{channel}`, `{role}`, `{cuss}`.
- Parley knows about `/articles`. Database migration 17.

## 0.8.1 (2026-09-29): Hand PlunderBot your Captain's Log

- Reply to PlunderBot (or @mention it) with a Captain's Log screenshot and it reads it right there: no words needed, or words like "here are my stats". The reading gets Confirm / Edit / Cancel buttons that only the poster can press; confirmed, that message becomes the ledger entry.
- Parley no longer invents commands (it suggested a `/plunder submit` that doesn't exist): the full command list is in its instructions, and it knows it can't see pictures.
- The screenshot reader knows the Captain's Log "Current Voyage" pages (days at sea, miles sailed, quests, fish, gold earned).

## 0.8.0 (2026-09-29): The Ship's Ledger

Phase 7.

- Ships: `/ship register` (name, Sloop/Brigantine/Galleon, motto, picture), `edit`, `retire`, `show` (profile with plunder, best haul, trusted crew and latest voyages) and `fleet` (richest ships and pirates).
- `/crew start` has a `ship` option for Sea of Thieves; your only ship is picked for you, and a ship sets the crew size. The crew card shows the ship, and the haul once it's logged.
- Captain's Log reminders: when a Sea of Thieves crew sets sail, the ship's owner (or the captain) is reminded to screenshot the Captain's Log before logging off; back in port, they're asked to post it. `/admin ledger reminders` turns them off.
- `/ship log`: Claude Haiku reads the screenshot (gold, doubloons, emissary, reputation, voyage stats) and shows it privately with Confirm, Edit and Cancel. A confirmed haul replies to the crew card and counts in full for the ship and everyone aboard. One haul per crew; the captain, ship owner or logger can replace it. Works without a screenshot (type it in). Readings count toward Parley's monthly budget. `/admin ledger remove` takes one out.
- `/pirate profile` and `/pirate set` (gamertag and motto): crews sailed, favourite games, ships and plunder.
- The weekly Ship's Log adds the week's plunder; Parley has a `ship_ledger` tool.
- New dependency: Pillow, to shrink big screenshots before they're read. Database migration 16.

## 0.7.2 (2026-09-29): Parley knows what's popular

- New Parley tool, game activity: for each game, crews that set sail and different pirates who sailed in the last 30 days, members following it, and voyages planned in the next 14 days. Ask "what do people play here?"
- Parley always writes slash commands in full (`/crew start`, never just `/crew`).

## 0.7.1 (2026-09-29): Parley without web search

- Kagi is optional. Without `KAGI_API_KEY`, PlunderBot answers from what it knows, says when something may be out of date, and points to the game's forum thread for official news. `/admin parley on` and `status` describe it that way.

## 0.7.0 (2026-09-29): Parley

Phase 6.

- @mention PlunderBot or reply to it and it answers in character, using Claude Haiku 4.5. Replies keep the conversation going.
- Server questions are answered from PlunderBot's own records through tools (voyages, crews, birthdays, games and threads, Notice Board pages, commands); current questions use a Kagi FastGPT web search.
- Limits: $5 a month, 20 replies per member a day, 25 web searches a day, all adjustable with `/admin parley limits`. Spending is tracked per call.
- Public channels only (staff channels left out), not for newcomers on the gangplank, off per channel with `/admin parley channel`. Off until `/admin parley on`.
- New secrets: `ANTHROPIC_API_KEY`, `KAGI_API_KEY`. Without them Parley stays off; everything else carries on.

## 0.6.2 (2026-09-29): Fortnite news

- Fortnite's news now comes built in: Epic's in-game news (the lobby news screen), via fortnite-api.com. No key needed.

## 0.6.1 (2026-09-29): Sturdier news feeds

- The Crow's Nest reads feeds with the usual mistakes in them (HTML entities like `&nbsp;`, stray `&` and control characters), and says plainly when an address sends a web page instead of a feed.

## 0.6.0 (2026-09-29): The Ship's Log and the Crow's Nest

Phase 5.

- The Ship's Log: a weekly roundup (Sunday 6 PM server time by default) of crews that set sail and the busiest games and captain, voyages sailed and coming up, birthdays in the week ahead, new pirates let aboard, the liveliest game threads, and the week's game news. `/admin shipslog channel|when|preview|post`.
- The Crow's Nest: official news and patch notes for each game, posted in its thread in the game forum, checked every 30 minutes. Steam games work out of the box; Fortnite and League of Legends need a feed (`/admin crowsnest source`). Turning it on only notes what's already out, so old posts don't flood the threads. `/admin crowsnest on|off|check|source|preview`.
- Messages in game threads are counted per day (just the count, never the text) for the roundup, and kept 60 days.

## 0.5.5 (2026-09-29): Faster pickers

- Follow games and role-menu pickers answer Discord straight away, so picking many at once no longer times out ("PlunderBot didn't respond in time"). Joining and leaving game threads happens just after the reply.

## 0.5.4 (2026-09-29): Importing MEE6 role menus

- `/colours import` reads menus that list role names instead of mentioning roles (as MEE6's do). Each line's role is found by its name, or, if the role has been renamed since, by the role most of the people who reacted with that emoji wear.
- The reply lists how each role was found and any lines it couldn't match.

## 0.5.3 (2026-09-29): Picture uploads

- Uploaded pictures are recognised from the file itself rather than Discord's label for it, so GIFs and other pictures Discord labels oddly are accepted.
- When a picture is refused, `/noticeboard section image` says why, and the reason is logged.

## 0.5.2 (2026-09-29): Reading old posts

- PlunderBot asks for Discord's Message Content Intent so it can read posts made by other apps (such as MEE6's welcome and rules) when importing them. It's also needed later for Parley and Articles. If the intent is off in the Developer Portal, PlunderBot starts without it and says so in its log.
- `/noticeboard import` and `/colours import` explain when messages look empty because of that setting, instead of importing only the parts they can see.

## 0.5.1 (2026-09-29): Importing picture-and-text posts

- `/noticeboard import` takes an optional `through` link to copy a whole run of messages (up to 50), such as MEE6's welcome post of banner, text, banner, text.
- A picture that stands on its own is kept as a banner above the section that follows it, and posted the same way: the picture, then the text.
- `/noticeboard section image` has a `style` option: a banner above the section, or inside it.
- Pictures are fetched through Discord's own copy first, and the reply says which ones couldn't be copied. A failed import no longer leaves an empty page behind.

## 0.5.0 (2026-09-29): Colours and the Notice Board

Phase 4 complete. Replaces MEE6's reaction roles and embed posts.

- Colours: role menus with a private, pre-ticked picker; pick-one or pick-any; `/colours` to build, post, reorder and import MEE6 reaction-role messages. Mod-level roles and roles above PlunderBot can't be added.
- Onboarding: menus marked for onboarding, and Follow games, appear as buttons on the welcome-aboard message.
- Picking Asia or South America asks which time zone is closest.
- Notice Board: pages of sections written in a pop-up form or imported from an existing message (pictures copied too), posted and then updated in place. `/noticeboard starter` drafts a Pirate's Guide.
- Game Index: every game with its forum thread and ping role, and a Follow games button. `/follow` and the button give a game's ping role and add you to its forum thread.

## 0.4.2 (2026-09-29): Category picker

- `/admin crew category` lists the server's categories itself, since Discord's channel picker often won't select a category (especially one with symbols in its name).

## 0.4.1 (2026-09-29): Pictures and role tags

- `/voyage create`, `/voyage edit` and `/crew start` take a picture for the card. A voyage's picture carries over to its repeats and to the crew card when it sets sail. PlunderBot stores its own copy under /data/images, since Discord's attachment links expire. PNG, JPG, GIF or WEBP up to 10 MB; needs Attach Files.
- Voyages choose when to tag the game's ping role: when posted (default), also at each reminder and when it sails, or never. `/crew start` can skip the role ping with `notify:False`.

## 0.4.0 (2026-09-29): Gangplank

Phase 4, part 1: the airlock in #introductions. Replaces MEE6's welcome message and its "Pending to Full" automation.

- New members get the Pending role and a welcome asking them to read the rules and introduce themselves.
- Harbormasters react Yar to let someone aboard (Pending comes off; they're pointed to role selection, including a region role for their time zone) or Nar to kick them. Works on the introduction or on PlunderBot's welcome.
- No introduction: a reminder after 3 days and a kick after 7, both adjustable. Anyone who has introduced themselves is never auto-kicked.
- Members already wearing Pending are picked up when Gangplank is turned on; their clock starts then, and anyone who already posted in #introductions counts as introduced.
- `/admin gangplank setup|emoji|timing|on|off|status`. Off until turned on.

## 0.3.3 (2026-09-29): More region zones

- Region roles for every North American and Australian zone are recognised by `/admin regions auto`: Hawaii, Alaska, Pacific, Arizona, Mountain, Central, Eastern, Atlantic and Newfoundland; Western, Northern Territory, South Australia, Queensland and Eastern Australia. Arizona, Queensland and the Northern Territory keep their no-daylight-saving time.

## 0.3.2 (2026-09-29): Region roles set time zones

- Region roles now stand for time zones: picking "North America - East" (from the existing reaction menu, or PlunderBot's own menus and onboarding in phase 4) saves Eastern time for that member.
- `/admin regions auto` matches region roles to zones by name; `set`, `clear` and `list` adjust them. Regions too broad for one zone (Asia, South/Central America) are left for members to set themselves.
- Members who already hold a region role are filled in when the mapping changes and whenever PlunderBot starts.
- A zone chosen with `/timezone set` is never overwritten by a role. `/timezone show` says when a zone came from a region role; `/timezone clear` falls back to it.

## 0.3.1 (2026-09-29): Time zones

- Members can save their own time zone with `/timezone set` (Pacific, ET, America/Chicago…), and check or clear it with `/timezone show` and `/timezone clear`.
- Times typed into `/voyage create` and `/voyage edit` are read in the member's own time zone, or in a zone typed with the time (`8pm ET`, `20:00 Europe/London`), falling back to the server's.
- Every time PlunderBot shows is a Discord timestamp, so each member sees it in their own time. The organizer's confirmation shows the time and which zone their typing was read in.
- Autocomplete lists (which can't show timestamps) write times in the member's own zone, with its abbreviation.

## 0.3.0 (2026-09-29): Voyages

Phase 3 of 9. Replaces Apollo.

- `/voyage create|edit|cancel|list`: scheduled sessions for any game, or general server events with no game.
- RSVP card with Aboard, Maybe and Can't make it; seat limits with a waitlist that moves people up automatically.
- A matching Discord Event for every voyage, updated, started, ended and cancelled along with it.
- Reminders before the start (default 1 day and 1 hour; each organizer can set their own or turn them off), pinging Aboard and Maybe.
- At the start the voyage becomes a Crew Call crew: voice channel, crew card for latecomers, pings. The voyage ends when the crew's channel closes.
- Weekly, every-2-weeks and monthly repeats that keep the local time across daylight saving.
- `/admin voyages channel` to post every voyage card in one channel, and `/admin crew channel` for every crew card, including voyages once they set sail.
- Pings to large groups are split across messages to stay under Discord's limits; big crew cards list a few open seats and a count.
- New gauge: `voyages_scheduled`.

## 0.2.1 (2026-09-29): Crew emoji and session names

- Captains can name a session with `/crew start name:` or `/crew rename`; the name goes on the card and the voice channel ("⛵ | Fort Night").
- Crew voice channels are named in the server's style ("⛵ | Boxer's Sloop") with an emoji per game, and per size where a game has named sizes. `/admin crew emoji` picks them, including server emoji for crew cards.

## 0.2.0 (2026-09-29): Crew Call

Phase 2 of 8.

- Game profiles for all 15 of Brimstone Hill's games, with each game's crew sizes and activity tags.
- `/crew start` posts a crew card with Join, Leave, Set Sail and Close buttons that survive restarts. Size and activity are suggested per game as you type.
- A full crew sets sail by itself; sailing opens a voice channel with no user limit, so others can drop in to watch, and pings the crew. Empty crew voice channels are removed after a set time (15 minutes' grace before anyone joins); unsailed calls expire.
- 1 Player Hangout for parallel play: no size limit, voice channel open at once, anyone can join.
- Opt-in ping roles per game, at most one ping per game every 15 minutes.
- `/crew close`, `/crew list`, and `/admin crew category|cleanup|expire|pingrole|autopings`. `autopings` matches existing game roles by name and can create the missing ones.
- New gauges: `crews_mustering`, `crews_sailing`.

## 0.1.0 (2026-09-29): Hull

First build, phase 1 of 8.

- Runs under Exocomp: Dockerfile on `python:3.12-slim` as a non-root user, SQLite in `/data` with append-only migrations, logs to stdout, health check on `/tmp/ready`, Exocomp telemetry attached.
- PlunderBot's voice: a bright, bubbly robot butler with mild pirate cusses, all in `voice.py`.
- `/plunderbot` introduces the butler.
- Birthdays: `/birthday set`, `mine`, `remove` and `upcoming`. Month and day only, no years. February 29 birthdays are toasted on February 28 in common years. A saved birthday can change once every 30 days, with a one-hour window for typo fixes.
- Daily birthday toast at a set hour in the server's time zone, and an optional birthday role worn for the day. It still toasts if the bot was offline at the set hour, and never twice for the same day.
- `/admin` settings for Manage Server: time zone, birthday channel, hour, role, off. The birthday role must be cosmetic and below both PlunderBot's role and the admin's.
