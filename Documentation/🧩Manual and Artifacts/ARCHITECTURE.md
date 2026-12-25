# Architecture of EDITORS.ComputerBuddy

Plain ES modules and one HTML page. No build step. No server of its own.

## Flow

```text
index.html
  vendor scripts: APKContracts, APKBus (from the portal), APKSoftapp, APKTable
  js/computerApp.js  (the page)
    -> js/computerModel.js  (model)
    -> js/computerIfc.js  (IFC twin)
  parent window (CAD)  <-- cad.like.audio/host@1: computer_node -->  this page
```

## Modules

| File | Lines | First line of its own description |
|---|---:|---|
| `js/computerApp.js` | 331 | APKSoftapp.esc when the client is loaded; the same five-character escape in node tests. |
| `js/computerIfc.js` | 222 | computerIfc.js — THE COMPUTE NODE BLOCK'S .IFC TWIN (ROAD-3583). Save Model writes the native block |
| `js/computerModel.js` | 111 | No header comment |
| `js/networkComputers.js` | 544 | networkComputers.js — THE REAL COMPUTERS ON THE NETWORK, read off the bus. |
| `js/networkPanel.js` | 166 | networkPanel.js — the "On the network" column: the real computers on the bus. |

## State and tests

The page holds the model in memory. It writes nothing to `localStorage`. Tests run under Node with `npm test`; they drive the model, the IFC writer and the host link without a browser.
