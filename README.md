# xLights — heffneil `dev` build

This branch is the build behind **xLights Dev**, my daily-driver copy of xLights.
It is the official **2026.22** release with my open pull requests applied on top,
so I can use them before they're merged upstream.

- **Base:** release tag [`2026.22`](https://github.com/xLightsSequencer/xLights/releases/tag/2026.22) (Dec 8 2026), rebased from 2026.21 on Dec 9 2026
- **Added:** 9 open PRs, 2 features not yet submitted as PRs, and 1 upstream fix merged after 2026.22, listed below — none of them are in 2026.22
- Upstream code, docs and build instructions are unchanged: see `README.txt` and `README.osx` / `README.linux` / `README.windows`
- This branch is force-pushed whenever it's rebuilt on a new release. Don't base work on it — use `master` (kept in sync with upstream)

## What's in this build that isn't in 2026.22

| PR | Change |
|---|---|
| [#7287](https://github.com/xLightsSequencer/xLights/pull/7287) | **Settings:** changes aren't lost or missed when several copies of xLights are open |
| [#7107](https://github.com/xLightsSequencer/xLights/pull/7107) | **Preferences:** a *Default Max Brightness* setting applied to newly added controllers |
| [#6763](https://github.com/xLightsSequencer/xLights/pull/6763) | **Layout:** Wiring View and Node Layout open as modeless windows, so xLights stays usable behind them |
| [#7104](https://github.com/xLightsSequencer/xLights/pull/7104) | **Controller Visualiser:** opens in its own window; Escape closes it |
| [#7337](https://github.com/xLightsSequencer/xLights/pull/7337) | **Controller Visualiser:** Undo, Cancel and Save; Save writes the layout and the button turns red while there are unsaved changes |
| [#7311](https://github.com/xLightsSequencer/xLights/pull/7311) | **FPP Connect:** *Only My Controllers* option skips network-wide discovery and lists only the controllers in your setup |
| [#7317](https://github.com/xLightsSequencer/xLights/pull/7317) | **Replace Model:** option to keep the target model's # strings and start nodes |
| [#7463](https://github.com/xLightsSequencer/xLights/pull/7463) | **Test dialog:** the right pane shows the selected model, with checked nodes, submodels and states lit |
| [#7464](https://github.com/xLightsSequencer/xLights/pull/7464) | **Test dialog:** node numbers drawn on the model previews, with a *Node numbers* checkbox (off by default for models over 1,000 nodes) |

### Upstream fix merged after 2026.22

| PR | Change |
|---|---|
| [#7502](https://github.com/xLightsSequencer/xLights/pull/7502) (Daryl Erwin) | **States:** state names are lowercased on load and on save from the iPad editor, so mixed-case names from `.xmodel`/GDTF imports render in the State effect. Replaces my closed #7364 |

### Features not yet submitted upstream

| Feature | Change |
|---|---|
| Multi-file model import | **Layout:** the model-file picker accepts several `.xmodel` files at once; they're placed side by side, and any that fail to load are listed |
| Matrix builder | **Layout:** drawing a new matrix asks for Width, Height, Direction and # Strings; plain matrices are edited the same way, with per-string Start Nodes for uneven splits |

## Screenshots

### Multi-file model import

Select several `.xmodel` files in the model-file picker:

<img src="docs/dev-screenshots/multi-import-picker.png" alt="Choose model file(s) picker with three xmodel files selected" width="760">

They're all added at once, placed side by side:

<img src="docs/dev-screenshots/multi-import-result.png" alt="Three imported Coroworks models placed side by side on the Layout" width="900">

### Matrix builder

Drawing a new matrix on the Layout asks for its size:

<img src="docs/dev-screenshots/new-matrix.png" alt="New Matrix dialog: Pixels wide, Pixels tall, Direction, # Strings" width="540">

Plain matrices are then edited by Width, Height and # Strings instead of Nodes/String and Strands/String:

<img src="docs/dev-screenshots/matrix-props.png" alt="Model Properties for a matrix: Direction, Width, Height, # Strings" width="600">

### Test dialog — model preview with node numbers ([#7463](https://github.com/xLightsSequencer/xLights/pull/7463), [#7464](https://github.com/xLightsSequencer/xLights/pull/7464))

<img src="docs/dev-screenshots/test-dialog-node-numbers.png" alt="Test Lights dialog showing a model preview with every node numbered" width="900">

On the Models tab, the selected model is shown whole in the right pane:

<img src="docs/dev-screenshots/test-dialog-models-tab.png" alt="Test Lights Models tab with the selected model fitted in the right pane, node numbers on" width="900">

## Notes

### Merge notes for 2026.22

Two commits needed hand-merging against changes in 2026.22:

- **#7107** — 2026.22 added *API Edit Approval* and *API Access From* to the Output preferences page, in the rows Default Max Brightness used. Both kept; Default Max Brightness and its Apply button moved below them (code and `.wxs`).
- **Multi-file model import** — 2026.22 unpacks the media files bundled in an `.xmodel` on import. The same unpack step was added to the additional-files loop.

## Already merged upstream (no longer carried here)

Merged PRs drop off this branch at the next rebuild. Since 2026.20 that includes
[#7394](https://github.com/xLightsSequencer/xLights/pull/7394) (FPP upload progress), which shipped in 2026.21.
[#7364](https://github.com/xLightsSequencer/xLights/pull/7364) (State effect exact-case matching) was closed instead, replaced by #7502 above.
