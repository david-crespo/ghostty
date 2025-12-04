## Title

Crash in hyperlink lookup: keyCallback accesses Page without renderer_state.mutex

## Issue Description

I experienced a crash after ~39 hours of uptime. I extracted the minidump from the `.ghosttycrash` file and analyzed it with `minidump-stackwalk`:

```
tail -c +$(LC_ALL=C grep -ob 'MDMP' <crashfile> | head -1 | cut -d: -f1 | xargs -I{} expr {} + 1) <crashfile> > /tmp/crash.dmp
minidump-stackwalk /tmp/crash.dmp
```

**Crash signature:**
- Type: `EXC_BAD_ACCESS / KERN_INVALID_ADDRESS`
- Address: `0xffffffffd0895138` (sign-extended corrupted pointer)
- Location: `terminal.hash_map.HashMapUnmanaged(...).getOrPut + 248`
- Thread: Worker thread

## Root Cause Analysis

The `hyperlink_map` in `Page` is accessed concurrently by two threads without synchronization:

**WRITER - Termio thread (holds `renderer_state.mutex`):**
```
Termio.processOutput (src/termio/Termio.zig:657)
  -> terminal stream processing
  -> Page.setHyperlink (src/terminal/page.zig:1262)
  -> hyperlink_map.getOrPut (WRITE)
```

**READER - Main/apprt thread (does NOT hold mutex):**
```
Surface.keyCallback (src/Surface.zig:2511)
  -> Surface.mouseRefreshLinks (src/Surface.zig:2587)
  -> Surface.linkAtPos (src/Surface.zig:1545)
  -> Surface.osc8URI (src/Surface.zig:1561)
  -> Page.lookupHyperlink (src/terminal/page.zig:1123)
  -> hyperlink_map.get (READ)
```

The main thread reads from `hyperlink_map` without holding any mutex, while the termio thread modifies it. The `HashMapUnmanaged` has no internal synchronization.

### Code path proof

`keyCallback` (src/Surface.zig:2511) does not hold `renderer_state.mutex` when it calls `mouseRefreshLinks` at line 2587. The only mutex acquisition in `keyCallback` is a brief lock at lines 2556-2558 for a KAM mode check, which is released before the `mouseRefreshLinks` call.

In contrast, `cursorPosCallback` (src/Surface.zig:4322) correctly acquires the mutex at line 4380 before calling `mouseRefreshLinks` at line 4428.

The inconsistency between these two call sites is the bug: `keyCallback` triggers the same hyperlink lookup code path but without synchronization.

### Why this triggers

This race occurs when the user holds a modifier key (like Cmd) while hovering over a hyperlink. Pressing or releasing the modifier calls `keyCallback`, which refreshes link state to update the hover highlight. If the termio thread is simultaneously processing terminal output that modifies hyperlinks, the concurrent access corrupts the hash map.

## Test Case

The test in `src/terminal/page.zig` demonstrates that `Page`'s hyperlink data structures are not thread-safe:

```zig
test "Page concurrent hyperlink access (crash reproduction)" {
    // Spawns concurrent threads calling setHyperlink (write) and
    // lookupHyperlink (read) on the same Page, causing corruption
}
```

Run with: `zig build test -Dapp-runtime=none -Dtest-filter="Page concurrent hyperlink"`

This test proves that concurrent access to `Page.hyperlink_map` corrupts data. Combined with the code analysis above showing that `keyCallback` accesses this data without synchronization while `Termio` modifies it, this demonstrates the production bug.

## Reproduction

```
zig build test -Dapp-runtime=none -Dtest-filter="Page concurrent hyperlink"
```

Panics 100% of the time with integrity violations:

```
thread 17099244 panic: reached unreachable code
/Users/david/repos/ghostty/src/quirks.zig:45:14: in get__anon_87217
    if (!ok) unreachable;
             ^
/Users/david/repos/ghostty/src/terminal/page.zig:429:47: in verifyIntegrity
                    _ = self.hyperlink_set.get(self.memory, id);
                                              ^
```

## Ghostty Version

1.3.0-main

## OS Version Information

macOS 26.1.0 (Tahoe beta, build 25B78) - but this is a thread safety issue, not OS-specific.

## Suggested Fix

The `Surface.osc8URI` function (and potentially other Surface methods that access Page data) should acquire `renderer_state.mutex` before accessing page hyperlink data. Alternatively, the hyperlink lookup could be made atomic or use a read-write lock.
