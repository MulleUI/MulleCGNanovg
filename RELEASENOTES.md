## 0.2.0







feature: add path clipping, gradient LUTs and emoji font selection

* mvgClipPath / mvgResetClipPath clip subsequent drawing to the current path
* mvgLinearGradientLUT and nvgCreateGradientLUT add multi-stop linear gradients sampled from a 1D LUT image
* mvgSetEmojiFontId assigns a dedicated emoji fallback font
* nvgPush / nvgPop save the current frame and begin a clean one for another render target



* Streamline the "Add" section to document `mulle-sde add` and `clib install` usage, dropping the verbose FetchContent/CMake example
* Point mulle-sde links to the dedicated documentation site
* Add the MulleUI banner to the top of the README



* new asset/howto/BRAIN.md and TOC.md index the coder, debugger, and verifier howtos
* one-line summaries added to each howto landing page (coder, debugger, verifier)
* makes the NanoVG bridge documentation discoverable by role


feature: add color emoji font from memory support

feature: add multi-stop gradients and path clipping to NanoVG backend

* multi-stop linear fill and stroke gradients, baked into cached 1D LUT textures
* arbitrary-shape path clipping via clip/resetClip
* framebuffer layer rendering now saves and restores the caller's render state with push/pop


### 0.1.1






* Note that `mvgAddCGPath` is exported as a global via ``MULLE_CG_NANOVG_GLOBAL``
* Note that all functions in `CGContext+DrawingConveniences.h` are exported as globals via ``MULLE_CG_NANOVG_GLOBAL``


* add `add_subdirectory()` support so an external project can embed this library and inherit its staged headers, include directories and link dependencies
* `find_package()` config now resolves dependencies by name and re-exports them as imported targets, so consumers no longer have to name every dependency themselves
* add a force-link (whole-archive) wrapper so libraries with atinit/atexit constructors are fully linked into consumers
* Windows executables embed a UTF-8 activeCodePage manifest so argv and the environment arrive as UTF-8

## 0.1.0




* **BREAKING** `CGContextBase +createPathContext` renamed to `+pathContext`
* add internal CGColor`<->`NVGcolor zero-cost conversion header
* add standard BSD license headers to all project sources
