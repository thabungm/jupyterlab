# Add Run, Stop and kernel name to the text editor toolbar

## Plan Summary

- **What / why:** jupyterlab/jupyterlab#12172 ("Run scripts from file editor") asks for a Run button, a Stop button and a kernel chooser in the text editor toolbar, so a script can run without first opening a console by hand. This plan adds those three items to the `Editor` toolbar. They appear only for files whose language has an installed kernel (Python, R, Julia, and so on).
- **Key decision:** the file runs in the console that "Create Console for Editor" already uses. That console is linked to the file by path and opens below the editor. This is the second option the issue names. Output does not appear inside the editor (Elyra's design), and the editor does not own a separate kernel. Both are left for a follow-up.
- **Key decision:** the items are per-editor toolbar widgets (`toolbarRegistry.addFactory`) that hide themselves with `setHidden()`. Plain text and Markdown toolbars stay collapsed. No new commands are added, so the commands-list documentation snapshot does not change.
- **Main files:** new `packages/fileeditor-extension/src/toolbar.ts`, plus `packages/fileeditor-extension/src/index.ts`, `packages/fileeditor-extension/src/commands.ts`, `packages/fileeditor-extension/schema/plugin.json`, `galata/test/jupyterlab/file-edit.test.ts` and `docs/source/user/documents_kernels.md`.
- **Priority / complexity:** an accepted enhancement (`help wanted`, `pkg:fileeditor`). Medium complexity: about 250 lines of TypeScript plus 10 Galata tests. It touches how the editor shares a console session with the debugger, the tooltip and the completer, but none of those change.

## Problem Statement

The file editor already knows which languages have kernels. It offers "New Python/R/Julia File" (`packages/docregistry/src/kernelfilestypes.ts:13-66`), and it can send code to a console that is linked to the file by path (`fileeditor:run-code`, `fileeditor:run-all`, `packages/fileeditor-extension/src/commands.ts:863-981`). To run a script today, a user must:

1. right-click and choose "Create Console for Editor";
2. pick a kernel;
3. use **Run > Run All Code** or `Shift Enter`.

The editor toolbar is empty (`packages/fileeditor-extension/schema/plugin.json:187-189`). The run commands have no icon and are disabled until a console with a kernel exists. The issue asks for Run and Stop buttons and a kernel chooser in that toolbar.

#### Planning Context

**Key requirements**

- Show Run, Stop and the kernel name in the toolbar of editors whose language matches an installed kernelspec's `language`, ignoring case. Show nothing new on other files.
- Run runs the whole editor text in the linked console. If there is no linked console, Run opens one below the editor. It starts the only matching kernel without asking, or asks which kernel to use when there are several.
- Stop interrupts the linked console's kernel. The kernel name shows the linked console's kernel and opens its kernel chooser.
- The existing features that use the same console link must keep working: "Create Console for Editor", `Shift Enter`, the Run menu, the debugger, the tooltip and the completer.

**Decisions made (with rationale)**

- **Console, not an editor-owned kernel or in-editor output.** It reuses the existing editor ↔ console link that the debugger (`packages/debugger-extension/src/index.ts:252`), the tooltip (`packages/tooltip-extension/src/index.ts:224`) and the completer (`packages/fileeditor-extension/src/index.ts:632`) already follow by path. The person directing this work chose to go ahead with this smaller first step, knowing that maintainers once leaned towards Elyra's in-editor output.
- **Rejected: using the document context's own `SessionContext`** (`packages/docregistry/src/context.ts:82-92`). It would put two `SessionContext`s with different `type`s on one server session, and it is unclear how shutdown and kernel changes would propagate between them.
- **Toolbar widgets instead of command buttons.** `CommandToolbarButton` hides itself only through a CSS class (`packages/ui-components/src/components/toolbar.tsx:1196-1200`), while `ToolbarLayout` collapses only when every child `isHidden` (`toolbar.tsx:78`). The items must call `setHidden()` so text files keep their 8 px collapsed toolbar.
- **The items act on the editor that owns the toolbar, not on "the current editor".** Document toolbars do not take focus on click (`new ReactiveToolbar({ noFocusOnClick: true })`, `packages/apputils/src/mainareawidget.ts:51`). The existing commands act on `tracker.currentWidget`, which may be another editor in a split layout.
- **The console is created with `kernelPreference: { language, shouldStart: false }`, and Run chooses the kernel itself.** The console's own kernel dialog runs inside the `ConsolePanel` constructor (`packages/console/src/panel.ts:95-103`) and cannot be awaited. Run must await the choice, so that a chosen kernel runs the file and a cancelled dialog runs nothing. Opening a session context with `shouldStart: false` and choosing a kernel later is an existing path: see "Notebook (no kernel)" at `packages/notebook-extension/src/index.ts:1561-1564`.

**Out of scope**

- Output inside the editor, an editor-owned kernel, and a Restart button. Restart stays in the Run menu (`fileeditor:restart-console`).
- Wiring the Kernel menu (interrupt, change kernel) to editors.
- Changing "Create Console for Editor": its ignored `preferredLanguage` (`commands.ts:156-158`) and its rename handler at `commands.ts:164-167`, which calls `console.session` even though `ConsolePanel` has no such member. This change neither copies nor fixes that handler.
- Posting anything on jupyterlab/jupyterlab: no comment, label, issue or pull request there. A person does that later.

### Assumptions

These points were decided without asking, following what the codebase already does:

1. **Repo state.** The context snapshot is `88e8203f85997960fa3f6f0a20b7eb7e6921bf49`. The current checkout is branch `run-editor-scripts` at `e35f5f7afe`, whose only change on top of the snapshot is an earlier plan file, `.hublaunch/plans/2026-12-25-10-50-editor-toolbar-run-stop-kernel.md`. There is no source drift. This plan supersedes that file: its approach was kept, and its end-to-end cases were rebuilt so each case runs on its own, also alongside the others. The line references below were re-checked at this commit.
2. **Which files get the items.** An editor gets them when `IEditorLanguageRegistry.findByMIME(model.mimeType)?.name` equals, ignoring case, the `language` of at least one kernelspec. Editor names are `Python`, `R` and `Julia` (`packages/codemirror/src/language.ts:495,1058,1335`), while kernelspec languages are `python`, `R` and `julia`. The items update on `model.mimeTypeChanged` (rename, "change language") and on `kernelspecs.specsChanged`.
3. **Toolbar entries.** `{ "name": "run", "rank": 10 }`, `{ "name": "interrupt", "rank": 20 }` and `{ "name": "kernelName", "rank": 1000 }` in `jupyter.lab.toolbars.Editor`. These are the notebook's names (`packages/notebook-extension/schema/panel.json:17-34`). The name `kernelName` makes the debugger insert its button just before the kernel item (`packages/debugger/src/handler.ts:59`), and the read-only indicator goes there too (`packages/docregistry/src/default.ts:655-661`). There is no `spacer`, because a spacer is never hidden and would expand every text-file toolbar. Users can turn each item off with `disabled: true`.
4. **Factories are always registered when `IToolbarWidgetRegistry` exists.** Without them, the schema items would fall back to empty `CommandToolbarButton`s (`packages/apputils/src/toolbar/registry.ts:144-171`) on every text file. When `IConsoleTracker` is missing, the items stay hidden.
5. **Run sends the whole in-memory text,** including unsaved edits. It ignores any selection and does not save first. This is what `fileeditor:run-all` does (`commands.ts:940-981`). It uses `console:inject` with `activate: false`. An empty file opens the console and kernel but sends nothing.
6. **Run with no linked console** opens one with `console:create`. It uses the same `name`/`path`/`ref`/`insertMode: 'split-bottom'` as "Create Console for Editor" (`commands.ts:150-161`), plus `activate: true` and `kernelPreference: { language: <kernelspec language>, shouldStart: false }`. Then Run calls `sessionContext.initialize()`, which reuses a running session for the same path if there is one, and does one of three things:
   - if the console already has a kernel, it runs the file;
   - if exactly one kernelspec matches, it calls `changeKernel({ name })` without asking;
   - otherwise it awaits `sessionDialogs.selectKernel()`.

   The dialog lists that language's kernels first because `kernelPreference.language` is set (`packages/apputils/src/sessioncontext.tsx:1797-1806,1854-1873`). The group label shows the kernelspec language as stored ("Start python Kernel"), as it does for notebooks. If the dialog is cancelled, nothing runs, even after a kernel is picked later. That matches `galata/test/jupyterlab/file-edit.test.ts:109-153`.
7. **Run with a linked console but no kernel** awaits that console's kernel dialog and runs only if a kernel was chosen.
8. **Stop** calls `interrupt()` on the linked console's kernel. It is enabled when `sessionContext.hasNoKernel === false`, the same test that `fileeditor:run-all` uses (`commands.ts:971-973`).
9. **The kernel item** shows `Toolbar.createKernelNameItem(console.sessionContext, sessionDialogs, translator)` (`packages/apputils/src/toolbar/widget.tsx:89-102`) for the linked console, so it looks and behaves like the console's own item.
   - Without a linked console, it shows a "No Kernel" `ToolbarButton` with the same classes (`jp-KernelName`, `jp-Toolbar-kernelName`).
   - Clicking that button opens a console the same way Run does, then always shows the kernel dialog, as "Create Console for Editor" does.
   - It does not execute `fileeditor:create-console`, because that command acts on the current editor (see the decision above).
10. **"Find the console for this editor"** is extracted into one module-level helper in `commands.ts`, used by the existing `getConsoleForEditor` and by the new items. It is not exported from the package entry point, so there is no new public API. The similar lookups in `restartConsole` and `addCodeRunnersToRunMenu` are left as they are (scope lock).
11. **Rename.** The new console code keeps the console's session path and name in sync when the file is renamed, with `panel.sessionContext.session?.setPath()` and `setName()`, so the link survives a rename.
12. **Restored consoles.** The restorer saves `kernelPreference` when the console is added (`packages/console-extension/src/index.ts:376-388`), so a console opened by Run is restored with `shouldStart: false`.
    - After a page reload, it reconnects to the file's running kernel if there is one.
    - Otherwise it shows "No Kernel" without a dialog, and the next Run asks for a kernel.

    This is acceptable and is noted in the pull request.
13. **Tests are Galata tests** in a new `test.describe('Run From Toolbar')` group in `galata/test/jupyterlab/file-edit.test.ts`.
    - `@jupyterlab/fileeditor-extension` has no Jest setup, and the sandbox e2e command runs this file.
    - Test names carry `(run-editor-scripts ACn)` labels.
    - The multi-kernel and R cases mock `/api/kernelspecs` with `page.route`, as `galata/test/jupyterlab/debugger.test.ts:57-79` does, then call `kernelspecs.refreshSpecs()`. Real R and Julia kernels are not used.
14. **Each end-to-end case script owns everything it uses.** The scripts can run alone or alongside each other and alongside the sandbox e2e command, so no script uses or stops the shared server on port 8888. Instead, each script:
    - starts its own JupyterLab server on a free port, with its own root folder;
    - writes Playwright output to its own folder;
    - keeps all of these under a temporary folder named with `$HULA_E2E_CASE_TOKEN` (falling back to `$HULA_E2E_RUN_ID-<ACn>`, then `local-<ACn>`);
    - removes them in a `trap … EXIT`.

    Galata reads the server URL from `TARGET_URL` (`galata/src/fixtures.ts:202-205`), and the test server config takes its root folder from `JUPYTERLAB_GALATA_ROOT_DIR` (`jupyterlab/galata/__init__.py:43-45`). A private `--output` folder is needed because Playwright empties its output folder at the start of every run.
15. **Screenshots that change** because Python editors now have a toolbar are regenerated on Linux. One example is the documentation overview, which opens `lorenz.py` (`galata/test/documentation/general.test.ts:66`). If CI produces different images, the CI versions are used, following "Visual Regression and UI Tests" in `docs/source/developer/contributing.md`.
16. **Docs:** one short paragraph in `docs/source/user/documents_kernels.md`, with no new screencast.
17. **Pull request.** If one is opened, it is on the fork `thabungm/jupyterlab` only, and its description follows `.github/pull_request_template.md` so a person can submit it upstream later. It stays a draft and answers "NO" to human review unless a person reviews it. Its screenshots and recordings are given to the person instead of being committed.

## Detailed Requirements

### Functional

1. For an editor whose language matches an installed kernelspec, the toolbar shows, in this order: Run (`runIcon`), Stop (`stopIcon`) and the kernel name. The debugger button and the read-only indicator, when present, go before the kernel name.
2. Other editors (plain text, Markdown, JSON, …) get no visible new items, and their toolbar keeps the `jp-Toolbar-micro` class.
3. Visibility follows the file's language and the installed kernelspecs without reopening the file.
4. **Run:**
   - With no linked console, it opens one below the editor and focuses it. It starts the only matching kernel or asks which to use, then runs the whole file.
   - With a linked console that has a kernel (or is starting one), it runs the current text there and keeps focus in the editor.
   - With a linked console and no kernel, it asks for a kernel and runs only if one is chosen.
   - A cancelled dialog never runs later.
   - A second click on Run does nothing while the first click is still opening the console or waiting for the kernel choice.
5. **Stop** is disabled without a linked console that has a kernel, and otherwise interrupts that kernel.
6. **Kernel name:**
   - It shows the linked console's kernel display name, or "No Kernel".
   - It follows consoles being opened or closed and kernel changes.
   - Clicking it with a linked console opens that console's kernel dialog. Without one, it opens a console for the file and shows the kernel dialog.
7. "Create Console for Editor", Run Selected/Run All/Restart in the Run menu, `Shift Enter`, the debugger, the tooltip and the completer behave as before. The console that Run opens is the same kind of linked console, so all of them work with it.

### Technical

- No new commands and no new package dependencies. Everything used is already in `packages/fileeditor-extension/package.json`: `@jupyterlab/apputils`, `@jupyterlab/console`, `@jupyterlab/codemirror`, `@jupyterlab/services`, `@jupyterlab/ui-components`, `@lumino/commands` and `@lumino/widgets`.
- No new public API. The new module is not re-exported from `packages/fileeditor-extension/src/index.ts`. The extracted lookup is a module-level export of `commands.ts`, and `index.ts` re-exports only `Commands` (line 79).
- Follow the AGENTS.md type rules:
  - no `any`;
  - no non-null `!`;
  - check the result of `console:create` with `instanceof ConsolePanel` instead of a cast;
  - use `import type` for type-only imports, as `index.ts` does.
- Signal connections must not leak. Connect every slot with the toolbar item as `thisArg`: `Widget.dispose()` calls `Signal.clearData(this)`, which also removes connections where the widget is the receiver. Confirm this in `node_modules/@lumino/widgets/src/widget.ts` after `jlpm install`. If it does not hold, disconnect explicitly in `item.disposed`.
- Low-level failures go to `console.error`. There are no `console.log` calls.

### Non-Functional

- All user-visible strings go through `trans.__`. Reuse the existing strings "Interrupt the kernel", "Switch kernel" and "No Kernel". The only new string is the Run tooltip, "Run the file in a console".
- Text files pay no measurable cost: each item connects a handful of signals, and the toolbar stays collapsed.
- Accessibility comes from `ToolbarButton`, whose tooltip becomes the button's accessible name.

## Proposed Solution

```
 Editor toolbar (per FileEditor DocumentWidget)          Console (linked by path)
 ┌───────────────────────────────────────────┐           ┌──────────────────────────┐
 │ [▶ Run] [■ Stop] [debugger?] [Kernel name]│──inject──▶│ ConsolePanel             │
 └───────────────────────────────────────────┘           │  sessionContext.path ==  │
   │ watch: mimeType, specsChanged,                      │  editor path             │
   │        consoleTracker.widgetAdded,                  └──────────────────────────┘
   │        linked console kernelChanged/disposed                   ▲
   └── findConsoleForEditor(consoleTracker, widget) ────────────────┘
        (shared with fileeditor:run-code / run-all)
 Debugger, tooltip and completer keep finding the same session by path.
```

1. **Shared lookup.** Move the body of `getConsoleForEditor` (`commands.ts:813-822`) into `export function findConsoleForEditor(consoleTracker, widget)`. The existing arrow function becomes a one-line call to it.
2. **New `toolbar.ts`** with a `ToolbarItems` namespace (`createRunButton`, `createInterruptButton`, `createKernelNameItem`), following `packages/htmlviewer/src/widget.tsx:310-334` and `packages/notebook/src/default-toolbar.tsx:214-232`. A `Private` namespace holds:
   - `watch()`, which recomputes the state when any of the signals above fires;
   - `matchingSpecs()`, the kernelspecs whose language matches the editor;
   - `openConsole()` and `prepareConsole()`, the Run and kernel-choice flow.
3. **Wiring.** The main `plugin` in `index.ts` gets `IToolbarWidgetRegistry` as a new optional dependency. It registers the three factories for `FACTORY` (`'Editor'`) before restoring editors, following `packages/htmlviewer-extension/src/index.tsx:81-87` and `packages/console-extension/src/index.ts:329-336`. A factory added after a toolbar exists replaces that toolbar's placeholder item (`packages/apputils/src/toolbar/factory.ts:337-367`).
4. **Schema.** Add the three entries to `"jupyter.lab.toolbars": { "Editor": [...] }`.
5. **Tests and docs**, as described below.

This change runs the file in a console that opens below the editor, the second option the issue names, rather than showing output inside the editor as Elyra does. In-editor output can follow as a separate change. Repeat this sentence in the pull request.

<details><summary><b>Implementation Detail</b></summary>

## Implementation Steps

Commit order follows AGENTS.md "Commit the test before the fix":

- commit 1: the tests and the case scripts;
- commit 2: the fix, the schema and the docs;
- commit 3, only if needed: regenerated screenshots.

### Phase 0: Set up

1. Install the hooks with `pre-commit install --hook-type pre-commit --hook-type pre-push`. Never use `--no-verify`.
2. Make sure the Python venv (`venv/bin`) has the dev install of JupyterLab (`pip install -e ".[dev,test]"`) and that `jlpm install` has been run. Build with `jlpm build` at the repository root, because Galata runs against the dev-mode build.

### Phase 1: Tests first (commit 1)

3. In `galata/test/jupyterlab/file-edit.test.ts`, add a `test.describe('Run From Toolbar', () => { … })` group after `'Console Interactions'` (which starts at line 66). The file's `beforeEach` (lines 15-19) already creates `untitled.py` in the test's own `tmpPath`. Galata shuts down the sessions a test created when the test ends.

   Add these helpers at the bottom of the file, next to `getEditorState`:

   ```ts
   // The editor's own toolbar; consoles never contain a `.jp-FileEditor`.
   function editorToolbar(page: Page) {
     return page.locator('.jp-MainAreaWidget:has(.jp-FileEditor) > .jp-Toolbar');
   }
   function editorItem(page: Page, name: 'run' | 'interrupt' | 'kernelName') {
     return editorToolbar(page).locator(`[data-jp-item-name="${name}"]`);
   }
   async function addKernelSpec(page: Page, name: string, language: string, displayName: string) {
     await page.route(/\/api\/kernelspecs(\?.*)?$/, async route => {
       const response = await route.fetch();
       const json = await response.json();
       const base = json.kernelspecs['python3'];
       json.kernelspecs[name] = { ...base, name, spec: { ...base.spec, language, display_name: displayName } };
       await route.fulfill({ response, json });
     });
     await page.evaluate(() => window.jupyterapp.serviceManager.kernelspecs.refreshSpecs());
   }
   ```

   - `data-jp-item-name` is set by `Toolbar.insertItem` (`widget.node.dataset['jpItemName'] = name`, `packages/ui-components/src/components/toolbar.tsx:252`).
   - The console tab carries the file name as its label (`packages/console/src/panel.ts:367`), so do not locate the editor by tab name once a console exists.
   - When several editors are open (AC6, AC7), use `page.activity.getPanelLocator(<file name>)` and its first `.jp-Toolbar`.
   - The Run button is `editorItem(page, 'run').locator('jp-button')`.
   - Stop's enabled state is the `aria-disabled` attribute on its `jp-button` (`toolbar.tsx:941-948`), as `galata/src/helpers/debuggerpanel.ts:51-52` checks it.
   - The kernel label is `editorItem(page, 'kernelName').locator('.jp-ToolbarButtonComponent-label')` (`toolbar.tsx:972`).
   - Use only web-first assertions (`toBeVisible`, `toBeHidden`, `toHaveText`, `toHaveCount`, `toHaveAttribute`, `toHaveClass`). Use no fixed waits.
   - Every test first asserts `await expect(editorItem(page, 'run')).toBeVisible()` (AC6 and AC7 assert their own items instead). On `main`, the test then fails on an assertion rather than on a click timeout.

   The tests, with names and labels exactly as below:

   - **`Should show Run, Stop and the kernel name on a Python file (run-editor-scripts AC1)`**
     - `run`, `interrupt` and `kernelName` each `toHaveCount(1)` and `toBeVisible()`.
     - Stop's `jp-button` `toHaveAttribute('aria-disabled', 'true')`.
     - The kernel label `toHaveText('No Kernel')`.
     - `editorToolbar(page)` `not.toHaveClass(/jp-Toolbar-micro/)`.
   - **`Should run the whole file in a console from the toolbar (run-editor-scripts AC2)`**
     - Fill `.jp-FileEditor .cm-content` with `print('run-1')` and click Run.
     - `.jp-CodeConsole-content .jp-OutputArea-output` filtered by `hasText: 'run-1'` `toHaveCount(1)`.
     - `page.getByRole('dialog')` `toHaveCount(0)`.
     - The kernel label `toHaveText('Python 3 (ipykernel)')`.
     - Fill the editor with `print('run-2')` and click Run.
     - `.jp-ConsolePanel` `toHaveCount(1)`. Outputs with `'run-2'` `toHaveCount(1)`, and outputs with `'run-1'` still `toHaveCount(1)`.
   - **`Should ask for a kernel when several match and not run after cancelling (run-editor-scripts AC3)`**
     1. Call `addKernelSpec(page, 'python3-run-editor-scripts-ac3', 'python', 'Python 3 (second)')`, then fill the editor with `print('ac3-token')`.
     2. Click Run. The dialog is visible, and `dialog.locator('optgroup[label="Start Python Kernel" i] option')` `toHaveCount(2)`. The `i` flag is needed because the label uses the kernelspec language, "python".
     3. Press `Escape`. `.jp-CodeConsole-content .jp-CodeCell` `toHaveCount(0)`, and the kernel label reads 'No Kernel'.
     4. Click the editor kernel item. In the dialog, call `getByRole('combobox').selectOption('Python 3 (ipykernel)')`, then click **Select Kernel**. Wait for `.jp-ConsolePanel [title="Kernel Idle"]`. Executed cells still `toHaveCount(0)`.
     5. Click the editor kernel item again, choose `No Kernel` and click Select. The kernel label reads 'No Kernel'.
     6. Click Run. The dialog appears. Choose 'Python 3 (ipykernel)' and click **Select Kernel**. Outputs with `'ac3-token'` `toHaveCount(1)`. Once `[title="Kernel Idle"]` shows, executed cells `toHaveCount(1)`.
   - **`Should interrupt the running file from the toolbar (run-editor-scripts AC4)`**
     - Fill the editor with ``import time; print('started', flush=True); time.sleep(120)`` and click Run.
     - Output `'started'` is visible.
     - Stop's `jp-button` `toHaveAttribute('aria-disabled', 'false')`. Click it.
     - Console output containing `KeyboardInterrupt` is visible, then `.jp-ConsolePanel [title="Kernel Idle"]` is visible.
   - **`Should show and switch the linked console kernel from the editor toolbar (run-editor-scripts AC5)`**
     - Run `print(1)`. The kernel label reads 'Python 3 (ipykernel)'.
     - Click the kernel item. The dialog is visible. Choose `No Kernel` and click Select.
     - Both the editor kernel label and `.jp-ConsolePanel .jp-Toolbar-kernelName` read 'No Kernel', and Stop is `aria-disabled="true"`.
     - Click the kernel item, choose 'Python 3 (ipykernel)' and click **Select Kernel**. Wait for Kernel Idle.
     - Click into `.jp-ConsolePanel .jp-CodeConsole-input`, then call `page.menu.clickMenuItem('File>Close Tab')`.
     - `.jp-ConsolePanel` `toHaveCount(0)`, the kernel label reads 'No Kernel', and Stop is disabled.
   - **`Should not add run items to text and Markdown editors (run-editor-scripts AC6)`**
     - Use `File>New>Text File` (`untitled.txt`) and `File>New>Markdown File` (`untitled.md`).
     - For each file, call `page.activity.activateTab(name)`. In its toolbar, `[data-jp-item-name="run"]`, `"interrupt"` and `"kernelName"` are each `toBeHidden()`, and the toolbar `toHaveClass(/jp-Toolbar-micro/)`.
     - Then call `activateTab('untitled.py')`; its Run button is `toBeVisible()`. This test opens no console, so tab names are unique.
   - **`Should show run items for R files only when an R kernel exists (run-editor-scripts AC7)`**
     - Call ``page.contents.uploadContent('x <- 1\n', 'text', `${tmpPath}/script.r`)``, and do the same for `script.jl` with `x = 1`. Open both with `page.filebrowser.open(...)`.
     - Assert that the `script.r` items are hidden.
     - Then call `addKernelSpec(page, 'ir-run-editor-scripts-ac7', 'R', 'R (mock)')`. Do not reopen the file.
     - After `activateTab('script.r')`, Run, Stop and the kernel name are `toBeVisible()`.
     - After `activateTab('script.jl')`, all three are `toBeHidden()`, and the toolbar `toHaveClass(/jp-Toolbar-micro/)`.
     - Never click Run on the R file, because the mocked kernel does not exist on the server.
   - **`Should reuse the console created for the editor when running from the toolbar (run-editor-scripts AC8)`**
     1. Fill the editor with `print('line-1')\nprint('line-2')`.
     2. Right-click `.jp-FileEditor` and choose **Create Console for Editor**. In the dialog, `selectOption('Python 3 (ipykernel)')` and click **Select Kernel**. Wait for Kernel Idle.
     3. Click the `line-1` text in the editor and press `Shift+Enter`. Output `'line-1'` `toHaveCount(1)`.
     4. The kernel label reads 'Python 3 (ipykernel)'.
     5. Click Run. `.jp-ConsolePanel` `toHaveCount(1)`, and output `'line-2'` `toHaveCount(1)`.
     6. Click the editor, open the Run menu with `page.menu.openLocator('Run')`, and check that the `menuitemcheckbox` 'Run All Code' (exact) is `toBeEnabled()`. Follow the pattern at `file-edit.test.ts:91-102`.
   - **`Should stop at a breakpoint when running the file from the toolbar (run-editor-scripts AC9)`**
     1. Fill the editor with `a = 1\nb = 2\nprint(a + b)` and click Run. Output `'3'` is visible.
     2. Click `.jp-FileEditor .cm-content` so the editor is current again. The debugger only updates on `currentChanged` (`packages/debugger-extension/src/index.ts:273-282`).
     3. `editorToolbar(page).locator('[data-jp-item-name="debugger-icon"] + [data-jp-item-name="kernelName"]')` `toHaveCount(1)`. The name `debugger-icon` comes from `packages/debugger/src/handler.ts:25`.
     4. Call `page.debugger.switchOn()` and `page.sidebar.openTab('jp-debugger-sidebar')`, click the editor, then call `page.notebook.waitForCodeGutter()`, `page.notebook.clickCodeGutter(2)` and `page.debugger.waitForBreakPoints()`.
     5. Click Run again, then call `page.debugger.waitForCallStack()`. The variables panel's `getByRole('treeitem', { name: 'a:' })` is visible. Follow `galata/test/jupyterlab/debugger.test.ts:345-400`.
     6. In a `finally`, call `debuggerService.continue()` when `hasStoppedThreads()`, as `debugger.test.ts:142-150` does.
   - **`Should use the toolbar-started kernel for tooltip and completion (run-editor-scripts AC10)`**
     - Fill the editor with `import os` and click Run. Wait for Kernel Idle.
     - Click at the end of the editor text, type `\nprint(` and press `Shift+Tab`. `.jp-Tooltip` is visible and contains `print`.
     - Press `Escape`, type `\nos.pa` and press `Tab`. `.jp-Completer:not(.lm-mod-hidden) .jp-Completer-item[data-value="path"]` is visible. Only the kernel can offer this word, because it is not in the document.

4. Write the case scripts and `chmod +x` each one:
   - `.hublaunch/e2e/cases/run-editor-scripts/run-galata.sh`, a plan-local helper;
   - `.hublaunch/e2e/cases/run-editor-scripts/1.sh` … `10.sh`.

   The helper starts a private server for each run, so the cases are parallel-safe (Assumption 14):

   ```bash
   #!/usr/bin/env bash
   # Runs the Galata tests labelled "(run-editor-scripts <ACn>)" against a private
   # JupyterLab server and prints one evidence line.
   set -uo pipefail
   ac="$1"
   root="${HULA_E2E_REPO_ROOT:-${2:-$PWD}}"
   token="${HULA_E2E_CASE_TOKEN:-${HULA_E2E_RUN_ID:-local}-$ac}"
   token="${token//[^A-Za-z0-9_.-]/-}"
   export PATH="$root/venv/bin:$PATH"
   work="$(mktemp -d "${TMPDIR:-/tmp}/run-editor-scripts-$token-XXXXXX")"
   server_pid=""
   cleanup() {
     if [ -n "$server_pid" ] && kill -0 "$server_pid" 2>/dev/null; then
       kill -TERM "$server_pid"
       for _ in $(seq 1 30); do kill -0 "$server_pid" 2>/dev/null || break; sleep 1; done
       kill -KILL "$server_pid" 2>/dev/null
     fi
     rm -rf "$work"
   }
   trap cleanup EXIT
   fail() {
     [ -f "$work/test.log" ] && tail -n 60 "$work/test.log" >&2
     echo "$ac FAIL passed=${1:-0} token=$token"
     exit 1
   }
   probe() {
     python -c 'import sys, urllib.request; urllib.request.urlopen(sys.argv[1], timeout=2)' "$1" 2>/dev/null
   }
   # Under `env -i` with a throwaway HOME, find the Chromium that Playwright installed.
   if [ -z "${PLAYWRIGHT_BROWSERS_PATH:-}" ] && ! ls -d "$HOME"/.cache/ms-playwright/chromium* >/dev/null 2>&1; then
     owner_home="$(getent passwd "$(stat -c %U "$root")" 2>/dev/null | cut -d: -f6)"
     for dir in "$owner_home/.cache/ms-playwright" /ms-playwright; do
       if ls -d "$dir"/chromium* >/dev/null 2>&1; then export PLAYWRIGHT_BROWSERS_PATH="$dir"; break; fi
     done
   fi
   cd "$root/galata" || fail
   mkdir -p "$work/root"
   for attempt in 1 2 3; do
     port="$(python -c 'import socket; s = socket.socket(); s.bind(("127.0.0.1", 0)); print(s.getsockname()[1])')"
     JUPYTERLAB_GALATA_ROOT_DIR="$work/root" jupyter lab --config ./jupyter_server_test_config.py \
       --ServerApp.port="$port" >"$work/server-$attempt.log" 2>&1 &
     server_pid=$!
     for _ in $(seq 1 180); do
       probe "http://localhost:$port/api" && break 2
       kill -0 "$server_pid" 2>/dev/null || break
       sleep 1
     done
     kill -TERM "$server_pid" 2>/dev/null; wait "$server_pid" 2>/dev/null; server_pid=""
   done
   if [ -z "$server_pid" ]; then tail -n 40 "$work"/server-*.log >&2; fail; fi
   TARGET_URL="http://localhost:$port" jlpm test --project jupyterlab --reporter=list \
     --output "$work/test-results" test/jupyterlab/file-edit.test.ts \
     -g "\\(run-editor-scripts $ac\\)" >"$work/test.log" 2>&1
   status=$?
   passed=$(grep -Eo '[0-9]+ passed' "$work/test.log" | grep -Eo '[0-9]+' | tail -n1)
   failed=$(grep -Eo '[0-9]+ (failed|flaky)' "$work/test.log" | grep -Eo '[0-9]+' | tail -n1)
   passed=${passed:-0}; failed=${failed:-0}
   if [ "$status" -eq 0 ] && [ "$passed" -ge 1 ] && [ "$failed" -eq 0 ]; then
     echo "$ac PASS passed=$passed token=$token"
     exit 0
   fi
   fail "$passed"
   ```

   - The server never uses port 8888, so a case never touches the sandbox e2e command's server or another case's server. Its files, kernels and Playwright output live only under `$work`.
   - The startup loop polls the server with a retrying check; it is not a fixed wait. A port taken between choosing and binding makes the server exit (`port_retries = 0` in `jupyterlab/galata/__init__.py:27-28`), and the loop retries with a new port.
   - Command-line traits override the `--config` file, so `--ServerApp.port` wins over the file's `port = 8888`. If the server log shows 8888 anyway, switch to `jlpm start --ServerApp.port="$port"` and check again.
   - SIGTERM makes Jupyter Server shut down its kernels before it exits. The `KILL` fallback covers a hung shutdown.
   - The closing `\)` keeps `AC1` from matching `AC10`.
   - "No tests found", a failed test and a flaky pass all exit non-zero with `passed=0` or a non-zero `failed` count.
   - On success, stdout is exactly one line, so `expectRegex` `^ACn PASS passed=[1-9]` matches it.

   Each `<n>.sh` is:

   ```bash
   #!/usr/bin/env bash
   # (run-editor-scripts AC<n>) runs the matching Galata test in file-edit.test.ts.
   root="${HULA_E2E_REPO_ROOT:-$1}"
   exec bash "$root/.hublaunch/e2e/cases/run-editor-scripts/run-galata.sh" AC<n> "$root"
   ```

   The scripts call neither `hula` nor `gh`, so no `gh` stub is needed.
5. Run `jlpm build` at the root and run the new group against a server:

   ```bash
   cd galata && jlpm test --project jupyterlab --reporter=list test/jupyterlab/file-edit.test.ts -g 'run-editor-scripts'
   ```

   Every new test must fail on an `expect` assertion. Record the failure lines for the pull request; they are the baseline (`main` plus the tests). Then make commit 1 with the tests and the scripts.

### Phase 2: Shared lookup (commit 2 starts)

6. In `packages/fileeditor-extension/src/commands.ts`:
   - Change the console import (line 24) to `import type { ConsolePanel, IConsoleTracker } from '@jupyterlab/console';`.
   - Add this at module level, after `FACTORY` (line 127):

     ```ts
     /**
      * Find the console linked to an editor by path.
      */
     export function findConsoleForEditor(
       consoleTracker: IConsoleTracker | null,
       widget: IDocumentWidget<FileEditor> | null
     ): ConsolePanel | undefined {
       if (!widget) {
         return undefined;
       }
       return consoleTracker?.find(
         panel =>
           panel.sessionContext.path === widget.context.path ||
           panel.sessionContext.session?.path === widget.context.path
       );
     }
     ```

   - Replace the body of `getConsoleForEditor` (lines 813-822) with `findConsoleForEditor(consoleTracker, tracker.currentWidget)`. Its callers already use `?.`.
   - Do not touch the other lookups.

### Phase 3: Toolbar items

7. Create `packages/fileeditor-extension/src/toolbar.ts`:
   - Use the copyright header from the other files.
   - Use `import type` for type-only imports.
   - Value imports: `Toolbar` from `@jupyterlab/apputils`; `ConsolePanel` from `@jupyterlab/console`; `runIcon`, `stopIcon` and `ToolbarButton` from `@jupyterlab/ui-components`; `PanelLayout` and `Widget` from `@lumino/widgets`; `findConsoleForEditor` from `./commands`.

   Structure:

   ```ts
   /**
    * Toolbar items that run an editor's file in its linked console.
    */
   export namespace ToolbarItems {
     export interface IOptions {
       commands: CommandRegistry;
       consoleTracker: IConsoleTracker | null;
       languages: IEditorLanguageRegistry;
       sessionDialogs: ISessionContextDialogs;
       specsManager: KernelSpec.IManager;
       translator: ITranslator;
     }
     export function createRunButton(widget: IDocumentWidget<FileEditor>, options: IOptions): Widget;
     export function createInterruptButton(widget: IDocumentWidget<FileEditor>, options: IOptions): Widget;
     export function createKernelNameItem(widget: IDocumentWidget<FileEditor>, options: IOptions): Widget;
   }

   namespace Private {
     export interface IState {
       /** Kernelspecs whose language matches the editor's, ignoring case. */
       specs: KernelSpec.ISpecModel[];
       console: ConsolePanel | null;
     }
     export function watch(item: Widget, widget: IDocumentWidget<FileEditor>, options: ToolbarItems.IOptions, update: (state: IState) => void): void;
     export function matchingSpecs(widget: IDocumentWidget<FileEditor>, options: ToolbarItems.IOptions): KernelSpec.ISpecModel[];
     export async function openConsole(widget: IDocumentWidget<FileEditor>, options: ToolbarItems.IOptions, language: string): Promise<ConsolePanel>;
     export async function prepareConsole(widget: IDocumentWidget<FileEditor>, options: ToolbarItems.IOptions): Promise<ConsolePanel | null>;
   }
   ```

   Behaviour:

   - **`matchingSpecs`**
     - Returns `[]` when `consoleTracker` is null.
     - Otherwise it computes `const name = options.languages.findByMIME(widget.content.model.mimeType)?.name.toLowerCase()`. It returns `Object.values(options.specsManager.specs?.kernelspecs ?? {})` filtered with a type guard, `(spec): spec is KernelSpec.ISpecModel => !!name && spec?.language.toLowerCase() === name`.
   - **`watch`**
     - Keeps `let linked: ConsolePanel | null = null`. Its `refresh()`:
       1. returns early if `item.isDisposed`;
       2. computes `next = findConsoleForEditor(...)`, treating a disposed console as `null`;
       3. when `next !== linked`, disconnects `refresh` from the old console's `sessionContext.kernelChanged` and `disposed`, and connects it to the new console's, with `item` as `thisArg`;
       4. calls `update({ specs: matchingSpecs(...), console: linked })`.
     - Connects `refresh`, with `item` as `thisArg`, to `widget.content.model.mimeTypeChanged`, `options.specsManager.specsChanged`, `options.consoleTracker?.widgetAdded` and `widget.context.pathChanged`.
     - Calls `refresh()` once.
   - **`openConsole`**
     - Executes `console:create` with `{ activate: true, name: widget.context.contentsModel?.name, path: widget.context.path, kernelPreference: { language, shouldStart: false }, ref: widget.id, insertMode: 'split-bottom' }` and keeps the result as `unknown`.
     - Throws `new Error('Failed to open a console')` unless the result is an `instanceof ConsolePanel`.
     - Connects `widget.context.pathChanged`, with `panel` as `thisArg`, to a slot that calls `void panel.sessionContext.session?.setPath(path)` and `setName(widget.context.contentsModel?.name ?? '')`.
     - Awaits `panel.sessionContext.initialize()`. The call is idempotent and reuses a running session for the same path.
     - Returns the panel.
   - **`prepareConsole`** returns the console to run in, or `null`:
     1. `specs = matchingSpecs(...)`. Return `null` if it is empty.
     2. `panel = findConsoleForEditor(...)`.
     3. If there is no panel, take `const [first] = specs` (step 1 guarantees it exists) and `panel = await openConsole(widget, options, first.language)`. Then, if `hasNoKernel`:
        - when `specs.length === 1`, `await sessionContext.changeKernel({ name: first.name })`;
        - otherwise `await options.sessionDialogs.selectKernel(sessionContext)`.
     4. Otherwise, if the panel's `hasNoKernel`, `await options.sessionDialogs.selectKernel(panel.sessionContext)`.
     5. Return `panel.isDisposed || panel.sessionContext.hasNoKernel ? null : panel`.

     This takes the single match from `specs` instead of calling `SessionContext.getDefaultKernel`, which would log a `console.warn` on every first Run (`sessioncontext.tsx:2151-2159`).
   - **`createRunButton`**
     - Creates `new ToolbarButton({ icon: runIcon, tooltip: trans.__('Run the file in a console'), onClick })`.
     - `onClick` ignores clicks while a `pending` flag is set. It awaits `prepareConsole` inside a `try/finally` that clears `pending`.
     - Then, if a panel came back and `!widget.isDisposed`, it reads `widget.content.model.sharedModel.getSource()`. If that text is not empty, it executes `console:inject` with `{ activate: false, code, path: widget.context.path }`, as `commands.ts:965-967` does.
     - The whole click handler ends with `.catch(reason => console.error('Failed to run the file.', reason))`.
     - Calls `watch(button, …, state => button.setHidden(state.specs.length === 0))`.
   - **`createInterruptButton`**
     - Creates `new ToolbarButton({ icon: stopIcon, tooltip: trans.__('Interrupt the kernel'), enabled: false, onClick: () => void findConsoleForEditor(...)?.sessionContext.session?.kernel?.interrupt() })`.
     - Its `watch` update calls `setHidden(state.specs.length === 0)` and sets `button.enabled = state.console?.sessionContext.hasNoKernel === false`.
   - **`createKernelNameItem`**
     - Starts with `const item = new Widget(); const layout = (item.layout = new PanelLayout());` and keeps `let child: Widget | null` and `let shown: ConsolePanel | null | undefined`.
     - Its `watch` update calls `item.setHidden(state.specs.length === 0)`. When `state.console !== shown`, it disposes `child` and replaces it with:
       - with a console: `Toolbar.createKernelNameItem(state.console.sessionContext, options.sessionDialogs, options.translator)`;
       - without one: `new ToolbarButton({ className: 'jp-Toolbar-kernelName', label: trans.__('No Kernel'), tooltip: trans.__('Switch kernel'), onClick })`, plus `addClass('jp-KernelName')`. Its `onClick` opens a console for the first matching spec's language with `openConsole`, then awaits `selectKernel` if `hasNoKernel`. Errors go to `console.error`.
     - Then it calls `layout.addWidget(child)`.

   Match the repo's idioms:
   - a `ToolbarItems` namespace with `create*` functions (`packages/htmlviewer/src/widget.tsx:310-334`);
   - a `Private` namespace at the bottom of the file;
   - early returns;
   - short docstrings;
   - no inline comments, except one on `shouldStart: false`: "the kernel is chosen by Run so it can await the choice".

### Phase 4: Wiring and schema

8. In `packages/fileeditor-extension/src/index.ts`:
   - Append `IToolbarWidgetRegistry` to the main `plugin`'s `optional` list (lines 97-109). It is already imported at line 20.
   - Append `toolbarRegistry: IToolbarWidgetRegistry | null` as the last `activate` parameter (lines 323-342).
   - Import `ToolbarItems` from `./toolbar`. `FileEditor` is already imported as a type.
   - Right after `const isEnabled = …` (lines 354-356), before the restorer and the command setup, add:

     ```ts
     if (toolbarRegistry) {
       const options = {
         commands,
         consoleTracker,
         languages,
         sessionDialogs,
         specsManager: app.serviceManager.kernelspecs,
         translator
       };
       toolbarRegistry.addFactory<IDocumentWidget<FileEditor>>(FACTORY, 'run', widget =>
         ToolbarItems.createRunButton(widget, options)
       );
       toolbarRegistry.addFactory<IDocumentWidget<FileEditor>>(FACTORY, 'interrupt', widget =>
         ToolbarItems.createInterruptButton(widget, options)
       );
       toolbarRegistry.addFactory<IDocumentWidget<FileEditor>>(FACTORY, 'kernelName', widget =>
         ToolbarItems.createKernelNameItem(widget, options)
       );
     }
     ```

9. In `packages/fileeditor-extension/schema/plugin.json`, change lines 187-189 to:

   ```json
   "jupyter.lab.toolbars": {
     "Editor": [
       { "name": "run", "rank": 10 },
       { "name": "interrupt", "rank": 20 },
       { "name": "kernelName", "rank": 1000 }
     ]
   },
   ```

   Leave the `toolbar` property (lines 206-214) unchanged.

### Phase 5: Docs

10. In `docs/source/user/documents_kernels.md`, after the paragraph "_Any_ text file (Markdown, Python, R, LaTeX, C++, etc.) … in this manner." (lines 42-43) and before `(subshell-console)=`, add a `(run-from-toolbar)=` label and this paragraph:

    > Files in a language with an installed kernel, such as Python, R or Julia, also show **Run** and **Stop** buttons and the kernel name in the editor toolbar. Run opens a console below the editor if there is none yet, starts a kernel for the file's language (asking which one when several are installed) and runs the whole file there, including unsaved changes. Stop interrupts the kernel, and clicking the kernel name changes it. To hide these buttons, add them with `"disabled": true` to the Text Editor `toolbar` setting.

    Keep the file's existing label style, as in `(create-console)=` and `(send-code)=`. Add no screencast.

### Phase 6: Build, verify, lint

11. Run `jlpm build` at the root and run the new group again: all 10 tests pass. Then run the whole `file-edit.test.ts` file, followed by `toolbars.test.ts` and `debugger.test.ts` in the `jupyterlab` project. The existing "Console Interactions" and "Start debug session (Script)" tests must pass unchanged.
12. Run each case script the way the harness does, twice in a row:

    ```bash
    env -i PATH="$PATH" HOME="$(mktemp -d)" LANG=C HULA_E2E_REPO_ROOT="$PWD" \
      HULA_E2E_RUN_ID=selfcheck-1 HULA_E2E_CASE_TOKEN=selfcheck-1-<n> \
      bash .hublaunch/e2e/cases/run-editor-scripts/<n>.sh "$PWD" "" <n>
    ```

    - Both runs must print `ACn PASS passed=1 token=…`.
    - Show that the cases are parallel-safe: start `1.sh`, `2.sh` and `6.sh` at the same time, each with its own `HULA_E2E_CASE_TOKEN`, while the sandbox's server on port 8888 is running. All three pass, port 8888 still answers afterwards, and no `${TMPDIR:-/tmp}/run-editor-scripts-*` folder is left behind.
    - If Chromium is still not found, set `PLAYWRIGHT_BROWSERS_PATH` to the installed browsers' path and say so in the PR description.

    For the failing baseline, never revert the fix on the branch itself. Instead:
    1. Create a throwaway worktree of commit 1 (`main` plus the tests) with `git worktree add ../jl-baseline <commit-1-sha>`.
    2. Give the worktree its own venv, because an editable install serves its own `dev_mode` build: `python -m venv venv && venv/bin/pip install -e ".[dev,test]" && PATH="$PWD/venv/bin:$PATH" jlpm install && jlpm build`.
    3. Run each script once there, with `HULA_E2E_REPO_ROOT` set to the worktree. Each must print `ACn FAIL …`.
    4. Record those results in the PR description, then remove the worktree.
13. Lint:
    - `jlpm eslint:base --config eslint.config.typecheck.mjs packages/fileeditor-extension/src/commands.ts packages/fileeditor-extension/src/index.ts packages/fileeditor-extension/src/toolbar.ts galata/test/jupyterlab/file-edit.test.ts` must add no warnings.
    - `jlpm tsec` must add no findings.
    - The pre-commit hooks (prettier, eslint) must pass.

    Then make commit 2 with the fix, the schema and the docs.
14. Run the screenshot tests that open Python editors:
    - `galata/test/documentation/general.test.ts`;
    - `galata/test/documentation/completer.test.ts`;
    - `galata/test/documentation/debugger.test.ts`;
    - `galata/test/jupyterlab/debugger.test.ts`;
    - `galata/test/jupyterlab/outputarea-stdin.test.ts`.

    Update only the snapshots that changed because of the editor toolbar, using `--update-snapshots` on Linux, and look at each image. Make commit 3 only if any of them changed. If CI later produces different images, use the CI versions.

### Phase 7: Hand-off material (no upstream posting)

15. Take before (`main`) and after screenshots of a Python editor toolbar, cropped to the toolbar and the top of the editor. Make a Playwright recording of Run → output → Stop with `page.screencast.start({ path })`, `showActions()` and `showChapter()`, and save it outside `galata/test-results/`. Do not commit these files; list their paths in the run summary for the person.
16. Draft the pull request description with the `.github/pull_request_template.md` headings in order:
    - **References:** jupyterlab/jupyterlab#12172. No other PR exists for it (checked with `gh pr list --repo jupyterlab/jupyterlab --state all --search 12172`).
    - **Code changes:** the approach, plus the sentence about the console versus in-editor output.
    - **User-facing changes:** who benefits (anyone who runs scripts from the editor) and how they notice (new toolbar buttons on Python/R/Julia files), plus the screenshots and the recording.
    - **Backwards-incompatible changes:** `None`. The main plugin only gains an optional `IToolbarWidgetRegistry` dependency, and text-file toolbars are unchanged.
    - **AI usage:** the tools and models with their effort levels, and "NO" to human review unless a person reviewed it.

    Title: "Add Run, Stop and kernel name to the text editor toolbar". Keep it a draft. Note the restored-console behaviour (Assumption 12), the baseline failures from step 12, and the follow-ups (in-editor output, Kernel menu). Do not post on jupyterlab/jupyterlab.

## Technical Considerations

- **Dependencies:** no new packages and no new commands, so `galata/test/documentation/commands.test.ts-snapshots/commandsList-documentation-linux.json` does not change. `galata/test/jupyterlab/toolbars.test.ts:15-44` only checks items with a `command`, and the new items have none.
- **Plugin activation order:** the main `plugin` requires `IEditorWidgetFactory`, so it activates after `widgetFactory`. If an editor toolbar is built before the factories exist, `factoryAdded` replaces its items (`packages/apputils/src/toolbar/factory.ts:337-367`).
- **Kernel choice flow:**
  - With `shouldStart: false`, the console's `initialize()` returns `false`, so the console never shows its own dialog.
  - The console's `ready` then resolves without a session, and `console:inject` checks `session?.kernel` (`packages/console-extension/src/index.ts:1360-1372`).
  - Run only injects after `changeKernel()` or `selectKernel()` has resolved, so the kernel exists by then.
  - A `Shift Enter` pressed while Run is still starting the kernel can be dropped. This brief edge case is accepted and not tested.
- **Downstream:** Jupyter Notebook 7 and JupyterLite use `@jupyterlab/fileeditor-extension`, so their Python editors get the items too. Where `console:create` is not available, `openConsole` throws and the error is logged. Users can turn the items off in the settings.
- **Security:** no HTML sinks are used (only `ToolbarButton`), so `jlpm tsec` reports nothing new. Code runs only when the user clicks Run, in a kernel the user chose or in the only matching one.
- **Performance:** each editor item connects about six signals. On each kernelspec change, text files do only a MIME lookup.
- **E2E isolation:** each case script runs its own server, root folder and Playwright output folder, namespaced with `$HULA_E2E_CASE_TOKEN` (Assumption 14). The kernelspec mocks are per page (`page.route`) and never reach the server. Two cases running at once therefore share no files, kernels, settings or ports.

## Edge Cases

- **Double-click on Run** while the console is opening or the dialog is open: the `pending` guard ignores the second click.
- **Console closed while Run waits for the dialog:** `panel.isDisposed` makes Run stop.
- **Editor closed before the code is sent:** `widget.isDisposed` makes Run stop.
- **A kernel for the file's path is still running from a closed console:** the new console reconnects to it through `initialize()` (`shouldReuse`), and Run runs without asking.
- **File renamed between `.txt` and `.py`:** the items appear or disappear through `mimeTypeChanged`, and the console link follows the rename through `setPath`.
- **Kernelspecs not loaded yet when the editor opens:** the items stay hidden until `specsChanged` fires.
- **Two views of the same file:** both link to the same console by path.
- **Read-only file:** the read-only indicator sits between Stop and the kernel name. Run still works, because it does not write the file.
- **Empty file:** Run opens the console and kernel but sends nothing, like Run All Code.

## Testing Strategy

- **Unit (Jest):** none. `@jupyterlab/fileeditor-extension` has no `test/` folder. A Jest harness for the toolbar, console and kernel wiring would cost more to maintain than this change is worth (AGENTS.md "Tests"). The behaviour needs a real kernel and the shell, so Galata tests it.
- **Integration (Galata):** the 10 tests from Phase 1, one per acceptance criterion. Each is labelled `(run-editor-scripts ACn)` and runs in the sandbox e2e command, which includes `test/jupyterlab/file-edit.test.ts`.
  - These existing tests must stay green unchanged: `file-edit.test.ts` "Console Interactions" (lines 66-226), `debugger.test.ts` "Start debug session (Script)" (lines 345-400), `toolbars.test.ts` and `inspector-tooltip.test.ts`.
- **Manual:** derived from the End-to-End Test Cases below. The Phase 7 recording covers Run, output and Stop for the person reviewing.

## Documentation Updates

- `docs/source/user/documents_kernels.md`: one paragraph on Run, Stop and the kernel name (Phase 5).
- `docs/source/user/interface_customization.md:198-240` already documents the Text Editor toolbar setting and needs no change.
- No changelog file: JupyterLab builds its release notes from PR titles.

## Dependencies & Related Work

- Upstream issue jupyterlab/jupyterlab#12172 is open and labelled `enhancement`, `help wanted` and `pkg:fileeditor`; AGENTS.md counts `help wanted` as agreement. It has no `status:Needs Discussion` or `status:Needs Triage` label, and no pull request references it.
- Elyra's script editor is prior art for in-editor output. That is a possible follow-up, not part of this change.
- The earlier plan `.hublaunch/plans/2026-12-25-10-50-editor-toolbar-run-stop-kernel.md` is superseded by this file; do not implement from it.

## Acceptance Criteria

- AC1: On a Python file, the text editor toolbar shows a Run button, a Stop button and the kernel name ("No Kernel" until the file is run).
- AC2: Clicking Run on a Python file with no console opens a console below the editor, starts the only installed Python kernel without asking, and runs the whole file there; clicking Run again runs the current editor text again in the same console.
- AC3: When several kernels for the file's language are installed, Run asks which kernel to use with that language's kernels listed first; picking one runs the file, and cancelling runs nothing, even after a kernel is picked later.
- AC4: Stop interrupts code that Run started in the console.
- AC5: The kernel name in the editor toolbar shows the kernel of the console linked to the file, and clicking it opens the kernel chooser for that console; it goes back to "No Kernel" when the console is closed.
- AC6: Plain text and Markdown files get no new toolbar items, and their toolbar stays collapsed as before.
- AC7: R and Julia files show the Run/Stop/kernel items when a kernel for that language is installed, and not when none is.
- AC8: "Create Console for Editor" and Shift+Enter keep working, and Run reuses that console instead of opening a second one.
- AC9: The debugger works on a file run from the toolbar: its button sits before the kernel name in the editor toolbar, and a breakpoint stops a toolbar Run.
- AC10: The tooltip (Shift+Tab) and kernel completions in the editor use the kernel started by Run.

</details>

## End-to-End Test Cases

Each case is a labelled Galata test in `galata/test/jupyterlab/file-edit.test.ts`, which the sandbox e2e command runs. Each case also has a `script` that runs only that test through `.hublaunch/e2e/cases/run-editor-scripts/run-galata.sh <ACn>` (Implementation Step 4). The script starts a private JupyterLab server with its own root folder and Playwright output folder, namespaced with `$HULA_E2E_CASE_TOKEN`, and removes them on exit. Every case is therefore parallel-safe. Each test creates its own files in Galata's per-test `tmpPath` and uses only web-first assertions.

```json
{
  "version": 1,
  "cases": [
    {
      "index": 1,
      "item": "Python file shows Run, Stop and the kernel name in the editor toolbar",
      "driver": "cli",
      "script": ".hublaunch/e2e/cases/run-editor-scripts/1.sh",
      "expectRegex": "^AC1 PASS passed=[1-9]",
      "expected": "The untitled.py editor toolbar shows a visible Run button, a disabled Stop button and a kernel item reading 'No Kernel', each exactly once. Fails if any item is missing, duplicated, or the toolbar stays collapsed (as on main).",
      "needsRealClaude": false,
      "parallelSafe": true,
      "criterion": "AC1",
      "setup": "Galata test 'Should show Run, Stop and the kernel name on a Python file (run-editor-scripts AC1)'; the file's beforeEach creates untitled.py. The script runs it on a private JupyterLab server whose root folder and Playwright output are namespaced with $HULA_E2E_CASE_TOKEN and removed on exit."
    },
    {
      "index": 2,
      "item": "Run opens a console below the editor, starts the only Python kernel and runs the whole file; a second Run reuses it",
      "driver": "cli",
      "script": ".hublaunch/e2e/cases/run-editor-scripts/2.sh",
      "expectRegex": "^AC2 PASS passed=[1-9]",
      "expected": "After filling the editor with print('run-1') and clicking Run, a console appears with no kernel dialog, shows 'run-1', and the editor kernel item reads 'Python 3 (ipykernel)'. After editing to print('run-2') and clicking Run again, there is still exactly one .jp-ConsolePanel and 'run-2' appears once. Fails if no console opens, a kernel dialog is shown, a second console opens, or stale text runs.",
      "needsRealClaude": false,
      "parallelSafe": true,
      "criterion": "AC2",
      "setup": "Galata test 'Should run the whole file in a console from the toolbar (run-editor-scripts AC2)'. The script runs it on a private JupyterLab server whose root folder and Playwright output are namespaced with $HULA_E2E_CASE_TOKEN and removed on exit."
    },
    {
      "index": 3,
      "item": "With two Python kernels, Run asks which one to use; cancelling runs nothing, even after a kernel is picked later",
      "driver": "cli",
      "script": ".hublaunch/e2e/cases/run-editor-scripts/3.sh",
      "expectRegex": "^AC3 PASS passed=[1-9]",
      "expected": "With /api/kernelspecs mocked to add a second Python kernelspec and specs refreshed, clicking Run shows the kernel dialog with both Python kernels under the 'Start Python Kernel' group. Pressing Escape leaves the console with zero executed cells; picking 'Python 3 (ipykernel)' from the editor kernel item afterwards still leaves zero executed cells. Clicking Run again and choosing 'Python 3 (ipykernel)' shows the file's output once. Fails if no dialog appears, the language group is missing, or the cancelled run executes later.",
      "needsRealClaude": false,
      "parallelSafe": true,
      "criterion": "AC3",
      "setup": "Galata test 'Should ask for a kernel when several match and not run after cancelling (run-editor-scripts AC3)'; page.route on /api/kernelspecs adds a cloned spec (unique name per test) with language 'python', then window.jupyterapp.serviceManager.kernelspecs.refreshSpecs(). The mock is per page, and the script runs the test on a private JupyterLab server whose root folder and Playwright output are namespaced with $HULA_E2E_CASE_TOKEN and removed on exit."
    },
    {
      "index": 4,
      "item": "Stop interrupts code started with Run",
      "driver": "cli",
      "script": ".hublaunch/e2e/cases/run-editor-scripts/4.sh",
      "expectRegex": "^AC4 PASS passed=[1-9]",
      "expected": "The editor holds `import time; print('started', flush=True); time.sleep(120)`; after Run shows 'started', clicking the now-enabled Stop button makes 'KeyboardInterrupt' appear in the console output and the kernel return to idle. Fails if Stop stays disabled or the sleep keeps running.",
      "needsRealClaude": false,
      "parallelSafe": true,
      "criterion": "AC4",
      "setup": "Galata test 'Should interrupt the running file from the toolbar (run-editor-scripts AC4)'. The script runs it on a private JupyterLab server whose root folder and Playwright output are namespaced with $HULA_E2E_CASE_TOKEN and removed on exit."
    },
    {
      "index": 5,
      "item": "The kernel item follows the linked console's kernel and opens its kernel chooser",
      "driver": "cli",
      "script": ".hublaunch/e2e/cases/run-editor-scripts/5.sh",
      "expectRegex": "^AC5 PASS passed=[1-9]",
      "expected": "After Run, the editor kernel item reads 'Python 3 (ipykernel)'. Clicking it opens the kernel dialog; choosing 'No Kernel' makes both the editor item and '.jp-ConsolePanel .jp-Toolbar-kernelName' read 'No Kernel' and disables Stop. Starting a kernel again and then closing the console tab returns the editor item to 'No Kernel'. Fails if the editor item shows a stale name or the dialog changes a different session.",
      "needsRealClaude": false,
      "parallelSafe": true,
      "criterion": "AC5",
      "setup": "Galata test 'Should show and switch the linked console kernel from the editor toolbar (run-editor-scripts AC5)'. The script runs it on a private JupyterLab server whose root folder and Playwright output are namespaced with $HULA_E2E_CASE_TOKEN and removed on exit."
    },
    {
      "index": 6,
      "item": "Plain text and Markdown editors get no new items and keep the collapsed toolbar",
      "driver": "cli",
      "script": ".hublaunch/e2e/cases/run-editor-scripts/6.sh",
      "expectRegex": "^AC6 PASS passed=[1-9]",
      "expected": "A new Text File and a new Markdown File each show zero visible Run/Stop/kernel items in their editor toolbar, and that toolbar has the 'jp-Toolbar-micro' class. The untitled.py editor in the same session still shows its Run button. Fails if the items appear on text or Markdown files or their toolbar expands.",
      "needsRealClaude": false,
      "parallelSafe": true,
      "criterion": "AC6",
      "setup": "Galata test 'Should not add run items to text and Markdown editors (run-editor-scripts AC6)'; files created from File>New. The script runs it on a private JupyterLab server whose root folder and Playwright output are namespaced with $HULA_E2E_CASE_TOKEN and removed on exit."
    },
    {
      "index": 7,
      "item": "R and Julia editors show the items only when a kernel for that language is installed",
      "driver": "cli",
      "script": ".hublaunch/e2e/cases/run-editor-scripts/7.sh",
      "expectRegex": "^AC7 PASS passed=[1-9]",
      "expected": "With /api/kernelspecs mocked to add a kernelspec with language 'R' and specs refreshed, an editor for a new '.r' file shows Run, Stop and the kernel item, while a '.jl' file (no Julia kernel) shows none and keeps a collapsed toolbar. Fails if the R editor lacks the items, the Julia editor shows them, or the R items only appear after reopening the file.",
      "needsRealClaude": false,
      "parallelSafe": true,
      "criterion": "AC7",
      "setup": "Galata test 'Should show run items for R files only when an R kernel exists (run-editor-scripts AC7)'; files created in the test's tmpPath through page.contents and opened with page.filebrowser.open. The mock is per page, and the script runs the test on a private JupyterLab server whose root folder and Playwright output are namespaced with $HULA_E2E_CASE_TOKEN and removed on exit."
    },
    {
      "index": 8,
      "item": "Create Console for Editor and Shift+Enter still work, and Run reuses that console",
      "driver": "cli",
      "script": ".hublaunch/e2e/cases/run-editor-scripts/8.sh",
      "expectRegex": "^AC8 PASS passed=[1-9]",
      "expected": "After right-click > 'Create Console for Editor' and choosing 'Python 3 (ipykernel)', Shift+Enter on the first line sends it to the console, and the editor kernel item reads 'Python 3 (ipykernel)'. Clicking Run runs the whole file in that console: exactly one .jp-ConsolePanel, and the file's output appears. Run>Run All Code stays enabled. Fails if Run opens a second console, Shift+Enter stops working, or the kernel item ignores the existing console.",
      "needsRealClaude": false,
      "parallelSafe": true,
      "criterion": "AC8",
      "setup": "Galata test 'Should reuse the console created for the editor when running from the toolbar (run-editor-scripts AC8)'. The script runs it on a private JupyterLab server whose root folder and Playwright output are namespaced with $HULA_E2E_CASE_TOKEN and removed on exit."
    },
    {
      "index": 9,
      "item": "Debugger works on a file run from the toolbar",
      "driver": "cli",
      "script": ".hublaunch/e2e/cases/run-editor-scripts/9.sh",
      "expectRegex": "^AC9 PASS passed=[1-9]",
      "expected": "The editor holds three lines (`a = 1`, `b = 2`, `print(a + b)`). After Run starts the kernel and the editor tab is activated again, '.jp-DebuggerBugButton' appears in the editor toolbar directly before the kernel item. page.debugger.switchOn(), a breakpoint on line 2 and another toolbar Run make the call stack panel show a frame and the variables panel list 'a'. Fails if the bug button never appears, sits after the kernel item, or the breakpoint is not hit.",
      "needsRealClaude": false,
      "parallelSafe": true,
      "criterion": "AC9",
      "setup": "Galata test 'Should stop at a breakpoint when running the file from the toolbar (run-editor-scripts AC9)'; uses page.debugger helpers as in galata/test/jupyterlab/debugger.test.ts:345-400. The script runs it on a private JupyterLab server whose root folder and Playwright output are namespaced with $HULA_E2E_CASE_TOKEN and removed on exit."
    },
    {
      "index": 10,
      "item": "Tooltip and kernel completions in the editor use the kernel started by Run",
      "driver": "cli",
      "script": ".hublaunch/e2e/cases/run-editor-scripts/10.sh",
      "expectRegex": "^AC10 PASS passed=[1-9]",
      "expected": "After Run on a file containing `import os`, typing `print(` and pressing Shift+Tab in the editor shows a visible '.jp-Tooltip' containing 'print'. Typing `os.pa` and pressing Tab shows a completer item 'path', a word that only the kernel can supply because it is not in the document. Fails if the tooltip does not open or the completer offers only words from the document.",
      "needsRealClaude": false,
      "parallelSafe": true,
      "criterion": "AC10",
      "setup": "Galata test 'Should use the toolbar-started kernel for tooltip and completion (run-editor-scripts AC10)'. The script runs it on a private JupyterLab server whose root folder and Playwright output are namespaced with $HULA_E2E_CASE_TOKEN and removed on exit."
    }
  ]
}
```
