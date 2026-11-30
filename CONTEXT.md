# Rummy Table — handoff context

Paste this file and `index.html` into a new chat (or point the chat at the GitHub repo once the files are pushed). It describes what exists, how it works, and the next set of changes.

## 1. What this is

- **Rummy Table**: a free online 10-card rummy game for 2–4 players, playable on phones with no sign-up.
- **Owner:** Prabhat Verma (GitHub `prabhatvverma`).
- **Repo:** https://github.com/prabhatvverma/rummy (public; **empty as of 30 Nov 2026**).
- **Target live URL:** https://prabhatvverma.github.io/rummy/ (GitHub Pages: main branch, root).
- **Code:** one self-contained file, `index.html` (~1,220 lines of HTML, CSS and JS, no build step). The only external script is PeerJS 1.5.5 from unpkg. Fonts are Rye and Libre Franklin from Google Fonts.
- **Older version:** a Claude-hosted artifact needed players to log in to Claude. It is retired in favour of this public version.

### GitHub access status

The repo is attached in Claude, but **pushes are refused**. To let Claude push:

- install the Claude GitHub App on the repo: https://github.com/apps/claude/installations/select_target
- or reconnect GitHub at https://claude.ai/customize/connectors?auth_start=github&auth_start_force=1

Until then, upload by hand: on GitHub, **Add file → Upload files**. Then go to **Settings → Pages → Deploy from a branch → main / root**.

## 2. Architecture

### Peer-to-peer and host-authoritative

- The table creator's browser is the **host**. It registers a PeerJS id: `pvrummy-v1-<CODE>`, where CODE is 5 characters from `A–Z`/`2–9` without lookalikes.
- **Clients** connect to the host over a PeerJS DataConnection.
- The host holds `net.store`, a map of `path → JSON doc`, and keeps it in `localStorage` (`rummy_hoststore_<CODE>`). If the host reloads, it reclaims its peer id (retrying for up to about 18 seconds) and restores the table.
- **A tiny Firestore-like shim** (`db.doc(path).get/set/delete/onSnapshot`, `db.collection(path).onSnapshot`, `db.push(path, item)`) sits on top of the store, so the game logic doesn't know it's peer-to-peer.
  - Client writes go to the host as `{t:"op", path, data}`.
  - The host applies the write and broadcasts it to everyone, including the sender.
  - When a client connects, the host sends `{t:"sync", store}`.
  - When the host closes the table, it sends `{t:"closed"}`.
- **Allowed paths** (`ALLOWED` regex):
  - `games/<CODE>`: the game state doc
  - `games/<CODE>/seats/<id>`
  - `games/<CODE>/react/<id>`
  - `games/<CODE>/voice/<id>`
  - `chat/<CODE>`: `{list:[{id,name,text,at}]}`, last 60 messages, appended via `push`
- **Identity:** a random id kept in `localStorage.rummy_me`. The player's name is in `rummy_name`. Each device tracks its own stats in `rummy_stats`, which are copied into the seat doc.
- **Moves are read-modify-write:** clone `G`, change it, then `commit(g)`, which sets the whole game doc. Writes are last-writer-wins. Only the current player, or the host acting for bots and timeouts, should write during a turn.
- **Voice:** a PeerJS media-call mesh. Joining voice calls everyone listed in `games/<CODE>/voice/*`, and incoming calls are answered with the local mic stream. There is mute and leave. Only Google STUN is used, with no TURN server, so strict networks can fail.

### Game state doc `G`

- **Lobby fields:** `{status:"lobby", host, banned[], timer(0|45|60|90), match("single"|"pool101"|"r3"|"r5"), assist(bool), v}`
- **Fields added once a round is playing (or over):**
  - `round`, `totals{id:pts}`, `elim[]`, `allPlayers[]`
  - `players[{id,name}]`, `hands{id:[cardId]}`, `stock[]`, `discard[]`, `dlog[{c,by}]` (last 15)
  - `wild`, `turn`, `phase("draw"|"discard")`, `turnAt`
  - `out[]`, `pen{id:pts}`, `drawn{id:true}`
  - `winner`, `why`, `roundPts`, `matchOver`, `champ`, `log`, `v`

