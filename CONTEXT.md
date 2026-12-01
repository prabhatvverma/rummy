# Rummy Table — handoff context

Paste this file and `index.html` into a new chat (or point the chat at the GitHub repo once the files are pushed). It describes what exists, how it works, and the next set of changes.

## 1. What this is

- **Rummy Table**: a free online 10-card rummy game for 2–4 players, playable on phones with no sign-up.
- **Owner:** Prabhat Verma (GitHub `prabhatvverma`).
- **Repo:** https://github.com/prabhatvverma/rummy (public, `main` branch).
- **Live URL:** https://prabhatvverma.github.io/rummy/ (GitHub Pages: main branch, root).
- **Code:** one self-contained file, `index.html` (~1,220 lines of HTML, CSS and JS, no build step). The only external script is PeerJS 1.5.5 from unpkg. Fonts are Rye and Libre Franklin from Google Fonts.
- **Older version:** a Claude-hosted artifact needed players to log in to Claude. It is retired in favour of this public version.

### GitHub access status

The Claude GitHub App is installed on the repo, so Claude can push to `main`. Turning GitHub Pages settings on or off has to be done by the owner in **Settings → Pages**.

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
- Single deck, so `deckIdx` is always 0. Printed jokers are `"J-X-0"` and `"J-X-1"`.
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

## 3. Change log

### 30 Nov 2026 (done, live)
- **A. Single deck.** 52 cards + 2 printed jokers (54). `refillStock()` shuffles the discard pile (minus its top card) into a new deck when the stock runs out, and `drawStock()` returns `null` if nothing is left. Checked with 200 simulated bot-only games (2–4 players): no deadlocks, 54 unique cards at every step, 3 reshuffles.
- **B. Animations.** `deal()` sets `dealId`, and `turnAt` is pushed back by `DEAL_MS` (2600 ms) so the first turn and the bots wait. When a client sees a new `dealId`, `dealAnim()` flies card backs from the deck to each player round-robin. The hand, the wild card and the first discard then flip in. Tapping the `#fx` overlay skips it. Every move now writes `G.act = {id, by, draw:"stock"|"pile", drawCard, disc}`, and `flyAct()` animates the draw and/or discard for all players. All animation is off with `prefers-reduced-motion`.
- **C. Picked-card rule.** `G.picked` holds the card taken from the discard pile; `nextTurn` clears it. Discard and Show refuse that card with a toast, and it shows a NEW badge in the hand. `autoMove` and `botPlay` exclude it.
- **D.** Published on GitHub Pages (main / root): https://prabhatvverma.github.io/rummy/

### 1 Dec 2026 (fix)
- **Bug:** `commitEnd` was lost in the peer-to-peer port. It broke bot shows (the table froze on a bot's turn), player shows, removing players, drop and leave. It's restored, and a lint check (`eslint no-undef`) now passes.
- Bot moves are wrapped in try/catch and retried, and the host's Skip button also works on bots.
- When the deck runs out and the discard pile is reshuffled, everyone sees a toast (`G.reshuffles` counter).

### 1 Dec 2026 (results screen)
- After a round, each hand is shown the way it was scored (`revealHTML`, `scoredLayout`, `orderMeld`):
  - melds are grouped and labelled Pure sequence, Sequence or Set
  - wild cards sit in the gaps they fill, and spare jokers join a sequence
  - leftover cards are grouped as "Unmatched · N pts"
  - a short note explains special cases: no pure sequence (sets show their own points, because they still count), only 1 sequence, drop, or wrong show
  - the winner is listed first

### Ideas not built yet
- A TURN server for strict networks.
- Optional 2-deck mode for 5–6 players.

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
