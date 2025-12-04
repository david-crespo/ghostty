# Ghostty Crash Analysis

Analysis performed on 2025-12-04. All crashes occurred on macOS 26.1.0 (Tahoe beta, build 25B78) with Ghostty 1.3.0-main.

## How to Reproduce This Analysis

Extract the minidump from a `.ghosttycrash` file:
```bash
tail -c +$(LC_ALL=C grep -ob 'MDMP' <crashfile> | head -1 | cut -d: -f1 | xargs -I{} expr {} + 1) <crashfile> > /tmp/crash.dmp
```

Analyze with minidump-stackwalk (install via `cargo install minidump-stackwalk`):
```bash
minidump-stackwalk /tmp/crash.dmp
```

Symbolicate addresses with atos (adjust base address from minidump output):
```bash
atos -o /Applications/Ghostty.app/Contents/MacOS/ghostty -l <base_addr> <crash_addr>
```

---

## Crash 1: Terminal Hash Map Corruption

**File**: `b9326411-f7dc-41a4-97fd-fcaaed26041d.ghosttycrash`

| Field | Value |
|-------|-------|
| Type | `EXC_BAD_ACCESS / KERN_INVALID_ADDRESS` |
| Address | `0xffffffffd0895138` |
| Uptime | 140,191 seconds (~39 hours) |
| Thread | 3 (worker thread) |

**Stack trace**:
```
0  terminal.hash_map.HashMapUnmanaged(...).getOrPut + 248
1  libsystem_pthread.dylib + 0x1ba4
2  Thread.PosixThreadImpl.spawn__anon_462208.Instance.entryFn
```

**Analysis**: Memory corruption in Zig's hash map implementation used for terminal cell tracking (`terminal.size.Offset(terminal.page.Cell) -> u16`). The crash address `0xffffffffd0895138` appears to be sign-extended from register `x8 = 0x00000071d0895138`, indicating a corrupted or use-after-free pointer.

**Root cause** (medium-high confidence): Thread safety issue with the hyperlink hash map in `src/terminal/page.zig`.

The diagnosis that it's a thread safety issue is solid - the hash map implementation genuinely has no synchronization, and multiple threads do access terminal pages. Less certain about the specific mechanism (page cloning sharing metadata pointers). The hash map uses offsets internally, but the `metadata` field is a pointer. Would need to verify that page cloning actually causes shared metadata. The alternative is simply concurrent access to the same page's hash map without proper locking.

The terminal uses a custom `HashMapUnmanaged` (in `src/terminal/hash_map.zig`) for tracking hyperlinks per cell. The problems:

1. **No synchronization** - The hash map has no locks or atomic operations
2. **Page cloning issue** - When pages are cloned (`page.zig:595-611`), the hash map's internal `metadata` pointer is copied as-is, meaning two pages can point to the same metadata memory
3. **Worker thread access** - Renderer/search threads access pages while the main termio thread modifies them

The crash at `getOrPut` happens when concurrent threads access the same hash map metadata - one reading while another writes, corrupting fingerprints or causing out-of-bounds access.

**Key files**: `src/terminal/hash_map.zig`, `src/terminal/page.zig:1267` (`setHyperlink`), `src/terminal/hyperlink.zig:22`

---

## Crash 2: GLSL Shader Compiler Crash

**File**: `8400cc01-e803-4dd5-e079-881f5cea7ed4.ghosttycrash`

| Field | Value |
|-------|-------|
| Type | `EXC_BAD_ACCESS / KERN_INVALID_ADDRESS` |
| Address | `0xffffffffae6a0494` |
| Uptime | 367,535 seconds (~102 hours / 4.25 days) |
| Thread | 30 (worker thread) |

**Stack trace**:
```
0  glslang::TIntermTraverser::incrementDepth(TIntermNode*) + 28
1  libsystem_pthread.dylib + 0x1ba4
2  glslang::TParseVersions::initializeExtensionBehavior + 5232
```

**Analysis**: Crash in the glslang shader compiler library during AST traversal. This is used by Metal for shader compilation. Similar pattern to Crash 1 - register `x8 = 0x00000075ae6a0494` becomes invalid address when dereferenced. Possibly triggered by shader recompilation or specific terminal content requiring new shaders.

**Root cause** (medium confidence): Missing per-thread glslang initialization.

The "missing per-thread initialization" theory is plausible - glslang does have thread-local state in some configurations. But not verified:
1. Whether glslang requires per-thread init (depends on build configuration)
2. Whether the crash address pattern indicates uninitialized TLS vs corrupted data
3. Whether custom shaders were even in use (this code path only runs with `shader` config option)

