# Contracts kept by EDITORS.ComputerBuddy

Line numbers are from the tree at the time of writing.

## The CAD block bridge: `cad.like.audio/host@1`

The schema is in EDITORS.CAD.Like.audio `contract/host@1/`. The client is the vendored `vendor/apk-softapp/apk-softapp.js`. It posts to `location.origin` only, and takes messages from `window.parent` only.

| Item | Value | Kept at |
|---|---|---|
| Block type | `computer_node` | `js/computerApp.js:42` |
| Host link | `connectHost` | `js/computerApp.js:40` |
| Block fields | block type `computer_node`; see `ComputerNodeModel.toBlock()` | `js/computerModel.js` |
| Editor sends | `editorReady`, `blockChanged`, `blockSave`, `editorClose` | `vendor/apk-softapp/apk-softapp.js:277` |
| Editor receives | `load`, `request` | `vendor/apk-softapp/apk-softapp.js:257` |

## App declaration (`describe`)

Declared with `APKSoftapp.describe()` at `js/computerApp.js:18`. The `?` button (F1) shows these lists in the page.

### Inputs

| Name | From | Line |
|---|---|---|
| Compute node block | the CAD (when opened from a drawing), or Open Block: the .json or its .ifc twin (IFC4X3_ADD2) | 22 |
| Computers on the network | the bus: bare-metal agents, protocol scanners and Discovery presence | 23 |
| Computer rules | config/computer-rules.json (which machines count as computers) | 24 |

### Outputs

| Name | To | Line |
|---|---|---|
| Compute node block | the CAD on Save & Return and on every edit; standalone, Save Model: <hostname>.json and its .ifc twin | 27 |

### Controls

| Name | How | Line |
|---|---|---|
| Network panel | filter and search the live list; click one to load it (it follows the bus until you edit) | 30 |
| Hostname, form factor, OS, CPU, RAM, GPU, storage, power (W) | edit; the chassis drawing follows | 31 |
| + Add Interface | add a network interface row; edit or delete it in the table | 32 |
| + Add Service (or Enter) | add a running service by name; x on its badge removes it | 33 |
| Open Block / Network / Save & Return / Close | header buttons | 34 |

Problem codes from `contracts/problems/problems.json`: `bad_json`, `bad_input`, `file_unreadable`, `not_in_cad`, `bus_missing`, `config_invalid`, `device_stale`, `save_failed`.

## Files

- `<hostname>.json`: the compute node block.
- `<hostname>.ifc`: `IfcCommunicationsAppliance` COMPUTER with one port for each interface.

The IFC code is `js/computerIfc.js`. It follows ISO 16739-1:2024 (IFC4X3_ADD2) as ISO 10303-21 text.

## Bus

Subscribes to `System/BareMetal/{target}/…`, `System/BareMetal/{target}/{node}/timeline`, `System/Protocols/{proto}/Device/…` and `Discovery/{proto}/{deviceId}`. The topic roots come from `APKContracts.Topics`. It publishes nothing. Kept at `js/networkComputers.js:10`.

## Configuration files

| File | Keys |
|---|---|
| `config/computer-rules.json` | `tiers`, `trustMinutes`, `agent`, `ignoreProtocols`, `notComputerModelsRe`, `computerClasses`, `notComputerClasses`, `computerVendors`, `notComputerVendors`, `computerServices`, `nameHintsRe`, `routerScore`, `virtualInterfacesRe`, `virtualInterfaceScore`, `randomisedMacScore`, `formFactorHintsRe` |

## Shared web files (vendored)

| File | What it gives |
|---|---|
| `vendor/apk-contracts/` | `window.APKContracts`: topic builders, presence rule, problem catalogue, design tokens |
| `vendor/apk-softapp/apk-softapp.js` | `window.APKSoftapp`: host bridge, `describe`, problem cards, `saveModel`, `openModel`, `discovered` |
| `vendor/apk-table/` | `window.APKTable`: every table on the page |
| `/FrontEnd/shared/apk-bus.js` | `window.APKBus`, from the portal, not vendored |

The copies are generated. Do not edit them here. The source is `shared/` in the APK.audio monorepo.

## Exported functions and classes

