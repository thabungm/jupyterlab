# Add a setting to limit the size of files uploaded from the file browser

## Plan Summary

- **What / why:** JupyterLab has no way to cap the size of files users upload from the file browser (jupyterlab/jupyterlab#5413, labelled `help wanted`, `enhancement`, `pkg:filebrowser`). This plan adds a `maxFileUploadSizeMB` setting to the File Browser settings (default `0`, meaning no limit). When it is set, a file over the limit is refused with an "Upload Error" message before anything is sent to the server.
- **Key decisions:** The limit is enforced in one place, `FileBrowserModel.upload()`, right after the existing `allowFileUploads` check, so the Upload button, drag-and-drop and Open from URL are all covered. Drag-and-drop now also shows the "Upload Error" dialog for this refusal; today it only logs drop failures to the console. The docs say plainly that the limit applies only in the JupyterLab interface and is not a hard limit. This is the "safer alternative" chosen during planning.
- **Most important files:** `packages/filebrowser/src/model.ts`, `packages/filebrowser/src/listing.ts`, `packages/filebrowser-extension/schema/browser.json`, `packages/filebrowser-extension/src/index.ts`, `docs/source/user/files.md`, and the tests in `packages/filebrowser/test/` and `galata/test/jupyterlab/filebrowser.test.ts`.
- **Priority / complexity:** Medium priority (a long-standing user request), low complexity. About 40 changed source lines plus tests and docs. No server (Python) change.

## Problem Statement

People who run JupyterLab for others, such as teachers and hub operators, want to stop users from uploading very large files into the file browser. Today the only size-related code is `LARGE_FILE_SIZE` (15 MB, `packages/filebrowser/src/model.ts:32`). On Jupyter Server it only asks the user to confirm ("Large file size warning", `model.ts:466-473`, `:511-525`). It blocks uploads only on Notebook servers older than 5.1 (`model.ts:455-465`). There is nothing to configure.

Every UI upload goes through `FileBrowserModel.upload()` (`packages/filebrowser/src/model.ts:440-499`):

- the Upload toolbar button (`packages/filebrowser/src/upload.ts:55-68`), which shows "Upload Error" for the first failure in a batch;
- drag-and-drop of files and folders (`packages/filebrowser/src/listing.ts:2129-2192`), which only `console.error`s a failure (`:2151-2154`, `:2188-2191`);
- Open from URL (`packages/filebrowser-extension/src/index.ts:1155-1167`), which shows "Upload Error" on failure.

#### Planning Context

- **Key requirements**
  - Add a setting for the largest file a user may upload with the Upload button, by drag-and-drop, or with Open from URL.
  - Every one of those paths must show a clear message when a file is too big. Drag-and-drop must not fail silently.
  - The help pages must say plainly that this is not a hard limit: it is enforced only in the browser, a user can raise their own value, and other clients can still write larger files through the server.
  - Make the smallest change that fully fixes the issue, and do not break the other callers of `upload()`: folder drops, Open from URL, the overwrite prompt, the large-file prompt, and auto-open after upload.
- **Decisions made (with rationale)**
  - *Setting, not a server option.* The maintainer precedent for upload control is the `allowFileUploads` setting (PR #17676, docs PR #18040), and the 2018 maintainer comment on #5413 proposed a file browser setting. A real server-side cap would need a jupyter_server change, which is out of scope here.
  - *Check in the model, before any prompt.* One check in `upload()` covers every caller. Because it runs before the large-file and overwrite prompts, nobody is asked to confirm an upload that will be refused anyway.
  - *Safer alternative (chosen in planning):* drag-and-drop shows the same "Upload Error" dialog, and the docs carry a clear "interface-only" warning.
- **Out of scope**
  - Any server-side enforcement (`jupyterlab/labapp.py`, jupyter_server).
  - A per-batch total size limit.
  - An early `Content-Length` check for Open from URL.
  - A factory option on `IFileBrowserFactory` (`packages/filebrowser/src/tokens.ts:131-134`) or a `FileBrowser` widget property.
  - Changing how folder drops handle a failure partway through (see Assumptions).
  - Changing how the Upload button reports errors.
  - Posting anything on the upstream jupyterlab/jupyterlab repository. A person does that later.

## Detailed Requirements

### Functional

1. New setting `maxFileUploadSizeMB` in `@jupyterlab/filebrowser-extension:browser`: type `number`, `minimum: 0`, `default: 0`, title "Maximum upload size". Its description says that `0` means no limit and that the limit is applied only in the interface.
2. When the setting is greater than 0, `FileBrowserModel.upload()` rejects any file whose `size` is strictly greater than the limit (1 MB = 1024 × 1024 bytes). It rejects with an `Error` whose translated message names the file and the limit: `Cannot upload "%1": the file is larger than the %2 MB upload limit.`
3. A file exactly at the limit uploads.
4. The refusal happens before the old-server 15 MB check, the "Large file size warning" prompt, the overwrite prompt, and any request to the server.
5. Upload button: the existing "Upload Error" dialog shows the message. Other files in the same selection still upload. A batch with a refused file does not auto-open anything, which is what already happens for any failed batch.
6. Drag-and-drop: the drop handler shows the "Upload Error" dialog for rejections that are `Error` instances. Only the first error of a drop is shown. Rejections that are plain strings stay console-only: these are user cancellations (declined overwrite, cancelled large-file prompt) and the disposed model. Other files in the same drop still upload.
7. Open from URL: the existing "Upload Error" dialog shows the message and nothing is opened. Files under the limit are uploaded and opened as today.
8. A change in the Settings Editor applies to the next upload without reloading the page.
9. With the default `0`, behaviour is unchanged.

### Technical

- `FileBrowserModel.IOptions` gets `maxFileUploadSize?: number` (bytes). The model gets a `maxFileUploadSize` getter and setter. The subclasses (`TogglableHiddenFileBrowserModel`, `FilterFileBrowserModel`) pass options through `super(options)` (`model.ts:812`, `:865`), so they need no change.
- The `browserSettings` plugin converts MB to bytes and sets `browser.model.maxFileUploadSize` in `onSettingsChanged`. That function already runs on `settings.changed` (`packages/filebrowser-extension/src/index.ts:328-329`).
- No new dependencies and no Python change.

### Non-Functional

- Translatable strings use `this._trans.__()` with `%1`/`%2` placeholders, like the code around them.
- No `any`, no non-null assertions in `src`, no new ESLint warnings, no tsec findings. `showErrorMessage` is not a DOM sink.
- The docs state that this is a soft, interface-only limit.

## Proposed Solution

```
 Upload button ─┐
 Drag-and-drop ─┼──► FileBrowserModel.upload(file)
 Open from URL ─┘        │ 1. allowFileUploads?          (existing)
                         │ 2. size > maxFileUploadSize?  (NEW → throw Error)
                         │ 3. old-server / large prompt  (existing)
                         │ 4. overwrite prompt, _upload  (existing)
                         ▼
 browserSettings plugin ──(maxFileUploadSizeMB × 1024²)──► model.maxFileUploadSize
 DirListing.evtNativeDrop catch ──(Error)──► showErrorMessage('Upload Error')  (NEW)
```

The model holds the limit in bytes. The settings plugin keeps it in step with the setting, as it already does for `filterDirectories` and `useFuzzyFilter` (`packages/filebrowser-extension/src/index.ts:318-323`). The Upload button and Open from URL already show "Upload Error" for any rejection, so they need no change. The drop handler gets one small private helper that shows the same dialog when the rejection is an `Error`.

**Style survey (majority idioms to match):**

- Constructor defaults with `??` (`model.ts:67`).
- Plain getter/setter pairs with a short docstring (`model.ts:415-424`, `:871-878`).
- Gate checks at the top of `upload()` that `throw new Error(this._trans.__(...))` (`model.ts:441-444`).
- MB to bytes inline with `* 1024 * 1024` in the extension (`packages/filebrowser-extension/src/index.ts:1206-1214`).
- Optional options documented in `IOptions` with a one-line "Defaults to …" (`model.ts:800-803`).
- Errors shown with `showErrorMessage(this._trans._p('showErrorMessage', 'Upload Error'), error)` (`upload.ts:62-65`).
- Jest groups named `#member`/`#method()` with `it('should …')` ("Grouping Tests" in `docs/source/developer/contributing.md`).

The issue gives no code sketch, so nothing here departs from one.

<details><summary><b>Implementation Detail</b></summary>

## Implementation Steps

### Phase 1: Galata tests first (they must fail on `main` by assertion)

1. In `galata/test/jupyterlab/filebrowser.test.ts`:
   - Change the import on line 4 to `import { expect, galata, test } from '@jupyterlab/galata';`.
   - Add `import type { IJupyterLabPageFixture } from '@jupyterlab/galata';`, as in `galata/test/jupyterlab/cell-toolbar-metadata-commands.test.ts:4`.
   - Append the tests below after the last `test.describe` (`:120-149`).

   Use these **exact titles**. The case scripts select each test by title with an anchored `--grep`:

   | Title | Settings | AC |
   |---|---|---|
   | `Upload button refuses a file over the maximum upload size` | limit 1 | AC1 |
   | `Upload button still uploads and auto-opens a file under the maximum upload size` | limit 1 | AC2 |
   | `Upload button uploads the files under the maximum upload size when another is refused` | limit 1 | AC3 |
   | `Dropping a file over the maximum upload size shows an error and uploads the others` | limit 1 | AC4 |
   | `Dropping a folder under the maximum upload size uploads the folder and its files` | limit 1 | AC5 |
   | `Open from URL refuses a file over the maximum upload size` | limit 1 | AC6 |
   | `A file over the maximum upload size is refused without the large file warning` | limit 10 | AC7 |
   | `Without a maximum upload size large uploads still ask for confirmation` | default | AC8 |
   | `Maximum upload size set in the Settings Editor applies to the next upload` | default | AC9 |

   Suggested structure. Follow `galata/test/jupyterlab/codemirror.test.ts:24-33` for `test.use({ mockSettings })`, and `galata/test/galata/filebrowser.spec.ts:83-88` for the file chooser:

   ```ts
   const BROWSER_SETTINGS = '@jupyterlab/filebrowser-extension:browser';
   const MB = 1024 * 1024;

   async function chooseFiles(
     page: IJupyterLabPageFixture,
     files: { name: string; mimeType: string; buffer: Buffer }[]
   ): Promise<void> {
     const [fileChooser] = await Promise.all([
       page.waitForEvent('filechooser'),
       page.getByTitle('Upload').click()
     ]);
     await fileChooser.setFiles(files);
   }

   test.describe('Maximum upload size', () => {
     test.use({
       mockSettings: {
         ...galata.DEFAULT_SETTINGS,
         [BROWSER_SETTINGS]: { maxFileUploadSizeMB: 1 }
       }
     });
     test.beforeEach(async ({ page, tmpPath }) => {
       await page.filebrowser.openDirectory(tmpPath);
     });
     // AC1–AC6 tests here
     test.describe('of 10 MB', () => {
       test.use({ mockSettings: { ...galata.DEFAULT_SETTINGS, [BROWSER_SETTINGS]: { maxFileUploadSizeMB: 10 } } });
       // AC7 test
     });
     test.describe('when unset', () => {
       test.use({ mockSettings: galata.DEFAULT_SETTINGS });
       // AC8 and AC9 tests
     });
   });
   ```

   Every test keeps its files inside Galata's `tmpPath`. Galata derives that folder from the test's Playwright output folder (`galata/src/fixtures.ts:359-385`), which ends with the project name. Galata creates the folder before the test and deletes it afterwards. `mockSettings` keeps setting reads and writes in memory for the page (`galata/src/galata.ts:1328-1420`). The tests therefore share no state with each other or with other runs.

   What each test does and asserts. Use web-first assertions only: no `waitForTimeout`, and no instant `count()` checks.

   - **AC1:** Choose `{ name: 'big.bin', mimeType: 'application/octet-stream', buffer: Buffer.alloc(2 * MB) }`. Expect `page.locator('.jp-Dialog', { hasText: 'Upload Error' })` to be visible and to contain `big.bin` and `1 MB`. Then expect `await page.contents.fileExists(`${tmpPath}/big.bin`)` to be `false`. Close the dialog with its "Close" button.
   - **AC2:** Choose `small.txt` (`Buffer.from('hello')`, `text/plain`). Expect `page.activity.getTabLocator('small.txt')` to be visible. Expect the "Upload Error" dialog to have count 0.
   - **AC3:** Choose `[big.bin (2 MB), small.txt]` in one call. Expect the "Upload Error" dialog containing `big.bin` to be visible. Expect `page.locator('.jp-DirListing-item', { hasText: 'small.txt' })` to be visible. Then expect `fileExists(big.bin)` to be `false`.
   - **AC4 / AC5 (drop):** Add a `dropEntries(page, specs)` helper that runs `page.evaluate`. A spec is `{ name, content?: string, size?: number, children?: spec[] }`. In the page:
     - Build a plain entry object for each spec:
       - a file is `{ isFile: true, isDirectory: false, name, file: ok => ok(new File([content ?? new Uint8Array(size)], name)) }`;
       - a folder is `{ isFile: false, isDirectory: true, name, createReader: () => { let read = false; return { readEntries: ok => { const batch = read ? [] : children.map(toEntry); read = true; ok(batch); } }; } }`.
     - Create `new DragEvent('drop', { bubbles: true, cancelable: true })`.
     - `Object.defineProperty(event, 'dataTransfer', { value: { items: specs.map(s => ({ kind: 'file', webkitGetAsEntry: () => toEntry(s) })), files: [] } })`.
     - Dispatch the event on `document.querySelector('#filebrowser .jp-DirListing-content')`.

     A real `DataTransfer` cannot be used here: in Chromium, items added from script return `null` from `webkitGetAsEntry()`. `DirListing` listens for `drop` on that node (`listing.ts:1015`), and the entry guards only read `isFile`/`isDirectory` (`listing.ts:4295-4304`).
     - AC4: drop `big.bin` (size 2 MB) and `small.txt` (content `hello`). Expect the "Upload Error" dialog containing `big.bin` and `1 MB`. Expect the `small.txt` listing item to be visible. Expect `fileExists(big.bin)` to be `false`.
     - AC5: drop the folder `dropped` with `a.txt` and `b.txt`. Expect the `dropped` listing item to be visible. Run `await expect.poll(() => page.contents.fileExists(`${tmpPath}/dropped/a.txt`)).toBe(true)` and the same for `b.txt`. Expect the "Upload Error" dialog to have count 0.
   - **AC6:**
     - Run `await page.route('**/limit-upload-size-fixture/*', route => route.fulfill({ status: 200, contentType: route.request().url().endsWith('.bin') ? 'application/octet-stream' : 'text/plain', body: route.request().url().endsWith('.bin') ? Buffer.alloc(2 * MB) : 'hello' }))`.
     - In `page.evaluate`, run `void window.jupyterapp.commands.execute('filebrowser:open-url', { url: `${location.origin}/limit-upload-size-fixture/big.bin` })`. **Do not await the command** inside `evaluate`. It returns the `showErrorMessage` promise, which only resolves when the dialog is closed (`packages/filebrowser-extension/src/index.ts:1163-1166`).
     - Expect the "Upload Error" dialog containing `big.bin` and `1 MB`, then close the dialog.
     - Expect `page.activity.getTabLocator('big.bin')` to have count 0, and `fileExists(big.bin)` to be `false`.
     - Run the command again for `small.txt`.
     - Expect the `small.txt` tab to be visible, and `expect.poll(fileExists(small.txt)).toBe(true)`.
   - **AC7 (limit 10):** Choose `huge.bin` with `Buffer.alloc(16 * MB)`. Expect the "Upload Error" dialog containing `10 MB` to be visible. While it is visible, expect `page.locator('.jp-Dialog', { hasText: 'Large file size warning' })` to have count 0. Expect `fileExists(huge.bin)` to be `false`.
   - **AC8 (default):**
     - Choose `huge.bin` (16 MB).
     - Expect the dialog "Large file size warning" to be visible, and expect `page.getByText('upload limit')` to have count 0.
     - Click its `Cancel` button. The existing code then shows "Upload Error: Cancelled large file upload" (`upload.ts:61-66`). Expect that dialog to be visible, then close it. This is today's behaviour and does not change.
     - Expect `fileExists(huge.bin)` to be `false`.
   - **AC9 (default):**
     - Run `settingeditor:open` with `{ query: 'File Browser' }`, as in `galata/test/jupyterlab/settings.test.ts:824-828`.
     - Set `const field = page.locator('.jp-SettingsForm').getByLabel('Maximum upload size', { exact: true })` and expect it to be visible.
     - `await field.fill('1')`.
     - Wait until the registry reports `1`: `expect.poll(() => page.evaluate(async () => (await (await window.galata.getPlugin('@jupyterlab/apputils-extension:settings')).get('@jupyterlab/filebrowser-extension:browser', 'maxFileUploadSizeMB')).composite)).toBe(1)`. This follows `galata/test/jupyterlab/menus.test.ts:129-136`.
     - Choose `big.bin` (2 MB). Expect "Upload Error" and `fileExists` to be `false`. Close the dialog.
     - `fill('0')` and poll for `0`.
     - Choose `big.bin` again. Expect `expect.poll(fileExists(big.bin)).toBe(true)`.
     - The file browser stays in the left sidebar while the Settings Editor is open in the main area, so the Upload button stays reachable.
2. If the launch keeps separate commits, commit these Galata tests before the fix (`AGENTS.md` → Tests). If HubLaunch squashes to one commit, record the base-branch failure run (step 19) in the PR description instead.

### Phase 2: Model (`packages/filebrowser/src/model.ts`)

3. Add to `FileBrowserModel.IOptions`, after `allowFileUploads` (`:800-803`):
   ```ts
   /**
    * The largest file size, in bytes, that `upload()` accepts. Defaults to `0`, meaning no limit.
    */
   maxFileUploadSize?: number;
   ```
4. In the constructor, after `:67`: `this._maxFileUploadSize = options.maxFileUploadSize ?? 0;`
5. After the `allowFileUploads` accessor (`:415-424`):
   ```ts
   /**
    * The largest file size (in bytes) that can be uploaded, or `0` for no limit.
    *
    * The limit is checked in the browser only, so it is not a security boundary.
    */
   get maxFileUploadSize(): number {
     return this._maxFileUploadSize;
   }

   set maxFileUploadSize(value: number) {
     this._maxFileUploadSize = value;
   }
   ```
   The last docstring line is the non-obvious "why". It follows the style of `IOptions.root` at `model.ts:773-775`.
6. In `upload()`, directly after the `allowFileUploads` check (`:441-444`):
   ```ts
   if (this._maxFileUploadSize > 0 && file.size > this._maxFileUploadSize) {
     throw new Error(
       this._trans.__(
         'Cannot upload "%1": the file is larger than the %2 MB upload limit.',
         file.name,
         this._maxFileUploadSize / (1024 * 1024)
       )
     );
   }
   ```
   Dividing by 2^20 is exact, so the message shows the MB value as typed in the setting (1, 0.5, 10).
7. Add one sentence to the Notes of the `upload()` docstring (`:434-438`): "Files larger than `maxFileUploadSize` are refused."
8. Add `private _maxFileUploadSize: number;` after `private _allowFileUploads: boolean;` (`:730`).

### Phase 3: Drag-and-drop message (`packages/filebrowser/src/listing.ts`)

9. Add a private method to `DirListing`, next to `evtNativeDrop` (`:2129-2192`):
   ```ts
   /**
    * Report a failed native drop upload. User cancellations reject with a
    * string and stay silent, as they did before.
    */
   private _onNativeDropError(error: unknown): void {
     console.error('Error while uploading files: ', error);
     if (error instanceof Error) {
       void showErrorMessage(
         this._trans._p('showErrorMessage', 'Upload Error'),
         error
       );
     }
   }
   ```
10. Replace both `.catch(err => { console.error('Error while uploading files: ', err); })` blocks (`:2152-2154` and `:2189-2191`) with `.catch(err => this._onNativeDropError(err))`. `showErrorMessage` is already imported (`:8`).

### Phase 4: Setting (`packages/filebrowser-extension`)

11. In `schema/browser.json`, add this between `maxAutoOpenSizeMB` and `allowFileUploads` (`:274-285`):
    ```json
    "maxFileUploadSizeMB": {
      "type": "number",
      "title": "Maximum upload size",
      "description": "Largest file size (MB) that can be uploaded from the file browser. Set to 0 for no limit. The limit is only applied in the user interface.",
      "default": 0,
      "minimum": 0
    },
    ```
    The wording follows `packages/apputils-extension/schema/palette.json:39` and `packages/docmanager-extension/schema/plugin.json:153-158`.
12. In `src/index.ts`, inside `onSettingsChanged` of `browserSettings`, after `browser.model.useFuzzyFilter = useFuzzyFilter;` (`:323`):
    ```ts
    browser.model.maxFileUploadSize =
      (settings.get('maxFileUploadSizeMB').composite as number) * 1024 * 1024;
    ```
    This is the same conversion as `index.ts:1207-1208`. `onSettingsChanged` is connected to `settings.changed` (`:328`), so the limit updates live. Do not add the key to `defaultFileBrowserConfig` (`:284-295`): that loop handles boolean `FileBrowser` properties only.

### Phase 5: Docs (`docs/source/user/files.md`)

13. Insert a new section after the "Disabling File Uploads" `important` block, which ends at `:253`, and before `## Displaying Hidden files` (`:255`):
    - `## Limiting the File Upload Size`, followed by the anchor `(file-upload-size-limit)=`, using the same layout as `:186-188`.
    - One paragraph: the "Maximum upload size" setting (Settings → Settings Editor → File Browser) refuses files larger than the given number of megabytes and shows an "Upload Error" message. This applies to the Upload button, drag-and-drop and Open from URL. `0` (the default) means no limit.
    - A JSON example: `{ "@jupyterlab/filebrowser-extension:browser": { "maxFileUploadSizeMB": 100 } }`.
    - One sentence for administrators: they can set the default for all users with {ref}`overrides.json <overridesjson>` (`docs/source/user/directories.md:202`).
    - An `{important}` block titled **UI-Only Restriction**, worded like `:241-252`. It says:
      - the limit is checked only in the JupyterLab interface;
      - each user can raise or remove it in their own settings, even when an administrator set it in `overrides.json`;
      - files can still be written through the Jupyter Server Contents API or other clients;
      - it is not a security control, and a hard limit must be enforced on the server side.

      Link to the Jupyter Server documentation as `:249-251` does, and do not name a specific server option.

### Phase 6: Jest tests, e2e case files and checks

14. In `packages/filebrowser/test/model.spec.ts`, inside `describe('FileBrowserModel')` (`:98`):
    - Add `describe('#maxFileUploadSize')` with:
      - `it('should default to no limit')`: a new model has `maxFileUploadSize` equal to `0`;
      - `it('should be set from the options')`: `new FileBrowserModel({ manager, maxFileUploadSize: 5 })` has `5`.
    - Under the existing `describe('#upload()')` (`:418`), add:
      - `it('should refuse a file larger than the maximum upload size')`: set `model.maxFileUploadSize = CHUNK_SIZE` (1 MB) and upload a `File` of `CHUNK_SIZE + 1` bytes. Expect `rejects.toThrow(`Cannot upload "${fname}": the file is larger than the 1 MB upload limit.`)`. Then run `await model.refresh()` and expect the item names not to contain `fname`.
      - `it('should upload a file at the maximum upload size')`: a file of exactly `CHUNK_SIZE` bytes resolves with `contents.name === fname`.
      - `it('should refuse a file over the maximum upload size without asking for confirmation')`: set the limit to `LARGE_FILE_SIZE` and use a file of `LARGE_FILE_SIZE + 1` bytes. The upload rejects, and `document.querySelectorAll('.jp-Dialog')` has length 0.
    - Use `UUID.uuid4()` file names, as the surrounding tests do. `model` is recreated in `beforeEach` (`:78-81`), so the limit does not leak into other tests.
15. In `packages/filebrowser/test/listing.spec.ts`, under `describe('#handleEvent()')` (`:114`), add `it('should show an upload error when a dropped file is over the maximum upload size')`:
    - `const dt = new DataTransfer(); dt.setData('file', JSON.stringify({ name: 'big.txt', file: { bits: ['0123456789'] } }));`. The mock is in `packages/testing/src/jest-data-transfer-mock.ts:101-123`.
    - Build a `TestDirListing` as in `:139-142` and set `dirListing.model.maxFileUploadSize = 4`.
    - Call `handleEvent(new DragEvent('drop', { dataTransfer: dt }))`.
    - `await waitForDialog()`. Expect the `.jp-Dialog` text to contain `Upload Error` and `big.txt`, then `await dismissDialog()`.
    - Run `await dirListing.model.refresh()` and expect `getItemTitles(dirListing)` not to contain `big.txt`.
    - Add `waitForDialog` to the existing `@jupyterlab/testing` import block (`:12-17`); `dismissDialog` is already there.
16. Write the plan-local e2e case files under `.hublaunch/e2e/cases/limit-upload-size/` and `chmod +x` the `.sh` files. They call neither `hula` nor `gh`, so no `gh` stub is needed. HubLaunch removes this folder before merging, so nothing here reaches upstream.
    - **`playwright.config.js`** gives each case run its own data. It reuses the repository's Galata config and keeps only the `jupyterlab` project, renamed with the case token. Galata names the `tmpPath` server folder after the test's output folder, which Playwright suffixes with the project name. The server folder, the file names inside it and the Playwright output folder therefore belong to one case run. Two runs of the same case at the same time do not delete each other's folder.
      ```js
      // Galata config for the limit-upload-size cases. The project name carries
      // the case token, so Galata's tmpPath on the server is unique per run.
      const path = require('path');

      const galataDir = path.join(process.env.HULA_E2E_REPO_ROOT, 'galata');
      const base = require(path.join(galataDir, 'playwright.config.js'));
      const project = base.projects.find(p => p.name === 'jupyterlab');

      module.exports = {
        ...base,
        testDir: galataDir,
        outputDir: process.env.LIMIT_UPLOAD_SIZE_OUTPUT,
        reporter: [['line']],
        retries: 0,
        projects: [
          { ...project, name: `jupyterlab-${process.env.LIMIT_UPLOAD_SIZE_TOKEN}` }
        ]
      };
      ```
      `testDir` must be set: the `testMatch` globs of the `jupyterlab` project are relative to it, and it would otherwise default to this folder. If `project` is not found, no test matches and Playwright exits non-zero, so the case fails.
    - **`run-galata.sh "<exact title>" ACn`:**
      ```bash
      #!/usr/bin/env bash
      set -uo pipefail
      title="$1"; ac="$2"
      root="${HULA_E2E_REPO_ROOT:?HULA_E2E_REPO_ROOT is not set}"
      token="${HULA_E2E_CASE_TOKEN:-${HULA_E2E_RUN_ID:-local}-${HULA_E2E_CASE_INDEX:-0}-$$}"
      token="$(printf '%s' "$token" | tr -c 'A-Za-z0-9-' '-')"
      work="$(mktemp -d "${TMPDIR:-/tmp}/limit-upload-size-$token.XXXXXX")"
      trap 'rm -rf "$work"' EXIT
      export LIMIT_UPLOAD_SIZE_TOKEN="$token"
      export LIMIT_UPLOAD_SIZE_OUTPUT="$work/test-results"
      export PATH="$root/venv/bin:$PATH"
      export TARGET_URL="${HULA_E2E_BASE_URL:-http://localhost:8888}"
      if [ -z "${PLAYWRIGHT_BROWSERS_PATH:-}" ]; then
        real_home="$(getent passwd "$(id -u)" | cut -d: -f6)"
        if [ -d "$real_home/.cache/ms-playwright" ]; then
          export PLAYWRIGHT_BROWSERS_PATH="$real_home/.cache/ms-playwright"
        fi
      fi
      pattern="$(printf '%s' "$title" | sed 's/[][\\.^$*+?(){}|]/\\&/g')\$"
      cd "$root/galata" || exit 1
      out="$(jlpm test --config "$root/.hublaunch/e2e/cases/limit-upload-size/playwright.config.js" \
        --reporter=line --retries=0 test/jupyterlab/filebrowser.test.ts --grep "$pattern" 2>&1)"
      status=$?
      printf '%s\n' "$out" | tail -n 40
      passed="$(printf '%s\n' "$out" | sed -n 's/^ *\([0-9][0-9]*\) passed.*/\1/p' | tail -n 1)"
      if [ "$status" -ne 0 ] || [ -z "$passed" ] || [ "$passed" -lt 1 ] \
        || printf '%s\n' "$out" | grep -Eq '^ *[0-9]+ (failed|flaky)'; then
        echo "$ac FAIL status=$status passed=${passed:-0} token=$token"
        exit 1
      fi
      echo "$ac OK $passed passed token=$token"
      ```
      - The token comes from `$HULA_E2E_CASE_TOKEN`. The fallback, built from the run id, the case index and the process id, is only for runs outside the harness.
      - The output folder is a fresh temporary folder, removed by the `trap`. Concurrent runs therefore never clean or overwrite each other's Playwright output, and no HTML report is written into `galata/`.
      - The `PLAYWRIGHT_BROWSERS_PATH` fallback is needed because the harness and the self-check use a throwaway `HOME`, and Playwright looks for browsers under `$HOME/.cache/ms-playwright`.
      - Playwright exits non-zero when `--grep` matches no test, so a renamed test fails the case instead of passing on nothing.
    - **`1.sh` … `9.sh`:** each is one line after the shebang:
      `exec bash "${HULA_E2E_REPO_ROOT:?}/.hublaunch/e2e/cases/limit-upload-size/run-galata.sh" "<exact title from the table in step 1>" AC<n>`.
17. Rebuild and run the checks:
    - `jlpm build:test && jlpm test` in `packages/filebrowser`.
    - `jlpm build` at the repository root, before Galata.
    - `jlpm eslint:base --config eslint.config.typecheck.mjs` on the changed `.ts` files.
    - `jlpm tsec`.
    - `pre-commit run --all-files`, or the installed hooks.
18. Run each case script the way the harness does, with the Galata server (`jlpm start` in `galata`) listening on `:8888`:
    - Run every script **twice in a row** on the branch. Both runs must pass:
      ```bash
      env -i PATH="$PATH" HOME="$(mktemp -d)" LANG=C HULA_E2E_REPO_ROOT="$PWD" \
        HULA_E2E_RUN_ID=selfcheck-1 HULA_E2E_CASE_TOKEN=selfcheck-<n>-a \
        bash .hublaunch/e2e/cases/limit-upload-size/<n>.sh "" "" <n>
      ```
    - Check that the cases are parallel-safe. Start `2.sh` twice at the same time with the tokens `par-a` and `par-b`, plus `5.sh` and `6.sh` with their own tokens. All four must pass.
    - While one of those runs is going, `curl -s "$TARGET_URL/api/contents"` must list a folder whose name ends in `-jupyterlab-par-a`. The Galata server has no token (`jupyterlab/galata/__init__.py:46`). This proves that the server folder carries the token. If it does not, change the plan-local config so that it does before going on, and say what changed in the PR description.
19. Run the same tests once against the base behaviour:
    - Create a throwaway worktree with `git worktree add ../jl-base main`.
    - Copy the new Galata tests into it, build it, and serve it on `:8888` in place of the branch build.
    - AC1, AC3, AC4, AC6, AC7 and AC9 must fail there on an assertion: the file uploads, no dialog appears, or the field is missing. AC2, AC5 and AC8 are regression guards that pass on both.
    - Record the result in the PR description. If the base build cannot be served in the sandbox, say that instead. Never revert the fix on the branch to watch a case fail.
    - Remove the worktree afterwards.

### Phase 7: Pull request (on the fork `thabungm/jupyterlab` only)

20. Follow `.github/pull_request_template.md` and `AGENTS.md` → Pull Requests:
    - **Title:** "Add a setting to limit the file upload size".
    - **Label:** `enhancement`.
    - **References:** link #5413 and say that no other PR exists for it. PR #4224 added chunked uploads, not a limit.
    - **Code changes:**
      - a new `maxFileUploadSize` model option and property;
      - the check comes before all prompts;
      - drops now show "Upload Error" for `Error` rejections, so server errors on drop are shown too, as the Upload button already does;
      - the limit is UI-only.
    - **User-facing changes:** the new setting and the dialog, with before/after screenshots of the Settings Editor field and the error dialog.
    - **Backwards-incompatible changes:** None.
    - **AI usage:** name the model and its effort level. Keep the PR a draft if no human reviewed and ran it, or if the screenshots cannot be attached.
21. Do not comment on or open anything in upstream jupyterlab/jupyterlab.

## Technical Considerations

- **Dependencies / config:** none new. The extension build picks up the schema change.
- **Security:** this is not a security boundary. It works like `allowFileUploads`, and the docs say so explicitly. Uploads are sent in 1 MB chunks (`model.ts:37`, `:583-618`), so a proxy's per-request body limit does not cap the total file size. The docs therefore name no specific server option.
- **Behaviour change on drop:** errors that are `Error` instances, such as a server `ResponseError` and the new size refusal, now show one "Upload Error" dialog per drop. Before, they were only logged. String cancellations stay silent, so declining an overwrite on drop does not start showing a dialog.
- **Folder drops:** children upload one after another (`listing.ts:2166-2169`). A refused file stops the remaining children of that folder, as a declined overwrite already does. Folders already created stay. This does not change.
- **Open from URL:** the file is downloaded first and then refused by the model check (`packages/filebrowser-extension/src/index.ts:1138-1159`). There is no early `Content-Length` check.
- **Scope:** the settings plugin configures only the default file browser, as with `allowFileUploads`. File browsers created by other extensions stay unlimited unless they set the property.
- **E2E isolation:** the e2e cases share only the running server. Each case's files live in a server folder named after its case token (step 16). Settings, workspace state and routed URLs are mocked per page by Galata, so no case changes what another case sees.
- **Repo drift:** the checkout is the snapshot commit `88e8203f85997960fa3f6f0a20b7eb7e6921bf49` plus one commit that only adds plan files, so no source drift. An earlier draft of this plan, `.hublaunch/plans/2026-12-25-10-46-limit-file-upload-size.md`, is in the checkout. This file replaces it; ignore the draft.

## Testing Strategy

- **Unit (Jest, `packages/filebrowser/test/`):**
  - model: default value, constructor option, refusal message with no file created, upload allowed at exactly the limit, no large-file prompt when refused;
  - listing: dropping an over-limit file shows "Upload Error" and creates no file.
- **Integration (Galata, `galata/test/jupyterlab/filebrowser.test.ts`):** nine browser tests against the real server, one for each of AC1–AC9. The sandbox e2e command runs them all. The plan-local scripts run each one by title, isolated by the case token, and credit its AC.
- **Manual:** the End-to-End Test Cases below. A person reads the new docs section (AC10) and takes the before/after screenshots for the PR.

## Documentation Updates

- `docs/source/user/files.md`: new "Limiting the File Upload Size" section (Phase 5).
- Schema title and description, which the Settings Editor shows.
- No changelog edit: the changelog is generated from PR titles.

## Acceptance Criteria

- AC1: With a maximum upload size set, a file larger than it chosen with the Upload button is refused with an 'Upload Error' message that names the file and the limit, and no file is created.
- AC2: With a maximum upload size set, a file at or under it still uploads with the Upload button and a single uploaded text file still auto-opens.
- AC3: When several files are chosen together with the Upload button, the over-limit file is refused and the files under the limit still upload.
- AC4: With a maximum upload size set, dropping a file larger than it on the file browser shows the same 'Upload Error' message and creates no file, while a smaller file dropped with it still uploads.
- AC5: With a maximum upload size set, dropping a folder whose files are all under the limit still uploads the folder and its files.
- AC6: With a maximum upload size set, Open from URL refuses a file larger than it with an 'Upload Error' message and opens nothing, while a file under the limit is still uploaded and opened.
- AC7: A file over the limit is refused straight away, without first showing the 'Large file size warning' question.
- AC8: With no limit set (the default, 0), uploads behave as today: a file over 15 MB still shows the 'Large file size warning' question.
- AC9: The 'Maximum upload size' field appears in the Settings Editor under File Browser, and a change there applies to the next upload without reloading the page.
- AC10: The user documentation has a "Limiting the File Upload Size" section, right after "Disabling File Uploads", with a settings example and a pointer to `overrides.json`. It states plainly that the limit is applied only in the JupyterLab interface, that users can raise their own value, and that it is not a hard or server-side limit.

## Assumptions

- **Setting:** `maxFileUploadSizeMB` in `@jupyterlab/filebrowser-extension:browser`. It is a number in MB, where 1 MB = 1024 × 1024 bytes, as for `maxAutoOpenSizeMB` and `LARGE_FILE_SIZE`. It has `minimum: 0` and default `0`, meaning no limit. Fractional values are allowed.
- **No server-side change:** nothing changes in Python or `jupyterlab/labapp.py`. The limit is documented as a soft, interface-only limit, like `allowFileUploads`.
- **API:** a model option `maxFileUploadSize` (bytes), plus a getter and setter. There is no factory option and no `FileBrowser` property, to keep the API change small.
- **Check order:** the check comes right after the `allowFileUploads` check, before the old-server check and both prompts. `file.size > limit` is refused, and a file exactly at the limit is allowed. The limit is per file, not per batch.
- **Message:** `Cannot upload "%1": the file is larger than the %2 MB upload limit.` It names the file and the limit, as required. It leaves out the file's own size to avoid rounding confusion, such as "1 MB is larger than 1 MB". This is narrower than the example wording from planning, which also showed the size.
- **Drop dialog:** the drop handler shows the dialog for any `Error` rejection. This is the narrowest clean test, because every existing cancellation path rejects with a string (`model.ts:464`, `:472`, `:494`, `:630`). An exported error class would grow the public API. As a side effect, server errors on drop are now shown too, which matches the Upload button.
- **Batches:** in a chosen or dropped batch, the files under the limit still upload, because their per-file uploads have already started. Only the first error is shown, and a failed batch does not auto-open, as today.
- **Folder drops:** the existing order and the "stop at the first failure" behaviour stay.
- **Open from URL:** the size is checked after the download, through the same model check.
- **Which browsers:** only the default file browser gets the limit, because that is what the settings plugin configures.
- **Galata test titles:** they are plain upstream titles, with no `(limit-upload-size ACn)` label, because HubLaunch labels would look like noise to jupyterlab maintainers. The plan-local `cli` scripts run each test by its exact title and print the AC id as evidence.
- **Case isolation:** each case owns its data through `$HULA_E2E_CASE_TOKEN`. A plan-local Playwright config renames the project to `jupyterlab-<token>`, which puts the token into Galata's `tmpPath` server folder. Each run also writes its Playwright output to its own temporary folder. This needs no change to upstream tests, and step 18 proves it by running cases concurrently. Every runnable case is therefore marked `parallelSafe`.
- **Simulated drops:** Galata simulates drag-and-drop by dispatching a `drop` event whose `dataTransfer.items` returns minimal entry objects. The real listing, model and server code runs. AC4 includes an under-limit control file, which proves that the simulated drop really uploads.
- **Open from URL in Galata:** it uses a same-origin URL served by `page.route`, so there is no network or CORS dependency.
- **Docs check:** a person checks the docs criterion (AC10), because what matters is the wording. A script that only greps the text would prove nothing.
- **Pull request:** the PR goes to the fork only, labelled `enhancement`, with before/after screenshots. It stays a draft if the screenshots cannot be attached or no human reviewed it.

## Commit message

```
Add a setting to limit the file upload size

Add a "Maximum upload size" setting (maxFileUploadSizeMB) to the file
browser. When it is set, the file browser model refuses larger files
before any prompt or request, so the Upload button, drag-and-drop and
Open from URL all show an "Upload Error" message. Drops now show that
dialog for errors instead of only logging them. The limit is applied in
the interface only, which the user documentation explains.
```

</details>

## End-to-End Test Cases

Each runnable case runs one Galata test, by its exact title, from `galata/test/jupyterlab/filebrowser.test.ts`. The test runs against the real JupyterLab at `http://localhost:8888` in headless Chromium.

- The script `.hublaunch/e2e/cases/limit-upload-size/<n>.sh` calls the plan-local helper `.hublaunch/e2e/cases/limit-upload-size/run-galata.sh "<exact title>" ACn`.
- The helper puts `$HULA_E2E_REPO_ROOT/venv/bin` first on `PATH` and runs `jlpm test` in `galata` with the plan-local `playwright.config.js`, `--reporter=line`, `--retries=0`, the test file and an anchored `--grep "<escaped exact title>"`.
- That config's only project is `jupyterlab-$HULA_E2E_CASE_TOKEN`. Galata's `tmpPath` server folder, which holds every file the test creates, is named after it. The helper writes the Playwright output to a temporary folder that it removes on exit. A case run therefore owns all its data and can run alongside any other case, including another run of itself.
- The helper exits non-zero if Playwright fails or does not report `N passed` with N ≥ 1. Otherwise it prints `ACn OK <N> passed token=<token>`.

```json
{
  "version": 1,
  "cases": [
    {
      "index": 1,
      "item": "Galata test 'Upload button refuses a file over the maximum upload size': with maxFileUploadSizeMB 1, choose a 2 MB file (big.bin) through the Upload button's file chooser",
      "driver": "cli",
      "script": ".hublaunch/e2e/cases/limit-upload-size/1.sh",
      "expectRegex": "^AC1 OK [1-9][0-9]* passed",
      "expected": "An 'Upload Error' dialog appears whose text names big.bin and '1 MB', and big.bin never appears in the listing of tmpPath. Fails if big.bin is uploaded, or if no dialog is shown.",
      "needsRealClaude": false,
      "parallelSafe": true,
      "criterion": "AC1",
      "setup": "test.use mockSettings '@jupyterlab/filebrowser-extension:browser': { maxFileUploadSizeMB: 1 }; page.filebrowser.openDirectory(tmpPath); fileChooser.setFiles({ name: 'big.bin', mimeType: 'application/octet-stream', buffer: Buffer.alloc(2 * 1024 * 1024) }); assert via page.contents.fileExists(`${tmpPath}/big.bin`) === false after the dialog is visible. Isolation: run-galata.sh runs it with the plan-local Playwright config whose only project is jupyterlab-$HULA_E2E_CASE_TOKEN, so the tmpPath server folder and the Playwright output folder belong to this case run alone."
    },
    {
      "index": 2,
      "item": "Galata test 'Upload button still uploads and auto-opens a file under the maximum upload size': with maxFileUploadSizeMB 1, choose small.txt (a few bytes)",
      "driver": "cli",
      "script": ".hublaunch/e2e/cases/limit-upload-size/2.sh",
      "expectRegex": "^AC2 OK [1-9][0-9]* passed",
      "expected": "small.txt appears in the listing and a 'small.txt' tab becomes active (auto-open after upload still works), with no 'Upload Error' dialog. Fails if a file under the limit is refused or if the auto-open stops working.",
      "needsRealClaude": false,
      "parallelSafe": true,
      "criterion": "AC2",
      "setup": "mockSettings { maxFileUploadSizeMB: 1 } (autoOpenUploads keeps its default true); openDirectory(tmpPath); fileChooser.setFiles({ name: 'small.txt', mimeType: 'text/plain', buffer: Buffer.from('hello') }); expect tab 'small.txt' toBeVisible. Isolation: run-galata.sh runs it with the plan-local Playwright config whose only project is jupyterlab-$HULA_E2E_CASE_TOKEN, so the tmpPath server folder and the Playwright output folder belong to this case run alone."
    },
    {
      "index": 3,
      "item": "Galata test 'Upload button uploads the files under the maximum upload size when another is refused': choose big.bin (2 MB) and small.txt together with maxFileUploadSizeMB 1",
      "driver": "cli",
      "script": ".hublaunch/e2e/cases/limit-upload-size/3.sh",
      "expectRegex": "^AC3 OK [1-9][0-9]* passed",
      "expected": "An 'Upload Error' dialog names big.bin; small.txt appears in the listing; big.bin does not exist on the server. Fails if the refusal blocks the small file, or if big.bin is uploaded.",
      "needsRealClaude": false,
      "parallelSafe": true,
      "criterion": "AC3",
      "setup": "mockSettings { maxFileUploadSizeMB: 1 }; openDirectory(tmpPath); fileChooser.setFiles([big.bin 2 MB buffer, small.txt 'hello']); expect listing item 'small.txt' toBeVisible; page.contents.fileExists for big.bin is false. Isolation: run-galata.sh runs it with the plan-local Playwright config whose only project is jupyterlab-$HULA_E2E_CASE_TOKEN, so the tmpPath server folder and the Playwright output folder belong to this case run alone."
    },
    {
      "index": 4,
      "item": "Galata test 'Dropping a file over the maximum upload size shows an error and uploads the others': dispatch a native drop on the listing with big.bin (2 MB) and small.txt",
      "driver": "cli",
      "script": ".hublaunch/e2e/cases/limit-upload-size/4.sh",
      "expectRegex": "^AC4 OK [1-9][0-9]* passed",
      "expected": "An 'Upload Error' dialog names big.bin and the 1 MB limit, small.txt appears in the listing (proving the simulated drop uploads), and big.bin does not exist. Fails if the drop refusal is silent (console only), if big.bin is uploaded, or if small.txt is not uploaded.",
      "needsRealClaude": false,
      "parallelSafe": true,
      "criterion": "AC4",
      "setup": "mockSettings { maxFileUploadSizeMB: 1 }; openDirectory(tmpPath); in page.evaluate build File objects and a drop DragEvent whose dataTransfer.items[i].webkitGetAsEntry() returns { isFile: true, isDirectory: false, name, file: cb => cb(fileObj) }, dispatched on '.jp-DirListing-content'. Isolation: run-galata.sh runs it with the plan-local Playwright config whose only project is jupyterlab-$HULA_E2E_CASE_TOKEN, so the tmpPath server folder and the Playwright output folder belong to this case run alone."
    },
    {
      "index": 5,
      "item": "Galata test 'Dropping a folder under the maximum upload size uploads the folder and its files': with maxFileUploadSizeMB 1, drop a folder entry 'dropped' containing a.txt and b.txt",
      "driver": "cli",
      "script": ".hublaunch/e2e/cases/limit-upload-size/5.sh",
      "expectRegex": "^AC5 OK [1-9][0-9]* passed",
      "expected": "Folder 'dropped' appears in the listing, and both dropped/a.txt and dropped/b.txt exist on the server; no 'Upload Error' dialog. Fails if the limit breaks folder drops or refuses files under the limit.",
      "needsRealClaude": false,
      "parallelSafe": true,
      "criterion": "AC5",
      "setup": "mockSettings { maxFileUploadSizeMB: 1 }; openDirectory(tmpPath); drop event whose item entry is { isDirectory: true, isFile: false, name: 'dropped', createReader: () => ({ readEntries(ok) { ok(first call ? [fileEntryA, fileEntryB] : []) } }) }; check page.contents.fileExists for both files. Isolation: run-galata.sh runs it with the plan-local Playwright config whose only project is jupyterlab-$HULA_E2E_CASE_TOKEN, so the tmpPath server folder and the Playwright output folder belong to this case run alone."
    },
    {
      "index": 6,
      "item": "Galata test 'Open from URL refuses a file over the maximum upload size': with maxFileUploadSizeMB 1, run filebrowser:open-url on same-origin URLs served by page.route: big.bin (2 MB), then small.txt",
      "driver": "cli",
      "script": ".hublaunch/e2e/cases/limit-upload-size/6.sh",
      "expectRegex": "^AC6 OK [1-9][0-9]* passed",
      "expected": "For big.bin an 'Upload Error' dialog names the file and limit, no big.bin tab opens and big.bin does not exist; for small.txt the file is created and a 'small.txt' tab opens. Fails if Open from URL bypasses the limit, or if the limit breaks Open from URL for small files.",
      "needsRealClaude": false,
      "parallelSafe": true,
      "criterion": "AC6",
      "setup": "mockSettings { maxFileUploadSizeMB: 1 }; openDirectory(tmpPath); page.route('**/limit-upload-size-fixture/*', route => route.fulfill({ status: 200, contentType: 'application/octet-stream' or 'text/plain', body })); window.jupyterapp.commands.execute('filebrowser:open-url', { url: `${baseURL}/limit-upload-size-fixture/big.bin` }). Isolation: run-galata.sh runs it with the plan-local Playwright config whose only project is jupyterlab-$HULA_E2E_CASE_TOKEN, so the tmpPath server folder and the Playwright output folder belong to this case run alone; page.route is scoped to this test's page."
    },
    {
      "index": 7,
      "item": "Galata test 'A file over the maximum upload size is refused without the large file warning': with maxFileUploadSizeMB 10, choose a 16 MB file with the Upload button",
      "driver": "cli",
      "script": ".hublaunch/e2e/cases/limit-upload-size/7.sh",
      "expectRegex": "^AC7 OK [1-9][0-9]* passed",
      "expected": "The 'Upload Error' dialog naming the 10 MB limit appears, the 'Large file size warning' dialog never appears (toHaveCount(0) on it while the error dialog is visible), and the file does not exist. Fails if users are first asked to confirm a large upload that is then refused, or if the file uploads.",
      "needsRealClaude": false,
      "parallelSafe": true,
      "criterion": "AC7",
      "setup": "mockSettings { maxFileUploadSizeMB: 10 }; openDirectory(tmpPath); fileChooser.setFiles({ name: 'huge.bin', buffer: Buffer.alloc(16 * 1024 * 1024) }). Isolation: run-galata.sh runs it with the plan-local Playwright config whose only project is jupyterlab-$HULA_E2E_CASE_TOKEN, so the tmpPath server folder and the Playwright output folder belong to this case run alone."
    },
    {
      "index": 8,
      "item": "Galata test 'Without a maximum upload size large uploads still ask for confirmation': default settings, choose a 16 MB file with the Upload button, then Cancel",
      "driver": "cli",
      "script": ".hublaunch/e2e/cases/limit-upload-size/8.sh",
      "expectRegex": "^AC8 OK [1-9][0-9]* passed",
      "expected": "The 'Large file size warning' dialog appears exactly as today and no size-limit message is shown; after Cancel the file does not exist. Fails if the default (0 = no limit) refuses files or skips the existing warning.",
      "needsRealClaude": false,
      "parallelSafe": true,
      "criterion": "AC8",
      "setup": "default galata.DEFAULT_SETTINGS (no maxFileUploadSizeMB); openDirectory(tmpPath); fileChooser.setFiles(16 MB buffer); expect dialog 'Large file size warning' toBeVisible; click 'Cancel'. Isolation: run-galata.sh runs it with the plan-local Playwright config whose only project is jupyterlab-$HULA_E2E_CASE_TOKEN, so the tmpPath server folder and the Playwright output folder belong to this case run alone."
    },
    {
      "index": 9,
      "item": "Galata test 'Maximum upload size set in the Settings Editor applies to the next upload': open the Settings Editor on File Browser, set the maximum upload size field to 1, upload a 2 MB file, then set it back to 0 and upload the same file",
      "driver": "cli",
      "script": ".hublaunch/e2e/cases/limit-upload-size/9.sh",
      "expectRegex": "^AC9 OK [1-9][0-9]* passed",
      "expected": "The field is visible in the File Browser settings form; with 1 the 2 MB upload shows the 'Upload Error' and the file does not exist; after setting 0 (no reload) the same upload succeeds and the file exists. Fails if the setting is missing from the editor, needs a page reload to apply, or 0 still blocks.",
      "needsRealClaude": false,
      "parallelSafe": true,
      "criterion": "AC9",
      "setup": "commands.execute('settingeditor:open', { query: 'File Browser' }) as in galata/test/jupyterlab/settings.test.ts:824-832; fill the number input by its label; switch back to the file browser in tmpPath and use the Upload button file chooser. Isolation: run-galata.sh runs it with the plan-local Playwright config whose only project is jupyterlab-$HULA_E2E_CASE_TOKEN, so the tmpPath server folder and the Playwright output folder belong to this case run alone; Galata's mockSettings keeps the saved setting in memory for this page, so it never reaches the shared server's user settings."
    },
    {
      "index": 10,
      "item": "Read the new 'Limiting the File Upload Size' section in docs/source/user/files.md (rendered docs or the PR diff)",
      "driver": "not-testable",
      "expected": "The section sits right after 'Disabling File Uploads', shows the maxFileUploadSizeMB settings example and the overrides.json pointer, and its 'UI-Only Restriction' note says plainly that the limit is checked only in the JupyterLab interface, that users can raise their own value, and that it is not a hard or server-side limit. Fails if the section is missing, or if it reads as if the limit were enforced by the server.",
      "needsRealClaude": false,
      "criterion": "AC10",
      "reason": "Whether the wording warns admins clearly enough is a judgement a person must make by reading it; a script that greps the Markdown would only prove the words exist, not that the warning is clear."
    }
  ]
}
```