The crash could also be glslang-internal corruption unrelated to threading, or a bug in the glslang version bundled with Ghostty. The 102-hour uptime before crash suggests it's not easily reproducible, which makes the "uninitialized thread-local" theory weaker (that would likely crash on first shader compile).

`glslang_initialize_process()` is called once in `src/global.zig:170` on the main thread. However, shader compilation via `src/renderer/shadertoy.zig:143-196` happens on the renderer thread.

glslang has thread-local state, and the renderer thread never calls per-thread initialization. When `spirvFromGlsl()` creates shaders on the renderer thread, glslang's internal structures (like `TIntermTraverser`) operate on uninitialized thread-local data.

The crash happens during resize because `src/renderer/generic.zig:1363-1367` recompiles shaders when `reinitialize_shaders` flag is set (triggered by display changes).

**Key files**: `pkg/glslang/init.zig` (missing thread-level init), `src/renderer/shadertoy.zig:143-196`, `src/renderer/Thread.zig:439`

---

## Crash 3: Swift Object Lifetime Bug (Tahoe-specific)

**File**: `8fefe9ab-4fc5-45b6-6c9d-d31c9b482078.ghosttycrash`

| Field | Value |
|-------|-------|
| Type | `EXC_BREAKPOINT / EXC_ARM_BREAKPOINT` |
| Address | `0x000000010441b204` |
| Uptime | 146,580 seconds (~41 hours) |
| Thread | 0 (main thread) |

**Stack trace**:
```
0  SurfaceScrollView.__deallocating_deinit + 168
1  closure #9 in SurfaceScrollView.init(contentSize:surfaceView:) + 144
2  SurfaceScrollView.synchronizeAppearance() + 144
3  SurfaceScrollView.init(contentSize:surfaceView:) + 2868
4  SurfaceScrollView.handleLiveScroll() + 492
5  closure #2 in TitlebarTabsTahoeTerminalWindow.setupTabBar() + 288
```

**Analysis**: Use-after-free in Swift layer. A `SurfaceScrollView` is being deallocated while `TitlebarTabsTahoeTerminalWindow.setupTabBar()` is still executing. This is specific to the macOS Tahoe (26.x) titlebar tabs implementation. The `EXC_BREAKPOINT` indicates this hit a Swift runtime check or assertion.

**Root cause** (high confidence): Use-after-free in the Tahoe titlebar tabs implementation due to unsafe async blocks and layout race conditions.

The stack trace is unambiguous - `SurfaceScrollView.__deallocating_deinit` being called while `setupTabBar()` is in progress is clear evidence of a lifetime issue. The code at `TitlebarTabsTahoeTerminalWindow.swift:211-213` does have the strong `self` capture inside an async block. This is a straightforward Swift memory safety bug.

In `macos/Sources/Features/Terminal/Window Styles/TitlebarTabsTahoeTerminalWindow.swift`:

1. **Lines 211-213**: An async block captures `self` strongly without a `[weak self]` guard inside a closure that already had `[weak self]}`:
   ```swift
   DispatchQueue.main.async {
       self.setupTabBar()  // Strong capture, no guard!
   }
   ```

2. **Lines 181-193**: `setupTabBar()` activates constraints which triggers AppKit layout. On Tahoe, the titlebar view hierarchy is more volatile and can restructure during layout.

3. **Recursive re-entry**: A frame change observer (lines 200-214) can fire during `setupTabBar()` execution, queuing another `setupTabBar()` call while the first is still running.

4. **SurfaceScrollView access during deallocation**: When the view hierarchy is torn down, notification handlers in `SurfaceScrollView.swift` (like `handleLiveScroll()` at line 256) can still fire and access `surfaceView` which may be deallocating.

This crash is most likely triggered by plugging into a monitor, as that causes window reconfiguration and tab bar setup.

**Key files**:
- `macos/Sources/Features/Terminal/Window Styles/TitlebarTabsTahoeTerminalWindow.swift:142-215`
- `macos/Sources/Ghostty/SurfaceScrollView.swift:148-150` (deinit), `:256-275` (handleLiveScroll)

---

## Summary

| Crash | Root Cause | Layer | Severity |
|-------|-----------|-------|----------|
| 1 | Hash map corruption | Zig (terminal) | High |
| 2 | Shader compiler crash | C++ (glslang) | Medium |
| 3 | Object lifetime | Swift (Tahoe UI) | High |

All three are distinct bugs. Crash 3 is specific to macOS Tahoe beta.