| Name | Kind | Kept at | What the source says |
|---|---|---|---|
| `ComputerApp` | class | `js/computerApp.js:15` |  |
| `COMPUTER_IFC_SCHEMA` | const | `js/computerIfc.js:27` |  |
| `protocolsOf(role)` | function | `js/computerIfc.js:39` | The media transports a NIC's role names (Pset_DistributionPortTypeCable.Protocols); |
| `computerToIfc(block, { name } = {})` | function | `js/computerIfc.js:70` | The compute node block (toBlock) as IFC4X3_ADD2 STEP text. |
| `schemaOf(t)` | function | `js/computerIfc.js:162` | The schema an .ifc text declares (FILE_SCHEMA), '' when none. |
| `computerFromIfc(t)` | function | `js/computerIfc.js:171` | An IFC model → the compute node block: the first IfcCommunicationsAppliance COMPUTER (else the first communications appliance); |
| `fileStemOf` | const | `js/computerIfc.js:209` | The file stem a compute node saves as (the hostname, as Save & Return always named the download). |
| `saveComputerModel(S, host, block, { onRetry } = {})` | function | `js/computerIfc.js:216` | Save: inside the CAD, the block back to the drawing (host.save); |
| `ComputerNodeModel` | class | `js/computerModel.js:4` |  |
| `isTimeline(doc)` | function | `js/networkComputers.js:50` | A contracts BareMetalTimeline post (baremetal-timeline.ts): told by its shape, not its topic. |
| `foldTimeline(doc)` | function | `js/networkComputers.js:56` | The tables at `to`: table → key → {value, unit?, t}, `t` being when that value began (contracts foldTimeline). |
| `macIn(s)` | function | `js/networkComputers.js:71` | The MAC inside any string ("ping_00_07_F5_42_06_A2", "nic:b8:27:eb:…"), as aa:bb:cc:dd:ee:ff, or null. |
| `isRandomisedMac(mac)` | function | `js/networkComputers.js:78` | A locally administered (randomised / virtual) MAC: bit 1 of the first octet. |
| `ago(ms)` | function | `js/networkComputers.js:94` |  |
| `NetworkComputers` | class | `js/networkComputers.js:128` |  |
| `NetworkPanel` | class | `js/networkPanel.js:23` |  |

## Launcher entry and tests

`display.json` names the launcher entry. `npm test` runs `node --test` (`package.json`).

## Audit additions

### Block `computer_node`

| Field | Content | Kept at |
|---|---|---|
| Keys | `type, id (compute_<hostname>), hostname, formFactor, os, cpu, ram, gpu, storage, powerWatts, interfaces, services, source?` | `js/computerModel.js:66` |
| `interfaces[]` | `name, ip, subnet, mac, speed, role, vlan` | `js/computerModel.js:23` |
| Live pick | adds `model`, `vendor`, `source {kind: 'network', identity, tier, score, reasons[{why, score}], live {state, why}, protocols}` | `js/networkComputers.js:472` |
| Speeds offered | `1`, `2.5`, `10`, `25`, `100 Gbps` | `js/computerApp.js:11` |

The model reads `model` and `vendor` from no block: `toBlock()` of the editor drops them.

### Bus payloads read

| Source | Payload | Kept at |
|---|---|---|
| Bare metal table | array of `{node, key, value, unit?, last_seen}`; sections `identity/device_manifest`, `host`, `host/filesystem_layout`, `network/interfaces_and_vlans` (keys `<iface>.<attr>`: `ipv4, netmask, mac, speed, state, vlan`) | `js/networkComputers.js:183`, `js/networkComputers.js:445` |
| Timeline | `{from, to, node?, baseline{table{key{value, unit}}}, deltas[{table, key, value, unit, t}]}` | `js/networkComputers.js:50` |
| Status object | `hostname` or `node`, `status`, `reason`, `mac`, `probe` | `js/networkComputers.js:200` |
| Scanner fields | `device_class, manufacturer, model, name, ips, mac, serial, router, gateway, interface, notes, state`; an empty payload removes the field | `js/networkComputers.js:159` |
| Ignored | protocols in `ignoreProtocols`; `nic` kind `Interface`; `Discovery/_…` | `js/networkComputers.js:171`, `js/networkComputers.js:243` |
| Presence | `lastDiscovered`, `lastOnline`, `lastOffline`, judged by `discoveryPresenceActive` | `js/networkComputers.js:423` |
| Client id | `computer-buddy-<random>`; the panel also subscribes `Discovery/{proto}/…` for each protocol it saw | `js/networkPanel.js:76`, `js/networkPanel.js:98` |

### Classification rules (`config/computer-rules.json`)

Tiers `computer` 60, `likely` 30, `unsure` -29, else `not`. A self-reporting agent is always `computer` unless its target is in `agent.notComputerTargets`. A fact older than `trustMinutes` (5) is `kinda`; an offline agent or an inactive presence is `dead` (`js/networkComputers.js:389`, `js/networkComputers.js:400`).

### IFC, page and files

| Item | Content | Kept at |
|---|---|---|
| IFC | `IfcCommunicationsAppliance` COMPUTER and its type; `Pset_ElectricalDeviceCommon.NominalPowerConsumption`, `APK_AVDevice.RackUnits`, `APK_Computer`, `APK_Identity`, per port `APK_NetworkPort`; units mm and W | `js/computerIfc.js:113` |
| Role words to protocols | Dante, AES67, SMPTE ST 2110, NDI, PTPv2 | `js/computerIfc.js:39` |
| Read rule | the first appliance with type COMPUTER, else the first appliance | `js/computerIfc.js:171` |
| Table id | `computer-interfaces` | `js/computerApp.js:277` |
| Page classes | the Network button toggles `net-hidden` on `body` | `js/computerApp.js:135` |

## Audit coverage

Read in full: `js/computerModel.js`, `js/computerApp.js`, `js/computerIfc.js`, `js/networkComputers.js`, `js/networkPanel.js`, `config/computer-rules.json`.
Not read: `index.html`, `css/theme.css`, `display.json`, `package.json`, `README.md`, `scripts/vendor-ifc.mjs` (same bytes, read in EDITORS.AdapterBuddy), `tests/`, `vendor/`.
