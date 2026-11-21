## v1.3.0

* **Worker capture of a single frame now replays.** In stateful mode (`recordMode: 2`) a canvas
  context the recorder never saw created (an `OffscreenCanvas` in a worker) is now tracked when it is
  first used, so its `configure` call is included and the recording no longer fails with
  "getCurrentTexture: context is not configured".

* **Recorder messages no longer reach the app's worker handlers.** Recorder download and control
  messages are now hidden from the page's worker `message` listeners and `onmessage`, and messages
  sent to a worker for the recorder are hidden from the worker's own handlers. Terminated workers no
  longer receive forwarded recorder messages, and `removeEventListener` on a wrapped worker works.

* **Worker recordings started by the WebGPU Inspector use the chosen export name.**

* **Fixed script-tag auto-start in module scripts.** `<script id="__webgpu_recorder" type="module" ...>`
  no longer throws a `ReferenceError` before recording starts.

* **Iframes record with the same options as the page.** Auto-started child frames now receive the
  full option set (`recordMode`, `recordFrame`, `continuous`, `output`, ...) and the original frame
  count, instead of only `frames` (reduced by one), `export`, and `download`.

* **Docs:** multiple `recordFrame` indices produce one merged recording, not separate
  `${export}_N.html` files; the worker section and `test/worker.html` now describe the actual
  `webgpu_record_download` / `webgpu_record_download_binary` messages and the `Worker` wrapper.

## v1.2.4

* **The recorder fully detaches when a recording finishes.** Previously the recorder stayed attached
  to WebGPU after a recording completed: every wrapped GPU method kept paying for an argument copy and
  the pre/post-call hooks (which only early-returned), and the patched `requestAnimationFrame`,
  `document.createElement`, and per-canvas `getContext` kept firing — so the page still carried
  per-call overhead. Now, once the recording data has been generated, streamed to any connected viewer,
  and downloaded, the recorder restores all of the native WebGPU prototype methods and the globals it
  patched, leaving zero further overhead on the page. In continuous / multi-frame stateful recording
  modes the recorder stays attached between captures as before, detaching only after the final capture.

* **Page overlay updates.** The overlay no longer leaves a red "idle" dot once recording is done — it
  is removed entirely when the recorder detaches. While the recording data is being generated,
  streamed, and downloaded, the overlay shows a spinning busy indicator labelled
  "Generating recording data…".
