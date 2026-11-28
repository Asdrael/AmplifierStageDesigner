# Amplifier Stage Designer v0.4 — User Manual

Version 0.4 (beta) · November 2026

## Contents

1. [What ASD is](#what-asd-is)
2. [Getting started](#getting-started)
    - [The screen](#the-screen)
3. [The signal chain](#the-signal-chain)
    - [Canvas and strip](#canvas-and-strip)
    - [Blocks](#blocks)
    - [Pins and lines](#pins-and-lines)
    - [Selecting, moving, copying](#selecting-moving-copying)
4. [Editing parts](#editing-parts)
    - [Values](#values)
    - [Pots](#pots)
    - [Test parts](#test-parts)
    - [Stages](#stages)
    - [Interstages](#interstages)
5. [Switches and grounds](#switches-and-grounds)
    - [Switch elements](#switch-elements)
    - [Groups](#groups)
    - [Grounds](#grounds)
6. [Power supply](#power-supply)
    - [Ideal supply or dropping chain](#ideal-supply-or-dropping-chain)
    - [Input and rectifier](#input-and-rectifier)
    - [Nodes, branches and the tree](#nodes-branches-and-the-tree)
    - [Ripple](#ripple)
    - [Rectifier ringing](#rectifier-ringing)
    - [Supply on the canvas](#supply-on-the-canvas)
7. [Frequency response and scoping mode](#frequency-response-and-scoping-mode)
    - [Reading and comparing curves](#reading-and-comparing-curves)
    - [Speaker impulse responses](#speaker-impulse-responses)
    - [Compact and extended](#compact-and-extended)
8. [The Scope](#the-scope)
    - [Scope settings](#scope-settings)
    - [Running the Scope](#running-the-scope)
9. [Full schematic, export and parts list](#full-schematic-export-and-parts-list)
    - [Export an image or PDF](#export-an-image-or-pdf)
    - [Parts list](#parts-list)
10. [Saving and loading](#saving-and-loading)
11. [Warnings and what the numbers mean](#warnings-and-what-the-numbers-mean)
    - [How ASD gets its numbers](#how-asd-gets-its-numbers)
12. [Known limits of v0.4](#known-limits-of-v04)
    - [Feedback](#feedback)
13. [Mouse and keyboard](#mouse-and-keyboard)

---

## What ASD is

Amplifier Stage Designer (ASD) helps you design guitar valve amplifiers block by block and see what each choice does before you build. It runs in your browser from a single page; nothing is installed and your designs stay on your computer.

For any design, ASD works out:

- **DC conditions**: plate, cathode and screen voltages, currents and dissipation for every tube, from the tube models and your supply ([Power supply](#power-supply)).
- **Frequency response**: the small-signal gain of every stage and of the whole amp, with the knobs as set ([Frequency response and scoping mode](#frequency-response-and-scoping-mode)).
- **Power supply**: node voltages under load, ripple, and the rectifier's behaviour.
- **Waveforms**: the [Scope](#the-scope) simulates the circuit in the time domain at one frequency, so you can see clipping and harmonics.
- **Warnings**: parts over their voltage or power rating, tubes over their limits, lines left unconnected ([Warnings](#warnings-and-what-the-numbers-mean)).

ASD is a design and building aid. It is not a tool for proving that a commercial amp is "right": stock designs are drawn from published schematics and real amps vary. Treat the numbers as a good approximation and check your build with a meter.

[↑ Contents](#contents)

## Getting started

The quickest way in is to open a stock design and change it.

1. Open the app in a current desktop browser (Firefox, Chrome, Edge or Safari).
2. Click **My designs**, then **Open** next to a stock design, for example the Marshall JCM800 2203. Opening a stock replaces the current design; **Undo** brings the old one back.
3. You are now on the **Signal chain** view: the canvas shows the amp's blocks and the lines between them, and the block windows below it hold the selected block's schematic and settings.
4. Click **Simulate frequency response**. The canvas stays, and the block windows make room for the response, the front panel and the other analysis windows (see [Frequency response and scoping mode](#frequency-response-and-scoping-mode)).
5. Turn a knob on the front panel and watch the curve move. Click any block on the canvas to go back to editing it.
6. When you have changed something worth keeping, give the design a name in the name box and click **Save**. A stock design is never overwritten; Save makes your own copy ([Saving and loading](#saving-and-loading)).

### The screen

- **File bar**: design name, saved state, New, Save, Save as new, My designs, Export, Import, Undo and Redo.
- **Top bar**: the four views. **Signal chain** (canvas and block windows), **Power supply** (the supply schematic and its node table), **Full schematic** (the whole amp on one drawing, with image and PDF export) and **Front panel**, a toggle that shows the knobs and switches as a panel under the block windows.
- **Header line**: **Simulate frequency response**, the total gain at the frequency you type (1 kHz by default), which stage clips first and at what input, and the amp's noise and hum below full power.
- **Canvas**: the amp as blocks on a grid. Click a block to open it; click a line to open its interstage.
- **Block windows**: the selected block's schematic, values and warnings. Windows can be moved and resized; **Reset panels** puts them back.

![The Signal chain view with the JCM800 2203: file bar, top bar, header line and canvas](img/01_canvas.png)

ASD keeps your current work in the browser between visits, but only **Save** (My designs) and **Export** (a file) are real copies. Export important designs to a file now and then.

[↑ Contents](#contents)

## The signal chain

An amp in ASD is a set of blocks joined by lines. You place the blocks on the canvas and draw the lines between their pins yourself, the way you would wire the real thing.

### Canvas and strip

The **Canvas** is the main view: every design shown there is hand-wired, with blocks free on a grid. The **Strip** shows the same design as a simple left-to-right chain; it is kept for convenience and will go away in a later version, so do your editing on the canvas.

Zoom with **Ctrl + mouse wheel** over the canvas. The canvas grows while you drag a block or draw a line, so there is always room below.

### Blocks

Add blocks from the row above the canvas:

| Button | What it adds |
| --- | --- |
| Gain stage ▾ | Triode, parallel triode, cathode follower (DC- or AC-coupled) |
| Tone stack | A passive tone stack (presets or your own network) |
| Effects loop ▾ | Tube, ValveWizard, LND150 and solid-state series loops, NoLoss loop |
| Phase inverter ▾ | Long-tailed pair or cathodyne (one per design) |
| Power stage ▾ | Push-pull (after a phase inverter) or single-ended; one per design |
| Negative feedback | The NFB line from a speaker tap back into the preamp (with a push-pull stage) |
| In / Out | The amp input (jacks, guitar and cable) and the output (speaker jacks, load) |
| Switch, Ground, Supply | Placed elements: a [switch](#switch-elements) with lettered terminals, a [ground](#grounds) point, a [supply node](#supply-on-the-canvas) for B+ wiring |

A new block lands at the bottom of the part of the canvas you are looking at. Blocks are numbered in the order you add them; give a stage its own name in its window and that name is used everywhere (canvas, drop-downs, schematics, Scope traces).

### Pins and lines

Every tube block follows the same rule: **input on the left, output on the right, plate on top, cathode at the bottom**, each with a visible pin. Blocks with a B+ have a supply pin at the top right (a push-pull stage also has a screen pin next to it).

To draw a line:

1. Click the pin where the line starts.
2. Click on the grid to add bends, if you want any.
3. Click the pin where it ends. **Esc** cancels.

Every line is an **interstage**. A line with no parts is a plain wire; once it holds parts it shows as a capsule with its number and a short summary. Click a line to open its schematic and edit its parts, presets and where it comes from and goes to ([Interstages](#interstages)).

An end that is not connected is drawn in **red**, and a line whose point disappears (for example after a switch loses a terminal) stays on the canvas, hanging free and flagged, until you reconnect it by dragging.

### Selecting, moving, copying

- Click a block to select and open it; drag it to move it (its lines follow).
- **Shift + click** adds or removes blocks from a selection, or drag a box on empty canvas. Dragging one selected block moves them all.
- **Ctrl + C** copies the selection, **Ctrl + V** pastes it: the copy follows the mouse until you click to place it. Copies keep their parts, switches and supply elements.
- **Delete** removes the selected block or blocks, with their lines. **Ctrl + Z** undoes, **Ctrl + Y** (or Ctrl + Shift + Z) redoes.

[↑ Contents](#contents)

## Editing parts

Every block and every interstage opens in its own window with a schematic and the values behind it. Change a value and everything (voltages, response, warnings) updates at once.

### Values

Type values the way they are printed on parts:

| You type | Means |
| --- | --- |
| 100k, 4k7, 1.5M | 100 kΩ, 4.7 kΩ, 1.5 MΩ |
| 22n, 470p, 4u7 (or 4µ7) | 22 nF, 470 pF, 4.7 µF |
| 10k + 470p | parts in series |
| 1M \|\| 470p | parts in parallel |
| (empty) | a short |

A comma works as a decimal point. Units (Ω, F, H) may be typed or left out.

You can also **double-click a part in a schematic** to edit its value in place, and click a switch contact in a schematic to step its group to the next position.

### Pots

A pot's value takes a taper letter at the end: **500kA** (audio), **500kB** (linear), **500kC** (reverse audio). Its setting (0 to 10) lives on the front panel and under the row that uses it. **All pots to 5** on the front panel sets every pot to mid travel, except the channel volumes and the master.

### Test parts

To try values without retyping, write **test1R**, **test1C** or **test1L** in any value box, alone or combined (for example **10k + test1R**). A test part steps through standard values over a range you set; turn it in the **Test parts** window and the response updates. **test2R** and so on make more; the same name in two places is the same part. Test parts also work in the supply fields.

### Stages

A stage's window holds its tube type (12AX7, EL34 …), its socket and triode section (V1A, V1B …), the plate load, cathode resistor and bypass cap, and an optional **output coupling cap**: the cap after the plate belongs to the stage, the grid leak to the interstage that follows. A new triode stage starts with 22 nF there.

On the stage's schematic you can add parts where you need them: **Add a part from here to ground**, **Add a part from here to another point…**, or **Add a part between two points**. Added parts can join two blocks (a cathode-to-grid feedback network, for example).

### Interstages

An interstage window shows the network between two blocks as a schematic you can edit row by row, with:

- **Presets** for common networks (voltage dividers, volume pots, bright caps, grid stoppers). Presets no longer include the coupling cap: that is the stage's output cap.
- A **palette** of parts you drag onto the schematic (resistor, cap, pot, switch contacts …).
- **Comes from / Goes to**, to rewire the interstage without redrawing it, and **Swap direction**.
- For a phase inverter feeding a push-pull stage, lines A and B share one interstage; tick the asymmetric box when the two sides differ.

![An interstage window: schematic with lettered points, parts palette, Comes from / Goes to, and the next stage's plate curves](img/02_interstage.png)

[↑ Contents](#contents)

## Switches and grounds

Switches sit on the canvas where they are in the real amp, and you draw lines to their terminals.

### Switch elements

Add one with **Switch** above the canvas. Its terminals are lettered: **C** (common), **1**, **2** … Double-click it (or open it) to set:

- **Kind**: On/off (C–1), Changeover (C, 1, 2), 3-way (C, 1–3) or 4-way (C, 1–4).
- **Poles**: 1 to 4 for on/off and changeover switches. Each pole has its own terminals.
- **Name and group**, which you can also set by clicking the switch's name on the canvas.

If you change the kind and a terminal disappears, the lines on it stay, hanging free and flagged red, so you can move them.

### Groups

Every switch contact belongs to a **group**: all contacts in a group move together, like the poles of one toggle, a relay or a footswitch. The **Switch groups** list under the signal chain shows each group, its positions and where its contacts are; click a contact there to jump to it. A group's number of poles follows the wiring (Auto) unless you set it by hand, and two switch elements of one group can be merged into one multi-pole switch.

To change a switch, click it on the front panel, step its group in Switch groups, or click its contact in any schematic.

A contact can also be a **vactrol** (VTL5C1): LED off it is open (50 MΩ), LED on it is a resistor that falls with the LED current. ASD warns in red when the cell sees more than 100 V.

### Grounds

**Ground** places a ground point on the canvas. A line drawn to it goes to ground; parts in that line go to ground with it. Switch terminals and added parts can go to ground the same way.

[↑ Contents](#contents)

## Power supply

The **Power supply** view sets where every stage's B+ comes from. You can keep it simple with an ideal supply or build the real dropping chain and see its voltages sag under load.

The view has tabs for the **HT line**, the **Bias** supply, the **AC heaters**, the **Power transformer** and the **Chokes**. **Idle** and **Full drive** switch every supply figure between the amp at rest and the amp at full output.

![The Power supply view: tabs, Ideal supply / Dropping chain, and the HT line input with a silicon bridge](img/03_supply.png)

### Ideal supply or dropping chain

- **Ideal supply**: you type the HT voltages (taps) directly; each stage takes the tap you pick. Good for trying a preamp idea quickly.
- **Dropping chain**: the real thing, from the transformer to the last filter node. Node voltages follow from the currents the stages draw, so changing a stage changes the supply.

### Input and rectifier

Start from **AC: transformer secondary** (secondary voltage, winding resistance, centre-tapped or bridge) or **DC: no-load voltage**. Choose a tube rectifier or silicon diodes (1N4007, 1N5408, UF4007, BYV26E …); the schematic draws the winding and the rectifier you chose.

ASD always assumes a **standby switch**: only the reservoir cap is rated for the no-load voltage at switch-on. Cap voltage ratings carry a 1.10 margin, and plate and screen filter nodes default to two caps in series.

### Nodes, branches and the tree

Each node is a filter stage: a dropping resistor or choke from the node it is fed from, and a cap to ground. The node table lists them with their voltage, current and ripple.

- **Fed from** picks the parent node. A node is fed only from a node above it, so the supply is a tree: the longest path is drawn as the main rail and branches hang below it, wired straight to their parent. Node names are shown in net boxes.
- Branches are named HT1, HT2 … You can rename any node.
- **Delete node** removes a node; its branches and stages move to its parent. The first node always stays.

Under the schematic is a **palette**. Drag an item onto the drawing; only valid targets light up:

| Item | Drop it on | Result |
| --- | --- | --- |
| Branch | A node | A new node (resistor + cap) fed from that node |
| Choke | A link or a node | The link becomes a choke, or a new choke-fed node |
| Bleeder | A node | A bleeder resistor across that node (several allowed) |
| Extra cap | A node | Another cap on that node (several allowed) |

Click a bleeder, extra cap or node name to select it, and press **Delete** to remove it. Values in the schematic are clickable: click one to jump to its field.

Zoom the supply drawing with the **mouse wheel** (around the pointer), pan with the **middle button**, and use the **Zoom** button to go back to 100 %.

### Ripple

**Simulate ripple**, in the Ripple column header of the node table, simulates the rectifier and filter in the time domain and fills in the ripple at every node, and its reduction against the node it is fed from.

### Rectifier ringing

With silicon diodes, the diodes' reverse recovery can make the transformer ring at a high frequency. **Ignore switching noise** is ticked by default; untick it to see the estimate. ASD then works out the peak and frequency of the ringing from the diode type, the winding's leakage inductance and its capacitance (typical values assumed unless you enter yours), and offers a snubber: an **RC across the winding** or **one cap per diode**. **Use suggested** fills in the values, and the snubber parts go into the drawing and the parts list. The estimate is a readout only: it does not change voltages, ripple, the response or the Scope.

### Supply on the canvas

On a hand-wired design, place a **Supply** element on the canvas: it is a net box with a node's name. A line from it to a block's B+ pin feeds that block from the node (the same as choosing the node in the block's window); a line to any other point connects that point to the node.

[↑ Contents](#contents)

## Frequency response and scoping mode

**Simulate frequency response** puts ASD in **scoping mode**: the canvas stays at the top, the block windows step aside, and the analysis windows open below. Click any block on the canvas to go back to editing it; simulate again when you return.

Scoping mode works on the Signal chain view. Its windows are:

- **Frequency response**: the whole amp's gain from input to output over frequency, with the knobs as set.
- **Front panel**: the amp's knobs and switches, laid out in columns by function in signal order (gain, treble, mid, bass, volume …), with Master, Presence and Depth always last and the switches after a divider. In scoping mode the front panel is always shown; in edit mode the **Front panel** button in the top bar shows or hides it.
- **Test parts**: the dials for your [test parts](#test-parts).
- **Clip-limited levels**: where each stage would start to clip, as a hint (the response itself is small-signal).

![Scoping mode: the whole-amp frequency response, with and without NFB, above the front panel](img/04_scoping.png)

All windows can be moved and resized; **Reset panels** restores the layout.

### Reading and comparing curves

- Set the frequency range above the plot, then **Simulate** (it reads **Simulate again** when the design has changed since).
- **Hold** keeps the current curve as a dotted line, so you can change something and compare. **Clear held** removes it. Each plot keeps its own held curve until you reload.
- **Sweep a pot or switch** draws one curve per setting of the chosen control.
- With a negative feedback loop, the NFB window also shows the gain with and without feedback.

### Speaker impulse responses

In the **Out** block you can load a speaker impulse response (a WAV file) on a speaker jack. The response then shows the amp through that cabinet, and **Hold** has a version that keeps the curve with the IR applied.

### Compact and extended

When the [Scope](#the-scope) is open, the button in the response header switches between **Compact** (response and Scope side by side, Scope flipping between **Settings** and **Display**) and **Extended** (both full width, one under the other).

[↑ Contents](#contents)

## The Scope

The Scope shows real waveforms: it simulates the whole circuit in the time domain at one frequency, with the knobs as set, so you see clipping, asymmetry and harmonics that the small-signal response cannot show. Open it with **Scope** in the frequency response header.

### Scope settings

- **Frequency**: the test tone.
- **Input**: the peak level at the source. The default is 150 mV, a common reference for a guitar.
- **Cycles**: how many cycles of the steady-state waveform to show.
- **Trace 1** and **Trace 2**: tick a trace and pick the point it shows. The list offers the signal path, every lettered point of every block and interstage (grouped by block), and the supply nodes. Untick Trace 1 to show Trace 2 alone; with neither ticked the display says so.
- **Hold 1** / **Hold 2** keep a trace's current waveform as a reference, as long as that trace is ticked.
- Options: **DC coupled**, **Show the input**, the **time steps**, **Rectifier with ripple** (simulate the real rectifier instead of a steady supply) and **Settle until** (how settled the circuit must be before the waveform is shown).

### Running the Scope

The circuit first has to settle: coupling caps charge and the supply finds its level. ASD runs until every stage and supply node has stopped drifting, then shows the waveform. The line under the waveform says when it settled and which point was slowest.

- **Scope again** runs a fresh simulation.
- **Quick look** is faster: steady supply and an extrapolated settling check. Good for a first look; use Scope again for the final word.
- **Stop and show** ends a long run early and shows the waveform as it is (an amber note says it had not fully settled). **Continue** picks up where it stopped.

These buttons switch the window to the waveform display. Under the waveform you get the fundamental, the total harmonic distortion, the DC level, the peak-to-peak swing and the spread caused by supply ripple, then a **harmonics** chart.

![The Scope: settings, the waveform at the speaker tap with the input for comparison, readouts and harmonics](img/05_scope.png)

[↑ Contents](#contents)

## Full schematic, export and parts list

**Full schematic** draws the whole amp on one sheet: every block and interstage in its own frame, laid out like the canvas, with the power supply drawn on its own. Click any frame to open that block.

### Export an image or PDF

On the Full schematic, click **Export image / PDF…** and choose:

| Setting | Options |
| --- | --- |
| Format | PNG image, JPG image, PDF (A4 landscape) |
| Resolution (dpi) | 300 by default |
| PDF size | Fit to a number of pages, or Natural size (100 %) |
| Number of A4 pages | The most pages the PDF may use |
| Colours | Print (light, white paper) or As on screen |

The preview shows the dashed page outlines and their numbers. PDF pages are always landscape and break only in the empty space between schematics, so no block, interstage or supply drawing is cut in half:

- **Fit to a number of pages** uses the largest scale at which everything fits whole on that many pages or fewer.
- **Natural size** prints at 100 %. A schematic wider than a page is then cut through, and the note under the preview names it.
- The power supply starts on its own page, unless the whole amp fits on one page.
- A wire cut at a page edge is marked on both pages: "→ p. 3" where it leaves, "from p. 2 →" where it arrives.
- Content sits at the top left of each page, at the same scale on every page.

![Export to a 4-page PDF: the dashed outlines show where each page breaks, always between schematics](img/06_export.png)

### Parts list

Each block has its own component list, and the **Full component list** covers every block, the supply and the transformers, with each part's value, where it sits and the rating it needs (voltage for caps, power for resistors, PIV for diodes). Show it **Per stage** or as a **Shopping list** (identical parts grouped), and export it as CSV, per supplier or as the **Full list CSV**. The **Component preferences** tab in Settings sets the value series and ratings ASD picks from.

[↑ Contents](#contents)

## Saving and loading

Designs live in your browser until you export them. Clearing the browser's site data deletes them, so export anything you care about.

| Button | What it does |
| --- | --- |
| New | Starts a blank design (an empty canvas; add In and Out when you need them) |
| Save | Saves the current design under its name in My designs |
| Save as new | Saves a copy with a new entry |
| My designs | Your saved designs and the stock designs; open, rename or delete them |
| Export | Saves the current design as an .asdd file |
| Export all designs | Saves all of My designs in one library file |
| Import | Opens an .asdd file: a design opens directly, a library adds its designs to My designs |

Each file carries the version that saved it. During the beta, files from an older version may not open correctly; ASD tells you which version made the file. A converter is planned for later.

The stock designs show their sources and the values that had to be assumed under **Values and assumptions** in My designs.

[↑ Contents](#contents)

## Warnings and what the numbers mean

A coloured dot on a block or line on the canvas means its window has warnings: **red** for something that is wrong or over a rating, **amber** for something to check. Open the block to read them; most name the part and the number.

Typical warnings:

- **Tube limits**: plate or screen dissipation above the rating, at idle or estimated at full drive.
- **Part ratings**: a cap's working voltage too close to what it sees (ASD keeps a 1.10 margin), a resistor dissipating more than its power rating, diodes without enough PIV.
- **Wiring**: line ends not connected (drawn in red on the canvas), points that connect to one part only (ASD adds a large leak to ground so the maths still works and tells you), a speaker cabinet with no path through its speakers or a speaker wired out of phase.
- **Feedback**: an oscillation warning on the NFB loop (see [Known limits](#known-limits-of-v04)).
- **Vactrols**: more than 100 V or 175 mW across the cell.

### How ASD gets its numbers

- **DC** comes from the tube models (fitted to data-sheet curves) and the supply, solved together, so a stage that draws more current pulls its supply node down.
- **Frequency response** is small-signal: it is exact for small levels and says nothing about clipping. The **Clip-limited levels** window and the [Scope](#the-scope) fill that gap.
- **The Scope** solves the full circuit in the time domain, including tube non-linearity, the coupling caps' charge and (optionally) the real rectifier.
- Push-pull bias **Centre on** aims at 65 % of the tubes' plate dissipation.
- Where a stock design's schematic does not give a value, the value is an assumption, marked ≈ in the design's notes.

[↑ Contents](#contents)

## Known limits of v0.4

v0.4 is a beta. These are known and on the list:

- **No audio processing yet**: you cannot run a DI recording through the amp. A time-domain engine for that (with the power stage and a linear output transformer) is planned.
- **Output transformer**: modelled as linear; no core saturation.
- **NFB stability**: the oscillation warning can appear on amps that are stable in real life (presence and compensation caps, output transformer model). Treat it as a prompt to check, not a verdict.
- **Heaters** are AC only; DC heaters and a separate DC supply box are planned.
- **Relays** behave as ideal switches; relay coils, their supply and footswitch wiring are not modelled yet.
- **Solid-state parts**: no op-amp blocks yet (the solid-state effects loop is the only one).
- **The strip view** is kept for convenience and will be removed; edit on the canvas.
- **Files**: designs saved with an older beta may not open correctly.
- **Rectifier ringing** uses typical leakage inductance and winding capacitance unless you enter measured values.

### Feedback

Please report what you find in the forum thread where you got ASD: what you did, what you expected and what happened. A screenshot and the design file (Export) help a lot. Ideas for features are welcome too.

[↑ Contents](#contents)

## Mouse and keyboard

| Where | Action | How |
| --- | --- | --- |
| Anywhere | Undo / redo | Ctrl + Z / Ctrl + Y (or Ctrl + Shift + Z) |
| Value boxes | Next / previous field | Tab / Shift + Tab |
| Canvas | Open a block or interstage | Click it |
| Canvas | Move a block | Drag it |
| Canvas | Select several | Shift + click, or drag a box on empty canvas |
| Canvas | Draw a line | Click a pin, click for bends, click the end pin |
| Canvas | Cancel a line or a paste | Esc |
| Canvas | Copy / paste blocks | Ctrl + C / Ctrl + V, then click to place |
| Canvas | Delete the selection | Delete |
| Canvas | Zoom | Ctrl + mouse wheel |
| Schematics | Edit a part's value | Double-click the part |
| Schematics | Step a switch | Click its contact |
| Supply schematic | Zoom / pan | Mouse wheel / middle button |
| Supply schematic | Remove a bleeder or extra cap | Click it, then Delete |
| Supply schematic | Add branch, choke, bleeder, cap | Drag from the palette |

On a Mac, use Cmd where this table says Ctrl.

[↑ Contents](#contents)
