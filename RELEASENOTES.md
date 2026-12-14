### 0.1.10


* dependencies are no longer resolved during the header/compile phases of a parallel multi-phase craft, so a dependent project no longer aborts with `"&lt;DEPENDENCY&gt;_LIBRARY` was not found"
* header-only (INTERFACE) libraries no longer inherit a stale compile/link target, which previously caused `target "" is not built by this project` errors and is still detected correctly by callers




* `mulle_pointerfifo_init` now allocates its storage with
  `mulle_allocator_allocarray,` so an oversized element count is rejected
  instead of silently overflowing the byte count
* the now-redundant overflow assertion is removed

### 0.1.9










* Note `mulle-thread` >= 4.11.0 and `mulle-allocator` >= 9.0.0 in the API docs


* Note `mulle-thread` >= 4.11.0 and `mulle-allocator` >= 9.0.0 in the API docs

### 0.1.8



* stress test now uses ``mulle_thread_yield()`` instead of tight spin loops
* new ``MULLE_TEST_VALGRIND`` environment variable shrinks the item count for valgrind runs
* item counts are passed as thread arguments instead of using the global fixed constant



* all FIFO write functions now return -2 for NULL pointers, previously a debug-only assert could store NULL and corrupt the FIFO in release builds
* **BREAKING**: ``_read_barrier`` variants are removed; the plain `read` functions provide full publication guarantees via `seq_cst` atomics
* dynamic FIFO `done` is now idempotent and safe to call on a storage-free fifo
* added single-thread contract tests and multithreaded publication/stress tests



* API documentation moved to asset/dox/api/toc/
* README now links to API Summary documentation

### 0.1.7

Various small improvements