**Card ids:**
- Normal cards are `"<rank>-<suit>-<deckIdx>"`. Rank is 1–13 with 1 = Ace; suit is S, H, D or C.
- Printed jokers are `"J-X-<n>"`.
- The wild rank comes from `G.wild`. If the wild card is a printed joker, aces are wild.

### Code map (section comments in `index.html`)

| Section | What it does |
|---|---|
| `cards` | `parse`, `wildRank`, `isJ`, `cardPts`, `newDeck`, `cardHTML` |
| `meld logic` | `meldType`; `prep` + `solve` (bitmask DP over melds indexed by lowest card); `validShow`, `scoreHand` (min of total, show-valid deadwood, pure-only deadwood, cap 80), `arrange`, `botVal` |
| `sound` | WebAudio `sfx(turn/tick/card/win/pop)`, `buzz` vibration |
| `views` | `view()`, `toast`, link helpers |
| `peer-to-peer table network` | `net`, `hostTable`, `joinTable`, `scheduleReconnect`, `leaveNet`, the `db` shim |
| `start-up` | auto-rejoin from `localStorage`; create and join handlers; `enter(code)` subscriptions |
| `text chat` / `voice chat` | panels, badge, `joinVoice`, `leaveVoice`, `setMute`, `onVoice` |
| `state helpers` | `nextTurn`, `commit`, `pushDiscard`, `drawStock`, `deal(players, "new"|"next"|"redo")`, `finishRound`, `takeOut`, `recordMyStats` |
| `lobby actions` | start, add bot, settings segments (`setOpt`), next round / new match, copy link |
| `moves` | `stockBtn`, `discBtn`, `discard`, `doShow` + show confirm sheet, `skip`, `autoGroup`, `arrange`, `group` |
| `sheet` / `menu` | confirm and history sheets; menu (timer, arrange toggle, kick, drop 20/40, restart, back to lobby, sort, sound, leave/close) |
| `reactions` | 6 emoji, written to `react/<id>`, bubbles on player chips |
| `effects` | sounds and alerts when state changes, card pop and land animation flags |
| `turn timer, bots` | `autoMove` (timeout: draw if needed, then discard a random card); `botPlay` (takes the discard if it improves `botVal`, shows if valid, otherwise throws the worst card). The host runs the timer, with a 5-second grace when the player's own phone is absent, and runs the bots. |
| `drag to rearrange` | pointer-based drag with ghost card, insert markers, "+ New group" drop zone |
| `render` | `render`, `renderLobby`, `renderGame`, `renderHand`, `renderOver` (results table, revealed hands) |

### Features already done

- Lobby with link and code, plus seats.
- Host controls:
  - remove players (they are banned from that table)
  - match type, turn timer and Arrange on/off
  - restart round, back to lobby, skip turn
- Points:
  - drop costs 20 before the first draw, 40 after
  - a wrong show costs 80
  - Pool 101 eliminations
  - 3- and 5-round matches
- Show safety check before a show.
- Arrange (best melds), sort by suit, drag to regroup, live meld labels.
- Discard history.
- Sounds, vibration, pop and land animations.
- Reactions, text chat and voice chat.
- Bots, spectators, reconnect after a reload, per-device stats.

## 3. Next changes requested (30 Nov 2026)

### A. Use a single deck

**Current:** 2 decks plus 2 printed jokers (106 cards).

**Wanted:** 1 deck of 52 plus 2 printed jokers (54 cards).

