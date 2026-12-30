# Reflet Custom `bgfx.cmake` Fork

This branch (`reflet`) is the dedicated `bgfx.cmake` fork maintained for the [Reflet](https://github.com/reflet-cpp/reflet) 2D UI and vector graphics engine and [reflet-buildtools](https://github.com/reflet-cpp/reflet-buildtools).

It pins the custom Reflet forks of `bx`, `bimg`, and `bgfx` directly via `FetchContent_Declare`, eliminating external patch directories (`forma/third_party/patches/` and `reflet-buildtools/patches/`).

## Pinned Revisions

- **Upstream `bgfx.cmake` base:** `bde764cb5c705241fb9cb1bab22cc9e7327e61cb`
- **[WeekAhrin/bgfx](https://github.com/WeekAhrin/bgfx) (`reflet`):** `e8f14761de91bc21c99e27c9ab3aba830cb25a6f` (base `177faf1c8475f05f240e5d8c8e32c9785ad12af7`, `BGFX_API_VERSION 178`) — see [docs/reflet.md](https://github.com/WeekAhrin/bgfx/blob/reflet/docs/reflet.md)
- **[WeekAhrin/bx](https://github.com/WeekAhrin/bx) (`reflet`):** `2a21ab37c04a8ff227ee1635ff74819535a2701f` (base `c2be5e0797dcca980bbaa9cd78ad55b643108f6f`) — see [docs/reflet.md](https://github.com/WeekAhrin/bx/blob/reflet/docs/reflet.md)
- **[WeekAhrin/bimg](https://github.com/WeekAhrin/bimg) (`reflet`):** `84f615379408bb8887ee85de261cfe4011888236` (base `029c3eaf02bcf46d0aef3525f25792f1085128d8`) — see [docs/reflet.md](https://github.com/WeekAhrin/bimg/blob/reflet/docs/reflet.md)

## Local & Offline Overrides

`forma/CMakeLists.txt` sets `FETCHCONTENT_SOURCE_DIR_BX`, `FETCHCONTENT_SOURCE_DIR_BIMG`, and `FETCHCONTENT_SOURCE_DIR_BGFX` when local checkouts are present inside `third_party/bgfx.cmake/{bx,bimg,bgfx}`. Fresh clones without those overrides fetch the pinned `WeekAhrin/*` SHAs automatically via CMake `FetchContent`.
