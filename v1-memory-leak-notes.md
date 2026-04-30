Tools used:
* prometheus/grafana
* htop
* tracy
* heaptrack
* strace
  * important note: pass `--follow-forks`
* zig's `std.heap.DebugAllocator`
* jemalloc with `LD_PRELOAD`
* gdb's `call malloc_trim(0)`
* `cat /proc/$pid/smaps`

Tools experimented with but not actively used:
* mtrace
* perf

Expected ambient allocations according to instrumented allocators:
* sqlite ends up using a large amount of memory upfront when loading the snapshot (about 30~GiB), but then eventually drops down to 6GiB after a while (internal compaction).
* rocksdb generally uses no more than 6GiB.
* the rest of the validator in general also tends to use no more than 10GiB.
NOTE: getting more accurate numbers required a few tweaks in cmd.zig to pass correctly instrumented allocators, and will still not be perfect due to inter-thread lifetimes

After half an hour:
* htop reports 100GiB of rss, and 130GiB of virtual memory.
* `/proc/$pid/smaps` reports no more than 6GiB of heap memory usage (all from `brk` calls, according to `strace`).
* Most other tools corroborate the above readings in different ways.

---

1. Debugging sig-alert failures, figured out that the main failure was due to OOM; the validator was only using 8GiB of memory at a time, despite 100GiB of RSS.

2. Determined the following memory usage metrics, with 60GiB unaccounted for:
  * Some of the missing memory in grafana was from not instrumenting our gossip value allocator for prometheus.
  * Determined sqlite takes up about 30GiB according to grafana.
  * gpa's "active memory" (unfreed memory) hovers around 10GiB.
  *7.  tracy reports "gossip gpa" as using no more than a couple GiB.

3. Tested allocation behaviour with other allocators: `std.heap.smp_allocator`, [zimalloc](https://github.com/dweiller/zimalloc) (needed just a few tweaks to work on 0.15), and jemalloc with LD_PRELOAD:
  * smp_allocator crashed and burned the fastest, as expected (just a little bit over 15 minutes to reach peak RSS).
  * zimalloc was very slightly worse than `std.heap.c_allocator`.
  * jemalloc was only slightly better than `std.heap.c_allocator`.

4. Eliminated paths of code as culprits:
  * Discovered that prometheus allocations were all being done by an un-instrumented `c_allocator` by default; replacing it with our instrumented allocator yielded minimal additional information, determined unlikely to be the source of the culprit.
  * Tested with `--disable-consensus`, no observable difference in behaviour.
  * Disabled some replay-related channels, no observable difference in behaviour; additionally, neither of tracy nor grafana seem to indicate channel overgrowth.
  * Investigated reallocation pattern of replay's arena, slightly odd patterns but no conclusive correlations with the leak.

5. Started using heaptrack, which revealed a large number of allocations being done in very quick succession by sqlite in the accountsdb `put` method; attempted to pick at it to determine if there was a relation:
  * Tried setting `SMALL_MALLOC` config option, did not substantially decrease RSS.
  * Overrode sqlite's allocator to directly use ours, which factored in 30GiB of memory that was previously unaccounted for in tracy.
  * Noted sqlite's 30GiB of up-front memory usage before its compaction.
  * Tried to bound snapshot loading memory usage via a myriad of approaches, including one inspired by [#1320 (Contributor's drive-by PR 'bound snapshot load memory usage')](https://github.com/Syndica/sig/pull/1320), but found little success; memory usage still climbs to 30GiB.
  * Rapid memory allocation absent when using `--dbg-db-init` to skip the snapshot loading process.

6. Added 32GiB of swap, increased runtime to an hour (up from 30 minutes); memory growth slows by this point, it was unclear whether this is due to code going slower, or an actual decrease in the number of allocations.
  * Later findings suggest it very well may be influenced by a decrease in the number of allocations.

7. Running validator under strace:
  * Initially revealed no more than 10GiB worth of mmap allocations at 80GiB of RSS; later revealed to be due to the absence of the `--follow-forks` flag, which reveals `mmap`s from other threads
  * Very few `brk` calls.

8. Analyzing `/proc/$pid/smaps` corroborated the low heap memory usage, accounting for no more than 6GiB of memory usage.

9. Tried using `malloc_trim(0)` to see if it would have any effect on malloc's behaviour, no observable effects, suggesting hypothesis that it is very plausibly a `mmap`-based leak of some form.

10. Opportunistic extrapolation: at one point the network was in the process of restrating, causing some misbehaviour; however, during this time, both gossip & replay had very low activity, meaning very low baseline memory usage in general. Yet despite this, although much slower, memory still continued to climb, all the way up to 100GiB, strongly implying that the leak is from an allocation on the smaller side, possibly in the order of many MiB, rather than GiB, and simply exacerbates sig's high memory consumption, rather than being a leak of extraordinary magnitude.