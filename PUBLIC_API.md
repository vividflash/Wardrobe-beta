# API access

API access lets other programs control Wardrobe: a button deck (Elgato Stream Deck, LoupixDeck), a Stream Deck button that sends a web request, a plugin, or your own script. They can swap items, apply presets, use **Undo** and **Random Outfit**, lock and unlock items, switch expressions, and read what you are wearing.

- It only listens on this PC (`127.0.0.1`). Other devices on your network cannot reach it.
- It is off until you turn it on.
- It knows nothing about a specific deck. Anything that can send a web request can use it.
- Every action does exactly what the matching button in Wardrobe does, with the same rules, messages and **Undo** steps. It works with VTS running (live) and with VTS closed (offline), like the window.

This page is complete on its own: with only this file you can use every request.

## Turn it on

1. Open **Settings** and click **Advanced**.
2. In **API access**, switch on **Enable API access**.
3. Click **Save Settings**.

The line under **Enable API access** then says where it listens, for example "Listening on http://127.0.0.1:47110". If it cannot start (for example because another program uses the port), the line says why.

| Setting | Default | What it does |
|---|---|---|
| **Enable API access** | Off | Starts or stops the API when you click **Save Settings**. No restart needed. |
| **API access port** | 47110 | The port, from 1024 to 65535. Change it only if another program already uses 47110. |
| **Key** | made the first time you turn the API on | Every request must carry it. It is shown masked. **Copy Key** copies it. **New Key...** makes a new one, after asking. The old key stops working at once. |

## Find the address and the key

While the API runs, Wardrobe writes this file and deletes it when the API stops or Wardrobe quits:

`%APPDATA%\Wardrobe\api.json`

```json
{ "api": 1, "appVersion": "1.0.0", "port": 47110, "baseUrl": "http://127.0.0.1:47110/v1/", "key": "<key>", "pid": 12345 }
```

| Field | Meaning |
|---|---|
| `api` | The API version (the `1` in `/v1/`). |
| `appVersion` | Wardrobe's version. |
| `port` | The port the API listens on. |
| `baseUrl` | Put the request paths after this. |
| `key` | The key to send with every request. |
| `pid` | Wardrobe's process id. |

If the file is missing, the API is off. If the file is there but the process `pid` is not running, or the ping below fails, the file is left over and Wardrobe is not reachable at that address. A program that cannot read the file can try the default address `http://127.0.0.1:47110/v1/ping`.

**Ping** needs no key:

```
GET http://127.0.0.1:47110/v1/ping
```

```json
{ "ok": true, "app": "Wardrobe", "api": 1, "appVersion": "1.0.0" }
```

Nothing else works without the key.

## Send the key

Every request except `/v1/ping` must carry the key, in one of three ways:

- Header `X-Wardrobe-Key: <key>`
- Header `Authorization: Bearer <key>`
- Query `?key=<key>` at the end of the URL. Use this for tools that can only send a URL, such as a simple Stream Deck web request button.

A missing or wrong key answers 401 `unauthorized`.

Other rules:

- Use `127.0.0.1` or `localhost` as the address. Any other host name is refused (403 `forbidden`).
- Requests from web pages are refused (403 `forbidden`): a request with an `Origin` header never works, so a browser tab cannot use the API.
- Keep the key private. Anyone with the key and access to this PC can control Wardrobe. If it leaks, click **New Key...**: the old key stops working at once. Programs that read `api.json` pick up the new key; URLs with `?key=` must be updated by hand.

## Quick start

Replace `<key>` with your key (**Copy Key**).

**Stream Deck web request button** (one URL, GET or POST):

```
http://127.0.0.1:47110/v1/outfit/undo?key=<key>
http://127.0.0.1:47110/v1/presets/Stream%20Outfit/apply?key=<key>
http://127.0.0.1:47110/v1/items/Maid_Dress/toggle?key=<key>
```

**PowerShell**, reading the key from `api.json`:

```powershell
$api = Get-Content "$env:APPDATA\Wardrobe\api.json" -Raw | ConvertFrom-Json
$h = @{ 'X-Wardrobe-Key' = $api.key }
Invoke-RestMethod -Uri ($api.baseUrl + 'state') -Headers $h
Invoke-RestMethod -Method Post -Uri ($api.baseUrl + 'outfit/random') -Headers $h
```

**PowerShell**, saving the current outfit as a preset with a JSON body:

```powershell
Invoke-RestMethod -Method Post -Uri ($api.baseUrl + 'presets') -Headers $h -ContentType 'application/json' -Body '{"name":"Stream Outfit"}'
```

**curl**:

```
curl -H "X-Wardrobe-Key: <key>" http://127.0.0.1:47110/v1/items?worn=true
curl -X POST -H "X-Wardrobe-Key: <key>" http://127.0.0.1:47110/v1/items/Maid_Dress/on
```

## Responses

All answers are JSON (UTF-8), except icons, which are PNG images.

### Reads

Reads use GET only. Any other method answers 400 `bad_request`.

```json
{ "ok": true, "mode": "live", "data": { ... } }
```

`mode` is `live` (VTS is connected) or `offline` (VTS is closed). `data` is the object or list the endpoint returns.

### Actions

Actions accept POST and GET. GET does the same thing; it exists so one-URL tools work. Actions need no body, except the optional JSON bodies of preset save and rename.

When the action finished:

```json
{ "ok": true, "done": true, "actionId": 41, "mode": "live", "message": "Put on Maid Dress", "state": { "mode": "live", "items": [ ... ] } }
```

