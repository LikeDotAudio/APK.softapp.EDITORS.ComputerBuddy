# Computer & Server Node Buddy: user manual

This manual uses ASD-STE100 Simplified Technical English.

## Purpose

This editor describes one computer as a compute node block. It holds the chassis, the hardware, the network interfaces and the services. In the APK.audio OS, you can also load a real computer that the bus sees.

## Before you start

- A web browser.
- The repository served over HTTP. The page uses ES modules, so a `file://` address does not work.

## Start the editor

1. In the APK.audio OS, open **Design → Compute & Infrastructure → Computer & Server Node Buddy**.
2. On the portal, open `http://<host>:8080/Softapps/EDITORS/EDITORS.ComputerBuddy/`.
3. Alone, serve this folder over HTTP and open `index.html`.

The portal serves the copy that is in its image. Rebuild `WEB.Frontend-Assets` after you change this repository.

Without the portal, the page has no bus. File functions still work.

## Screen

![Computer & Server Node Buddy](../%F0%9F%93%B8Shots/computer-buddy.png)

*Standalone page with the built-in sample node. The network column is empty because no bus is present.*

- The left column is the live list. The middle column holds the hardware fields.
- The right side shows a front panel in millimetres, the interface table and the service badges.
- The **?** button at the bottom left (or F1) lists inputs, outputs and controls.

## Operate

### Load a real computer

1. Press **Network** to show the column **On the network**.
2. Filter the list by name, IP address or MAC address.
3. Click a computer to load it.
4. Edit any field to stop the live updates.

### Edit the node

1. Type the hostname, operating system, processor, memory, graphics, storage and power.
2. Select the chassis form factor.
3. Press **+ Add Interface** to add a network interface.
4. Type a service name and press **+ Add Service** or Enter.

### Save and open

1. Press **Save & Return**.
2. Outside the CAD, it writes `<hostname>.json` and its `.ifc` twin.
3. Press **Open Block** to load either file.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The list says "No bus here" | The page is not in the APK.audio OS | Open it from the OS, or edit by hand |
| A machine is "kinda" and not "good" | Nothing verified it for 5 minutes | Wait for a new report, or check the agent |
| A machine is "dead" | The bus lost it | Check power and network of that machine |
| A device that is not a computer is listed | The rules give it enough points | Change `config/computer-rules.json` |

## Limits

- The editor only reads the live data. It controls no computer.
- The front panel drawing uses symbols for ports and LEDs. It is not a product drawing.
- The header of this page has no header style. The buttons use the browser style.