- Change `newDeck()` to build one deck (`k` = 0 only) plus `J-X-0` and `J-X-1`.
- Count check for 4 players: 54 − 40 dealt − 1 wild − 1 first discard = 12 cards in stock. The existing reshuffle of the discard pile (`drawStock`) covers running out. Make sure the reshuffle never leaves the stock empty when the discard pile has only 1 card. If both are exhausted, end the round as a draw, or deal with that some other way.
- Sets can no longer contain duplicate cards of the same suit. No meld-logic change is needed.
- Update the "How to play" text.
- **Acceptance:** after a deal, a 4-player game has 54 unique card ids. Simulate 200 bot-only games and confirm there are no crashes and no empty-stock deadlocks.

### B. Card-dealing animation

At the start of each round, show the cards being dealt:

- Card backs fly from the deck to each player: to their chip at the top, or to your own hand area. Deal round-robin, one card per player per pass, for 10 passes.
- Then the wild joker card flips face up, and the first discard flips onto the pile.
- Keep the whole thing to about 1.8–2.5 seconds.
- Your own hand cards appear face down, then flip face up in order, with a soft tick sound per card.
- Tapping skips the animation.
- With `prefers-reduced-motion`, the animation is off.

**Implementation:**
- Add `G.dealId` (random, set in `deal()`). When a client sees a new `dealId`, it runs the animation once.
- Use a fixed overlay layer and the Web Animations API, moving from the stock's bounding rect to each target rect.
- Lock input while it runs (except tap-to-skip).
- The turn timer for the first player starts after the animation: add about 2.5 seconds to `turnAt` in `deal()`.

**Also wanted:**
- Animate draws (a card back flies from the deck, or the face-up card from the pile, to the drawer's hand or chip).
- Animate discards (the card flies from hand or chip to the pile), for every player, including bots.

### C. A card picked from the discard pile can't be thrown back the same turn

- Store `g.picked = cardId` when a player takes from the discard pile. Clear it in `nextTurn()`.
- In `discard`: if the selected card equals `G.picked`, block it with a toast: "You picked this card from the pile — you can't throw it back this turn."
- The same applies to the finishing card for **Show**.
- Mark the picked card in the hand with a small "NEW" badge or outline.
- `autoMove` (timeout) must pick its random discard from cards other than `picked`.
- `botPlay` must exclude the picked card when choosing its discard and when trying shows.
- **Acceptance:** UI test showing that after taking the discard the Discard button stays disabled with only that card selected (or a toast appears), and works with any other card selected.

### D. Publish

1. Push `index.html`, `README.md` and `CONTEXT.md` to `main`.
2. Enable GitHub Pages: `gh api -X POST repos/prabhatvverma/rummy/pages -f "source[branch]=main" -f "source[path]=/"`, or have the owner do it in Settings.
3. Verify the live URL loads.

## 4. How to test (the sandbox can't reach the real PeerJS cloud)

- Serve with `python3 -m http.server 8765 -d <dir>`.
- Use Playwright (Chromium, 390×820 viewport).
- Block `unpkg.com` and the Google Fonts hosts.
- Inject a **mock `Peer`** via `add_init_script`, built on `BroadcastChannel("mockpeer")`:
  - each page keeps a registry of its peers
  - `connect` posts `connect`; the receiver creates the connection and emits `connection` and then `open`, followed by an ack
  - `send` posts `data`
- Open two pages in the **same** browser context, because BroadcastChannel doesn't cross contexts. Give page B its own `rummy_me` with an init script guarded by `sessionStorage` so it runs once.
- Scenarios that passed on 26 Nov:
  - create and join
  - lobby seats show on both sides
  - chat with badge and toast
  - deal and alternating turns
  - reaction bubble
  - B reloads and rejoins mid-game
  - host closes the table and B sees the message
- Voice can't be tested in the sandbox. It needs a real two-phone test.

## 5. Known limitations

- The host must keep the page open, or the table ends.
- Strict Wi-Fi can block peer-to-peer connections. A TURN server would fix this but isn't free.
- Hands are not cryptographically private: the host's device sees everything.
- Clocks come from each device, so the timer may drift slightly.
