Keep this list up to date for future development.

This guide should be consulted whenever one adds a major change to VS Code or the Standalone Tool.

This can either be a Sprotty update or a major functionality upgrade.

For checking UI elements you should always use a Chrome or Chromium browser.

## Check before building a product/merging:

### General

- [ ] Does the LS start in socket mode? (stdin/out not possible to check efficiently)
- [ ] Do all supported languages have syntax highlighting?
- [ ] Do language features such as content assist work for the supported languages? (Check at least one from pragmatic and semantic and two from the same language hierarchy)

#### Views

- [ ] Does the compiler/simulation/diagram/diagram-option/.. view open
- [ ] Are keybindings assigned to open/close each view?
- [ ] Check what happens if all views are initially closed before reload?

#### Compiler View
- [ ] Try to compile a model
- [ ] Click on a snapshot and look whether it is displayed in the diagram view
- [ ] Is the progress bar visible during compilation, is there something weird displayed in the progress bar.

#### Simulation View

- [ ] Simulate a model. Can you step, show input/output, play, pause, stop, ...?
- [ ] Are current states correctly highlighted in the model?
- [ ] Are current states correctly highlighted if a snapshot model is simulated? To check this you have to simulate a model that introduces different states in their snapshot model.
- [ ] Can a simulation be started by clicking the play icon in the "Compile with Netlist-based Simulation (C)" compile chain?

#### Diagram View 

- [ ] Source code highlighting
- [ ] Highlighting of elements
- [ ] Does diagram interaction still work
- [ ] Check collapse/expand
- [ ] Check whether clicking on the label "+" expands it nevertheless
- [ ] Check modifiable styles (test with on-edge labels with direction in SCCharts)
- [ ] Check whether pictures are correctly shown in diagrams
- [ ] ...

#### Diagram Option View

- [ ] Are all options listed
- [ ] Do all listed diagram options work?

#### Diagram Interaction

- [ ] Check all directions
- [ ] Check hierarchical graphs
- [ ] Check whether ctrl+z works
- [ ] Check adding layer only constraint
- [ ] Check position only constraint
- [ ] Check deleting constraint
- [ ] Check different shift mode

#### OS/Browser compatibility

- [ ] Does it run on Linux/Windows/maybe Mac?
- [ ] Does in run in Chrome/Chromium/Chromium in Electron/Firefox/...?