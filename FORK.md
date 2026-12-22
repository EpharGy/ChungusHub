# What this fork adds

A fork of [patcireamo/ChungusHub](https://github.com/patcireamo/ChungusHub). `main` here is a
plain mirror of upstream; everything below lives on `deploy`, which is the branch to pull if
you want the lot.

Each item is a branch of its own, cut from `main`, so any of them can be taken on its own or
sent upstream as a pull request. **Items are removed from this list once upstream implements
them or they stop being needed**, so a short list is a good sign, not a stalled one.

Five of them - the gallery window, the notepad, EchoChamber, the frameworks panel and Chorus -
are built on a shared floating-panel layer that has a branch of its own (`feature/floating-window`, cut from `main`
like the rest). It is not listed below because it adds nothing you can see on its own: it is
the dragging, docking, placement memory, front-to-back order, title bar entry and full-screen
phone layout that all five windows get for free. Taking any of those features means taking
that layer with it, and none of them drags the others.

`deploy` is rebuilt from those branches rather than committed to, which means it is **force
pushed** and does not fast-forward. Clone it or `git reset --hard origin/deploy`; `git pull`
is the one thing that will not work.

## Waiting on upstream

Open pull requests from this fork. A row leaves this table when its pull request is merged or
closed.

| Pull request | Branch | What it offers |
|---|---|---|
| [#94](https://github.com/patcireamo/ChungusHub/pull/94) | `feature/text-popout` | Open any multi-line field in a large editor |
| [#102](https://github.com/patcireamo/ChungusHub/pull/102) | `feature/delete-confirm-gesture` | Press twice instead of holding to confirm a big delete |
| [#104](https://github.com/patcireamo/ChungusHub/pull/104) | `feature/new-chat-replace` | Choose whether New chat keeps or deletes the current chat |
| [#105](https://github.com/patcireamo/ChungusHub/pull/105) | `fix/lorebook-popover-edge` | Keep the editors' Lorebooks popover on a narrow screen |
| [#106](https://github.com/patcireamo/ChungusHub/pull/106) | `feature/code-copy` | Copy button and line wrapping on code blocks |
| [#107](https://github.com/patcireamo/ChungusHub/pull/107) | `feature/memory-new-chats` | Start new chats with memory already on |
| [#108](https://github.com/patcireamo/ChungusHub/pull/108) | `feature/memory-episode-actions` | Jump to a summary's turns, and redo one summary |

## Features

| Feature | Branch | What it does |
|---|---|---|
| EchoChamber | `feature/echochamber` | A floating audience that reacts to each turn as it lands. Its own engine, settings page and authorable styles; feeds ride the chat row, so deleting a chat reaps them. The crowd is told the persona and card version *this chat* plays as, so it never describes someone the reply was not built from. The feed sits in a floating window raised from the title bar: drag it anywhere, resize it, or drop it against an edge or corner to dock it, and it is a full-screen panel on a phone. See `architecture/echochamber.md`. |
| Image generation | `feature/comfy-inject` | `[[IMG: ...]]` markers in a reply become pictures, drawn by a ComfyUI server the backend dials directly. Settings page for host, workflow, sampler and framing. One story can also generate with its own workflow instead of the app's, so a character can carry a LoRA the rest of them do not; empty means follow the default. Each picture has a button that copies the whole prompt it was made from, prepend and append included, as stored when it was made. See `architecture/imagegen.md`. |
| Gallery window | `feature/image-popout` | Keeps one picture from any card's gallery on screen while you work elsewhere in the app. Raised from the title bar, and it browses for its own image: a grid of every card that has gallery pictures, then that card's pictures. Drag it anywhere, resize it, or drop it against an edge or corner to dock it; two header buttons page through the rest of that card's gallery. What is pinned is remembered per chat and kept with the chat rather than in the browser, so returning to a story brings its picture back on any device you read it from; hiding the window keeps the picture rather than throwing it away, and whether the window is standing stays per device. On a phone it is a full-screen panel. See `architecture/image-popout.md`. |
| Notepad | `feature/notepad` | A page of your own notes about one chat, in a floating window raised from the title bar beside Preset Controls and Story Map. Per chat, not per character, so a character with six stories running has six sets of notes. The notes ride the chat row, so duplicating a chat copies them and deleting it reaps them; the window's size, place and dock are per device. Jump to the end, export as `.txt`, clear behind a confirmation. Nothing in it is ever sent to the model. On a phone it is a full-screen panel. See `architecture/notepad.md`. |
| Text pop-out | `feature/text-popout` | Any multi-line field opens in a large editor: focus it and a button appears in its corner. A panel on a desktop, the whole screen on a phone, in the field's own font, and every keystroke goes straight back into the field, so nothing needs saving on close. Works on fields inside dialogs, where Escape closes the editor and leaves the dialog open. The chat composer, in-place message editing and the Chungus Assistant's message box are left out; `data-no-popout` leaves out any other field. See `architecture/text-popout.md`. |
| Press-twice delete confirm | `feature/delete-confirm-gesture` | Settings → Advanced → Delete confirmations offers "Press twice" beside "Press and hold" while deletes are on Ask and hold. A big delete then arms on the first press ("Press again to confirm") and fires on the second; a second press within 300ms is ignored, and the arm lapses after 3 seconds. For pens and touchscreens that turn a long press into a right click and cancel the hold. Which deletes need the heavy confirm is unchanged. See `architecture/ui-shell-settings.md`. |
| New chat keep or delete | `feature/new-chat-replace` | New chat in the composer menu asks what happens to the chat being left: "New chat" keeps it, "New chat & delete current" deletes it once the new one has started. The dialog states the chat's message count, a big chat's delete is a press-and-hold like every other big delete, and the old chat is only deleted after the new one exists. See `architecture/chat-sessions.md`. |
| Code block copy | `feature/code-copy` | Every code block in a reply has a copy button in its corner, shown on hover with a mouse and always on a touch screen, and long lines in code blocks wrap instead of scrolling sideways. It copies the block as displayed. The button is added after the sanitizer, which still allows no `button` in a reply, and its icons come from `Icon`'s own table. See `architecture/chat-sessions.md`. |
| Memory on in new chats | `feature/memory-new-chats` | Engines → Chat Memory's Starting defaults card has a switch to turn memory on in every new chat, seeded from the starting defaults exactly as the chat's own switch would. Off by default, and it only affects chats created after it is turned on. See `architecture/memory.md`. |
| Memory summary actions | `feature/memory-episode-actions` | In the Memory panel, each summary's `#from to #to` span is a link that closes the panel and shows that summary's first turn in the chat. A Redo button beside the edit pencil writes one summary again from its own turns, always confirmed with its price. While a summary is missing, the list draws the gap in place and keeps the summaries after it as paused rows. The timeline lists summaries in story order. See `architecture/memory.md`. |
| Random & dice macros | `feature/random-roll-macros` | `{{random::red::green::blue}}` picks one of the options and `{{roll::1d20}}` rolls dice, anywhere a macro resolves: preset items, lorebook entries, character fields. SillyTavern's own syntax and its whole spelling surface, so a preset imported from there works unchanged, including `{{roll::1d20}}` itself, which SillyTavern's default engine silently drops. Every occurrence rolls separately. Note that a roll is made fresh on each resolution, so the token meter and the message actually sent can differ by one pick. See `architecture/random-roll-macros.md`. |
| Story day & frameworks | `feature/frameworks` | A framework is a deterministic calculation over story state that writes into the prompt, so the model is told a fact instead of working it out and getting it wrong. Settings > App > Frameworks says which ones this install carries and holds their tunables; each chat then chooses which of them it uses, so one story can run a system another does not. **Two ship.** **Date** puts the day in the prompt: set a chat to real time and it states the current date each turn, with instructions for bridging a gap since the last reply, and asks the model for a time marker back so you can see where the story thinks it is - nothing parses that marker, it is for you, and it can be visible or hidden inside an HTML comment. Set the chat to manual instead and `/day` drives it (`42`, or `+1` / `-1` to step), with nothing reading the clock. **Reminders** is one short section that every other framework can put a single line into, placed where the reply begins rather than a hundred turns up where a long prompt buries it. It gathers rather than being written into, so a framework switched off cannot leave the section hanging open, and each framework's line stays off until you turn it on, because a reminder is a cost paid on every turn. A framework can also splice its line **into a lorebook entry**, where an `@framework[subject, name=value]` marker is both the configuration and the spot the line lands in; that is the seam a new framework is written against, and neither shipped framework uses it. Each framework's settings page can also turn it on in every new chat, and Date can choose the day mode and time marker a new chat starts with. See `architecture/frameworks.md`. |
| Frameworks panel | `feature/frameworks-panel` | A floating window raised from the title bar carrying this story's framework switches: which frameworks it uses, whether time runs on the clock or by hand, and whether the time marker is visible. It also says what every framework marker in this chat's books is doing and why - computed, stripped as a typo, held out for this story, or claimed by nobody - which with no marker-consuming framework installed is mainly how a mistyped one gets caught. It runs the real dispatcher rather than reading the markers a second time, so it cannot disagree with the prompt it is describing. On a phone it is a full-screen panel. |
| Chorus | `feature/chorus` | Gives the characters on a chat's list wants of their own. After every reply, each listed character is played by a model with the triggered lore and asked what they want right now and what they would do about it; their answers go into the next prompt as one block, and the story model uses what fits. Built for sending near-empty turns and letting the story run. The list is per chat, in a floating window raised from the title bar: add a character by the name their lorebook entry fires on, mute them, and see their latest answer and three goals. Typing a goal pins it; an unpinned goal is moved by the character's own answers, and goals follow the branch you are on. Settings > Engines > Chorus holds the templates, where the block goes (by default just ahead of a reminders section at the same depth) and when a reply is read again; Connections routes it to its own model. Off by default, since each listed character is one call per reply. Answers ride the chat row, never a schema migration. On a phone it is a full-screen panel. See `architecture/chorus.md`. |
| Docker | `feature/docker` | A container image and compose file for self-hosting, built on bun from source. Host networking, so the app's IP allowlist can still tell devices apart. |

## Fixes

Not features, so they are listed apart: each one changes how something already here behaves,
and each is a candidate to go upstream and then disappear from this list.

| Fix | Branch | What it does |
|---|---|---|
| Lorebook popover on a phone | `fix/lorebook-popover-edge` | The character and persona editors' Lorebooks popover no longer runs off the left edge of a narrow screen. It is placed by upstream's own `hangUnder`, the action behind the turn menus: flush with the button's right edge where that fits, pushed back inside the first box that clips where it does not. |

Work from this fork that upstream has already merged is not listed, because `main` carries it:
see the [merged pull requests](https://github.com/patcireamo/ChungusHub/pulls?q=is%3Apr+is%3Amerged+author%3AEpharGy).

## Running it

Docker needs two addresses specific to the machine it runs on, so they are not committed.
Create a `.env` beside `docker-compose.yml`:

```env
CHUNGUS_HOST=<this host's own IP>
CHUNGUS_ALLOWLIST=<your client IPs, comma separated>
```

`CHUNGUS_ALLOWLIST` may be left empty, in which case `allowlist.json` governs alone. Then:

```sh
docker compose up -d --build
```

That is the whole of it. The image builds the client itself, so there is no host-side build
step and nothing to install first. A later client change wants `up -d --build` again; a
change under `server/`, `shared/` or `defaults/` only needs `docker compose restart`, because
those are bind mounted.
