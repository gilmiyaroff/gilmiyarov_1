# Architecture (provisional)
Retain upstream runtime and build tools where licensing permits. Instrument before changing behavior.
- Runtime core: ARM64 execution and host services; verify actual call graph.
- Renderer: NVN/Vulkan to Metal; locate production backend.
- Memory: physical footprint, allocation lifetime, pressure signals; never sum overlapping UMA metrics.
- Cache: distinguish offline shader libraries, in-memory PSOs and persistent archives; key by game/build/GPU/OS/descriptor.
- Frame generation: separate render and presentation clocks; x2 first, x3/x4 experimental.
- Telemetry: monotonic timestamps, CSV/JSON, thermal and frame timing.
- Adaptive controller: hysteresis, safe fallback, per-game profiles.
- UI deferred until baseline.