| Field | Meaning |
|---|---|
| `done` | `true`: the action finished. |
| `actionId` | A number for this action, to match it with `action` events (see [Live updates](#live-updates)). Numbers restart with each Wardrobe run. |
| `mode` | `live`: VTS changed. `offline`: saved for the next VTS start. |
| `message` | The text Wardrobe's message bar shows for it. |
| `state` | The outfit after the action, the same as `outfit` in `GET /v1/state`. |

### Waiting

Outfit actions run one after the other in Wardrobe's outfit queue, in the order they arrive, mixed with your clicks in the window. The other actions (settings, favorites, saving and renaming presets, loading a model, connecting to VTS, expressions, showing or quitting the window) start at once.

- By default the answer comes when the action finished, after at most 15 seconds. With VTS running, an action that puts on or takes off items reads VTS's scene again before it answers, so `state` and any read right after it show the items as they now are.
- If the action is still running after 15 seconds (queued behind others, or VTS still starting), the answer is HTTP 202 and the action keeps running:

```json
{ "ok": true, "done": false, "actionId": 41, "mode": "live" }
```

- Add `?wait=false` to get that 202 answer at once without waiting.
- To learn how a 202 action ended, watch its `action` event on the [WebSocket](#live-updates).

### Errors

An error has an HTTP status and this body:

```json
{ "ok": false, "error": { "code": "not_found", "message": "No item \"Maid_Dres\" in the catalog." } }
```

| Code | HTTP | When |
|---|---|---|
| `bad_request` | 400 | Unknown action word, bad query value, bad JSON body, a read sent as POST |
| `unauthorized` | 401 | Key missing or wrong |
| `forbidden` | 403 | Wrong host name, or the request has an `Origin` header |
| `not_found` | 404 | Unknown endpoint, item, category, preset, model, expression or setting |
| `not_allowed` | 409 | Wardrobe would refuse it now, for example: the action needs VTS, the loaded model is not a head, no Main Model with VTS closed, nothing to undo, unsaved edits before **Connect VTube Studio**, or an item without Loading Settings. `message` is Wardrobe's own refusal text. |
| `vts_refused` | 409 | VTS refused Wardrobe. Use **Allow Again** (`/v1/vts/allow-again`). |
| `failed` | 500 | The action ran and failed (swap, lock or write failed). `message` is Wardrobe's failure text. |

The `message` texts are meant for people. Programs should check `code`.

Wardrobe asks no questions for API actions. Where the window asks first (for example **Remove All...**), the button press is the confirmation. **Undo** brings outfit changes back.

## Names and ids

Ids in a URL path must be URL-encoded: a space becomes `%20`, for example `/v1/presets/Stream%20Outfit/apply`. Query values (`?name=`) are URL-encoded too; there `+` also means a space.

| Thing | Id | Where to look it up |
|---|---|---|
| Item | Its file name as VTS lists it, for example `Custom_PRISM_Body_2k` or `Winter_Sit_Body.png`. Not upper or lower case sensitive. It only changes when the file is renamed in Wardrobe. | `file` in `GET /v1/items` |
| Category (tab) | The stored category name: `body`, `accessories`, `tails`, `wings`, a category you made, `Uncategorized` (shown as **New Assets**) or `Extra Assets`. Never the shown label. Not case sensitive, so `Body` works too; answers give it as stored. | `id` in `GET /v1/categories` |
| Preset | Its `id` (8 characters, stays the same when you rename the preset) or its name (not case sensitive). If an id and a name clash, the id wins. | `id` and `name` in `GET /v1/presets` |
| Model | VTS's model id. With VTS closed it is the same id. | `id` in `GET /v1/models` |
| Expression | The `.exp3.json` file name, including `.exp3.json`, plus its owner: `head`, or the item's file name. Not case sensitive. | `owner` and `file` in `GET /v1/expressions` |
| Setting | The setting's key, for example `lockItemsAfterSwap`. | [Settings](#settings) below |

The ids stay the same when Wardrobe restarts, so you can put them in buttons.

## Endpoint reference

Paths are shown without the base `http://127.0.0.1:47110`. Add the key to each request (see [Send the key](#send-the-key)). Reads are GET only. Actions take GET or POST, plus `?wait=false` if you do not want to wait.

### State and catalog reads

| Request | Returns |
|---|---|
| `GET /v1/ping` | Is Wardrobe there? No key needed. |
| `GET /v1/state` | Everything a deck shows, in one object (below). |
| `GET /v1/items` | Every item. Filters: `?category=<id>`, `?worn=true` or `?worn=false`. |
| `GET /v1/items/{file}` | One item. |
| `GET /v1/items/{file}/icon?size=144` | The item's card icon as a square PNG. |
| `GET /v1/categories` | The outfit tabs in the order the left column shows them. |
| `GET /v1/presets` | Your presets in the order of the preset chips. |
| `GET /v1/models` | Your models, all types. |
| `GET /v1/models/{id}/icon?size=144` | The model's icon as a square PNG. |
| `GET /v1/expressions` | The head's expressions and those of the worn items. |
| `GET /v1/settings` | The settings you can switch through the API. |

#### GET /v1/state

```json
{
  "api": 1,
  "connection": { "state": "live", "pill": "Ready (Live)", "vtsVersion": "1.32.5" },
  "head": { "id": "abc123...", "name": "Custom PRISM Main 2K", "kind": "head" },
  "workingHead": { "id": "abc123...", "name": "Custom PRISM Main 2K" },
  "outfit": { "mode": "live", "items": [ { "file": "Custom_PRISM_Body_2k", "name": "Custom PRISM Body 2K", "category": "body", "count": 1 } ] },
  "queue": { "running": "Swapping Maid Dress...", "queued": 1 },
  "undo": { "available": true, "label": "Put On Maid Dress" },
  "settings": { "lockItemsAfterSwap": true, "fastLockedSwaps": true, "restoreModelPositionAfterSwap": false, "reapplyLastLoadoutOnModelLoad": true, "preloadOnVtsExit": true },
  "lastSwapMs": 912
}
```

| Field | Meaning |
|---|---|
| `connection.state` | `live` (**Ready (Live)**), `offline` (**Ready (Offline)**), `connecting` (**Connecting...** or **Click Allow in VTS**: connecting, authenticating or waiting for you to allow Wardrobe in VTS), `refused` (**Not Allowed**: VTS refused Wardrobe), `no_files`, `loading`, `save_failed`. |
| `connection.pill` | The text of the status pill at the top of the window. |
| `connection.vtsVersion` | VTS's version. |
| `head` | The head loaded in VTS. `null` with VTS closed or when no model is loaded. |
| `workingHead` | The **Main Model**. `null` when none is set. |
| `outfit.items` | What the **Wearing Now** strip shows: the loaded items with VTS running, the outfit planned for the next start with VTS closed. Same order as the strip (body first). `count` is how many of that item are on. |
| `queue.running` | The outfit change running now, or `null`. `queue.queued`: how many wait behind it. |
| `undo.available` | Whether **Undo** can do something now. `undo.label` names the change it would undo. |
| `settings` | The same object as `GET /v1/settings`. |
| `lastSwapMs` | How long the last swap took, in milliseconds. |

#### Item object (GET /v1/items)

```json
{ "file": "Maid_Dress", "name": "Maid Dress", "category": "body", "categoryLabel": "Body",
  "type": "live2d", "isBody": true, "multi": false, "hasLoadingSettings": true,
  "worn": 1, "favorite": false, "customizable": true, "iconUrl": "/v1/items/Maid_Dress/icon" }
```

| Field | Meaning |
|---|---|
| `file` | The item id. |
| `name` | The name Wardrobe shows. |
| `category` | The stored category name (the category id). `categoryLabel` is the name the tab shows. |
| `type` | `live2d`, `picture`, `gif`, `animation`, or another type VTS adds later. |
| `isBody` | The item is on the **Body** tab. |
| `multi` | You can wear more than one of it at a time. |
| `hasLoadingSettings` | The item has Loading Settings. |
| `worn` | How many are on (with VTS closed: how many are planned for the next start). |
| `favorite` | The card has its star. |
| `customizable` | You can edit it on the Customizer page. |
| `iconUrl` | Path of its icon. Add the key when you fetch it. |

Items hidden by **Item Resolution** (2K Only, 4K Only) are left out, like on the tabs, unless they are worn.

#### Other reads

- **Category**: `{ "id": "body", "label": "Body", "itemCount": 12, "wornCount": 1 }`.
- **Preset**: `{ "id": "1a2b3c4d", "name": "Stream Outfit", "items": ["Maid_Dress"], "missing": [], "worn": "all" }`. `items` lists the item files. `missing` lists those no longer in VTS's Items folder. `worn` compares the preset with what you wear now: `all`, `some` or `none`, so a button can light up while its preset is on.
- **Model**: `{ "id": "...", "name": "...", "kind": "head", "loaded": true, "workingHead": true }`. `kind` is `head`, `full` (shown as Custom Model), `part` or `static`. `loaded` is true for the model loaded in VTS.
- **Expression**: `{ "owner": "head", "file": "Smile.exp3.json", "name": "Smile", "active": true, "hotkey": true, "favorite": false }`. `owner` is `head` or the item's file name. `active`: with VTS running, whether VTS has it on; with VTS closed, whether it is on when the head loads. `hotkey`: the expression has a VTS hotkey. With VTS closed the list shows the Main Model and the items planned for the next start.
- **Settings**: `{ "lockItemsAfterSwap": true, "fastLockedSwaps": true, "restoreModelPositionAfterSwap": false, "reapplyLastLoadoutOnModelLoad": true, "preloadOnVtsExit": true }`.

#### Icons

`/v1/items/{file}/icon` gives the item's rendered card icon, or else the creator's icon. `/v1/models/{id}/icon` gives the model's icon. Both are square PNGs. `size` is the width in pixels, from 16 to 512 (default 144). Without an icon the answer is 404 `not_found`.

### Items

`{file}` is the item id. These do what the item's card and its menu do, on every tab, including **New Assets** and **Extra Assets**.

| Request | Same as |
|---|---|
| `/v1/items/{file}/click` | Clicking the card: a worn single item comes off, otherwise one goes on; a multi item gets one more. A Live2D item on **New Assets** is put on (the API never opens Edit Placement). |
| `/v1/items/{file}/toggle` | On/off: worn (any count) means **Take Off**, not worn means **Put On**. The best choice for a deck's on/off button, for every item. |
| `/v1/items/{file}/on` | **Put On**. On a worn multi item, adds one more. |
| `/v1/items/{file}/off` | **Take Off** (every copy). |
| `/v1/items/{file}/add` | **+** (one more copy). A single item that is on already answers `not_allowed`. |
| `/v1/items/{file}/remove-one` | **-** (takes off the newest copy). An item that is not on answers `not_allowed`. |
| `/v1/items/{file}/favorite?value=toggle` | The star. `value` is `true`, `false` or `toggle` (also `on`, `off`). Default `toggle`. |

The first time you use an item from **New Assets** or **Extra Assets**, the API loads it but does not show the **Move Item** dialog. The item stays on its tab, and the dialog shows the next time you click it in the window. While that dialog is open in the window, the API answers `not_allowed` for that item.

With VTS closed, these plan the outfit for the next VTS start, like the cards do.

### Outfit

| Request | Same as |
|---|---|
| `/v1/outfit/undo` | **Undo** (Ctrl+Z). |
| `/v1/outfit/random` | **Random Outfit** (the dice). |
| `/v1/outfit/remove-all` | **Remove All Outfit Items...** on the **My Model** tab, without the question. |
| `/v1/categories/{id}/remove-all` | A tab's **Remove All...**, without the question. `{id}` is the category id. |

### Lock

| Request | Same as |
|---|---|
| `/v1/lock` | **Lock Items** on the **My Model** tab: locks the worn items without reloading the head. Needs VTS. |
| `/v1/lock-in` | **Lock In Place** on **New Assets** or **Extra Assets**. Reloads the head for a few seconds when an item is neither locked nor has a saved spot. Needs VTS. |
| `/v1/unlock` | **Unlock Items** (in the **...** menu under **Lock In Place**). With VTS closed, the items start unlocked at the next VTS start. |

### Presets

`{id}` is the preset id or name.

| Request | Same as |
|---|---|
| `/v1/presets/{id}/apply` | Clicking the preset chip, with the expressions the preset sets. Items that are no longer there are skipped, with the same message as in the window. |
| `POST /v1/presets` with body `{"name":"Stream Outfit"}`, or `/v1/presets/save?name=Stream%20Outfit` | **Save Current as Preset**. If a preset with that name exists, the answer is `not_allowed`, unless you add `"overwrite": true` to the body or `&overwrite=true` to the URL. |
| `POST /v1/presets/{id}/rename` with body `{"name":"New Name"}`, or `/v1/presets/{id}/rename?name=New%20Name` | **Rename...** on the chip. A name another preset already has answers `not_allowed`. |

`GET /v1/presets` is the read; `POST /v1/presets` saves. The save URL `/v1/presets/save?name=...` works with GET and POST.

### Models and VTS

| Request | Same as |
|---|---|
| `/v1/models/{id}/load` | Clicking a model on the **All Models** page or under **Switch Model**. With VTS closed it picks the **Main Model**. |
| `/v1/vts/connect` | **Connect VTube Studio**: connects, and starts VTS through Steam only if it is closed. If Wardrobe has unsaved edits, it answers `not_allowed` (the API never answers the Save or Discard question). Already connected: success with "Wardrobe is connected to VTube Studio." |
| `/v1/vts/allow-again` | **Allow Again**, after VTS refused Wardrobe. If VTS has not refused Wardrobe, it answers `not_allowed`. |

### Expressions

`{file}` is the `.exp3.json` file name, `{item}` the item's file name.

| Request | Same as |
|---|---|
| `/v1/expressions/head/{file}/toggle` (also `/on`, `/off`) | The head's expression chip on the **My Model** tab, or its tile on the **Hotkeys** page. With VTS closed it changes which expressions are on when the head loads (after a backup), and needs a **Main Model**. |
| `/v1/expressions/items/{item}/{file}/toggle` | The tile of a loaded item's expression on the **Hotkeys** page. Needs VTS, the item must be loaded, and the expression needs a VTS hotkey. With VTS closed it answers `not_allowed`, like the disabled tile. |
| `/v1/expressions/head/deactivate-all` | **Deactivate All** on the **My Model** tab. |
| `/v1/expressions/head/{file}/favorite?value=toggle` | The star of a head expression. |
| `/v1/expressions/{item}/{file}/favorite?value=toggle` (also `/v1/expressions/items/{item}/{file}/favorite`) | The star of an item expression. |

Item expressions only take `toggle`. VTS does not report whether an item expression is on, so `/on` and `/off` answer `not_allowed`.

For `favorite`, `value` is `true`, `false` or `toggle` (also `on`, `off`). Default `toggle`. The answer's message says "... is a favorite." or "... is not a favorite."

### Settings

The switches of **Settings > Outfit Swaps**:

| Request | Effect |
|---|---|
| `/v1/settings/{key}/on`, `/v1/settings/{key}/off`, `/v1/settings/{key}/toggle` | Sets the one setting and saves it, like **Save Settings** would. The **Settings** page shows the new value and keeps your other unsaved changes. |

| Key | Setting |
|---|---|
| `lockItemsAfterSwap` | **Lock Items After Each Swap** |
| `fastLockedSwaps` | **Fast Locked Swaps** (needs **Lock Items After Each Swap** on; otherwise changing it answers `not_allowed`) |
| `restoreModelPositionAfterSwap` | **Restore Model Position After Swap** |
| `reapplyLastLoadoutOnModelLoad` | **Re-Apply Last Outfit on Head Load** |
| `preloadOnVtsExit` | **Preload Last Outfit When VTS Closes** |

An unknown key answers 404 `not_found`. The answer's message says, for example, "Lock Items After Each Swap is on."

### App

| Request | Effect |
|---|---|
| `/v1/app/show` | Shows the Wardrobe window and brings it to the front (like **Show** in the tray menu). |
| `/v1/app/quit` | Quits Wardrobe, without asking about unsaved changes. |

## Live updates

To show live state on deck buttons, keep one WebSocket open:

```
ws://127.0.0.1:47110/v1/events?key=<key>
```

You can also send the key as a header (`X-Wardrobe-Key` or `Authorization: Bearer`) on the connect request. The same host name and `Origin` rules apply as for normal requests.

Each message is one JSON text frame: `{ "type": "...", "data": { ... } }`. On connect Wardrobe sends `hello` (`{ "api": 1, "appVersion": "..." }`), then one `state` with the full `GET /v1/state` object. After that, each change sends the new full value of that part, so you never have to merge anything:

| Type | Data | Sent when |
|---|---|---|
| `state` | The full state | On connect, and after Wardrobe reconnects to VTS |
| `outfit` | `state.outfit` | Worn or planned items changed (from the API, the window, VTS, or the outfit being put back on) |
| `connection` | `state.connection` | The status pill changed |
| `head` | `{ head, workingHead }` | A head was loaded or the Main Model changed |
| `queue` | `state.queue` | An outfit change started, finished or was queued |
| `undo` | `state.undo` | The **Undo** history changed |
| `settings` | `state.settings` | One of the API's settings changed |
| `catalog` | `{}` | Items, categories, favorites, file names or icons changed. Read `GET /v1/items` again. |
| `presets` | The `GET /v1/presets` list | A preset was saved, renamed or deleted, or an outfit change altered a preset's `worn` |
| `expressions` | The `GET /v1/expressions` list | An expression turned on or off, or the list changed |
| `action` | `{ actionId, phase, label, message, error }` | API actions only (see below) |

Example:

```json
{ "type": "outfit", "data": { "mode": "live", "items": [ { "file": "Maid_Dress", "name": "Maid Dress", "category": "body", "count": 1 } ] } }
```

**Action events.** Every API action sends `action` events with its `actionId`. `phase` is `queued`, `started`, `done` or `failed`. `label` is the request path after `/v1/`, decoded (for example `items/Maid Dress/on`). `message` is the result text. `error` (`{ code, message }`) is only there on `failed`. Action events are never merged: you get every phase of every action.

**Merging.** All other event types are sent at most once per 100 ms each. If a type changes faster, you get one message with the newest value.

**Keeping the connection.** Wardrobe sends a WebSocket ping every 30 seconds. If you miss two, reconnect. When Wardrobe quits or the API is turned off, the socket closes with code 1001. Messages you send to Wardrobe on the socket are ignored.

## Stream Deck and LoupixDeck

**One-URL buttons.** For a Stream Deck button that sends a web request (GET or POST) to a URL, use an action URL with `?key=` at the end. Copy the key with **Copy Key**.

```
http://127.0.0.1:47110/v1/presets/Stream%20Outfit/apply?key=<key>
http://127.0.0.1:47110/v1/items/Maid_Dress/toggle?key=<key>
http://127.0.0.1:47110/v1/outfit/undo?key=<key>
http://127.0.0.1:47110/v1/outfit/random?key=<key>
http://127.0.0.1:47110/v1/lock?key=<key>
http://127.0.0.1:47110/v1/settings/lockItemsAfterSwap/toggle?key=<key>
```

To find the ids for your buttons, open `GET /v1/items`, `GET /v1/presets` or `GET /v1/categories` (for example with the PowerShell lines in [Quick start](#quick-start)). Remember to URL-encode spaces as `%20`. If you click **New Key...**, update the key in every button.

**Plugins** (Stream Deck or LoupixDeck): read `%APPDATA%\Wardrobe\api.json` for the address and key, keep one WebSocket open on `/v1/events` for live button images (for example a preset button that lights up when its `worn` is `all`, or item buttons with icons from `/v1/items/{file}/icon`), and send actions with the `X-Wardrobe-Key` header.

## Technical details

- HTTP/1.1. Every answer closes the connection (`Connection: close`).
- Request headers at most 16 KB, body at most 64 KB. Send a body as JSON with a `Content-Length` header; a chunked body answers 400.
- A body must be a JSON object.
- Query values `wait`, `worn` and `overwrite` take `true` or `false`. Anything else answers 400.
- An unknown action word on a known path (for example `/v1/items/Maid_Dress/wear`) answers 400 `bad_request`. A path Wardrobe does not know at all answers 404 `not_found`.
- No CORS headers are sent.
- Each action request is written to Wardrobe's log as one line (method, path and result), never with the key. Reads and events are not logged.

## Not in the API

- **Deleting a preset.** A button press could lose a saved outfit, and **Undo** cannot bring it back. Delete presets in the window (right-click the chip, **Delete...**). The path answers 404 `not_found`.
- Things that need the window and editing, not a button: the Customizer page, Edit Placement, the Loading Settings window, **Rename File...**, icon rendering, restoring backups, adding missing hotkeys, changing a model's type, **Forget VTS Token...**, and the other Settings rows.

## Versions

The `/v1/` in the path is the API version. It is the same number as `api` in `/v1/ping` and `api.json`.

Within v1, changes only add things: new endpoints, new fields, new event types, new error codes. Nothing you use is removed or changed, so ignore fields and event types you don't know. A change that breaks things would get a new `/v2/`, and Wardrobe would then serve both for at least one release.
