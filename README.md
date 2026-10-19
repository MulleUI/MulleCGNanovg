# MulleCGNanovg

#### Part of [MulleUI](https://github.com/MulleUI) — UIKit-shaped modular GUI libraries for mulle-objc.

MulleCGNanovg is the nanovg rendering backend for MulleCG. It implements the
`CGFunctionTable` and `CGFontFunctionTable` by dispatching all drawing and text
operations to nanovg. This is the default backend used by MulleUI.

The actual OpenGL (or other GPU API) binding is not here — that lives in a
separate library like MulleCGNanovgGL.



| Release Version                                       | Release Notes  | AI Documentation
|-------------------------------------------------------|----------------|---------------
| ![Mulle kybernetiK tag](https://img.shields.io/github/tag/MulleUI/MulleCGNanovg.svg) [![Build Status](https://github.com/MulleUI/MulleCGNanovg/workflows/CI/badge.svg)](//github.com/MulleUI/MulleCGNanovg/actions) | [RELEASENOTES](RELEASENOTES.md) | [DeepWiki for MulleCGNanovg](https://deepwiki.com/MulleUI/MulleCGNanovg)




## Documentation & Guides

* [API Summary](asset/dox/api/toc)
* [Coder Guide](asset/howto/coder/mulle-cg-nanovg)
* [Debugger Guide](asset/howto/debugger/mulle-cg-nanovg)
* [Verifier Guide](asset/howto/verifier/mulle-cg-nanovg)




### You are here

![Overview](overview.dot.svg)





## Add





### Add MulleCGNanovg as a cmake subproject

In your code include its header:

``` c
#include <MulleCGNanovg/MulleCGNanovg.h>
```

Add MulleCGNanovg and its dependencies to your `CMakeLists.txt` with
[FetchContent](https://cmake.org/cmake/help/latest/module/FetchContent.html):

``` cmake
include( FetchContent)

include_directories( SYSTEM "${CMAKE_BINARY_DIR}/include")

set( MULLECG_TAG "master" CACHE STRING "branch or tag to fetch MulleCG from")

FetchContent_Declare( MULLECG
   GIT_REPOSITORY https://github.com/MulleUI/MulleCG.git
   GIT_TAG        "${MULLECG_TAG}")
FetchContent_MakeAvailable( MULLECG)

set( MULLE__FREETYPE_TAG "master" CACHE STRING "branch or tag to fetch mulle-freetype from")

FetchContent_Declare( MULLE__FREETYPE
   GIT_REPOSITORY https://github.com/MulleUI/mulle-freetype.git
   GIT_TAG        "${MULLE__FREETYPE_TAG}")
FetchContent_MakeAvailable( MULLE__FREETYPE)

set( MULLE__OBJC__TOOLS_TAG "master" CACHE STRING "branch or tag to fetch mulle-objc-tools from")

FetchContent_Declare( MULLE__OBJC__TOOLS
   GIT_REPOSITORY https://github.com/mulle-objc/mulle-objc-tools.git
   GIT_TAG        "${MULLE__OBJC__TOOLS_TAG}")
FetchContent_MakeAvailable( MULLE__OBJC__TOOLS)

set( MULLECGNANOVG_TAG "master" CACHE STRING "branch or tag to fetch MulleCGNanovg from")

FetchContent_Declare( MULLECGNANOVG
   GIT_REPOSITORY https://github.com/MulleUI/MulleCGNanovg.git
   GIT_TAG        "${MULLECGNANOVG_TAG}")
FetchContent_MakeAvailable( MULLECGNANOVG)

target_link_libraries( ${PROJECT_NAME} PUBLIC MulleCGNanovg)
```

Or add to your mulle-sde project with:

``` sh
mulle-sde add github:MulleUI/MulleCGNanovg
```

## Install

Use [mulle-sde](//github.com/mulle-sde) to build and install MulleCGNanovg and all dependencies:

``` sh
mulle-sde install --prefix /usr/local \
   https://github.com/MulleUI/MulleCGNanovg/archive/latest.tar.gz
```

### Manual Installation

Install the requirements:

| Requirements                                 | Description
|----------------------------------------------|-----------------------
| [MulleCG](https://github.com/MulleUI/MulleCG)             | Part of [MulleUI](https://github.com/MulleUI) — UIKit-shaped modular GUI libraries for mulle-objc.
| [mulle-freetype](https://github.com/MulleUI/mulle-freetype)             | Part of [MulleUI](https://github.com/MulleUI) — UIKit-shaped modular GUI libraries for mulle-objc.
| [mulle-objc-tools](https://github.com/mulle-objc/mulle-objc-tools)             | 📒 Lists mulle-objc runtime information contained in executables.

Download the latest [tar](https://github.com/MulleUI/MulleCGNanovg/archive/refs/tags/latest.tar.gz) or [zip](https://github.com/MulleUI/MulleCGNanovg/archive/refs/tags/latest.zip) archive and unpack it.

Install **MulleCGNanovg** into `/usr/local` with [cmake](https://cmake.org):

``` sh
PREFIX_DIR="/usr/local"
cmake -B build                               \
      -DMULLE_SDK_PATH="${PREFIX_DIR}"       \
      -DCMAKE_INSTALL_PREFIX="${PREFIX_DIR}" \
      -DCMAKE_PREFIX_PATH="${PREFIX_DIR}"    \
      -DCMAKE_BUILD_TYPE=Release &&
cmake --build build --config Release &&
cmake --install build --config Release
```


## Author

[Nat!](https://mulle-kybernetik.com/weblog) for Mulle kybernetiK  



