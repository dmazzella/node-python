# Changelog

All notable changes to `@node-ctypes/python` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.4.1] - 2026-12-14

### Changed

- Updated `node-ctypes` dependency to `^2.18.2`.

## [0.4.0] - 2026-11-29

### Changed

- Updated `node-ctypes` dependency to `^2.16.0`.
- Python objects returned by coroutines are exposed as public async proxies instead of internal synchronous proxies; ownership is transferred without extra `Py_IncRef`/`Py_DecRef`.
- `PyMethodDef.ml_meth` and `PyCFunctionMethodDef.ml_meth` are `c_void_p` fields holding a callback's `.pointer`: as in CPython 3.14 ctypes, which `node-ctypes` 2.16.0 follows, a `CFUNCTYPE` field accepts only function pointer instances.

### Fixed

- Mirror mode (`NODE_CTYPES_NO_EXTERNAL_BUFFERS=1` / Electron): `toTypedArray()` releases the Python buffer export immediately, so resizing the source no longer raises `BufferError`.
- Temporary proxies are disposed deterministically across `stats()`, `with()`/`asyncWith()`, `module()`, async iteration, serving, exceptions and abort cancellation, eliminating proxy leaks.
- The executor GC fixture accounts for biased reference counting on free-threaded CPython.

### Performance

- Faster JS/Python conversions (2x-4.75x for `toJS`): reusable out-slots, a 4 KB UTF-8 scratch buffer, a single-pass dict conversion and an `int64` BigInt fast path.
- Helper proxies are cached once per scheduler, conversions and buffers instance; cancellation acquires the GIL once.

### Added

- `npm run test:mirror` and regression tests for the coroutine and mirror-mode fixes.

## [0.3.1] - 2026-11-22

### Changed

- Updated `node-ctypes` dependency to `^2.15.2`.
