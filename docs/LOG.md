# Investigation Log

## 2025-03-08 — Mechanical Pipe Fluid Transfer Audit

### What Was Inspected

- Full Mechanical Pipe fluid transfer codepath: pull (drain from neighbour) and push (fill to neighbour)
- AcceptorCache and AbstractAcceptorCache: BlockCapabilityCache creation, invalidation listener, dirty marking
- NetworkAcceptorCache: network-level acceptor commit/refresh cycle
- FluidNetwork: tick emit logic, canFill filtering, fair-split distribution
- FluidHandlerTarget and Target: simulate-then-execute distribution pattern
- EmitUtils: split distribution algorithm
- Transmitter and BufferedTransmitter: connection types, acceptor validation, orphan management
- TileEntityTransmitter and TileEntityMechanicalPipe: lifecycle, tick, capability exposure
- TransmitterNetworkRegistry: server tick sequence (invalidate → orphan assign → commit → onUpdate)
- ConnectionType: NORMAL, PUSH, PULL, NONE semantics
- Capabilities.FLUID: NeoForge FluidHandler.BLOCK (sided), FluidHandler.ENTITY (not used by pipes)
- IMultiTypeCapability: entity capability exists but is not used in pipe transfer

### What Was Learned

1. Mekanism uses NeoForge `BlockCapabilityCache` for all neighbour capability lookups. No separate null caching.
2. Cache invalidation fires a `RefreshListener` that marks the side dirty but does NOT immediately re-query. Re-query happens on the next server tick during `NetworkAcceptorCache.commit()`.
3. Pull uses `drain(SIMULATE)` then `drain(EXECUTE)`. Push uses `fill(SIMULATE)` to filter, then `fill(EXECUTE)` to send.
4. Drain-only handlers (like Coke Oven) will be excluded from push targets because `fill(SIMULATE)` returns 0. Additionally, NORMAL connection type does NOT trigger active drain — only PULL does. A drain-only handler on a NORMAL side will never have fluid extracted by the pipe.
5. Pipes have no entity capability interaction — Tank Minecarts cannot be accessed.
6. The lookup direction is always the opposite face (pipe on NORTH queries neighbour's SOUTH). This is standard NeoForge convention.
7. `MekanismAPI.debug` is the primary diagnostic flag, toggled via `/mek debug`.

### What Remains Unknown

1. Whether Railcraft Coke Oven actually fires `invalidateCapabilities()` on formation (BUG-0009 scope).
2. Whether Railcraft Tank valve handlers behave correctly with fill/drain for height-based rules.
3. Whether any race conditions exist between multiblock formation and the one-tick delayed cache refresh.
4. Exact behaviour of Railcraft capability providers when queried on specific faces vs null face.

### Code Changes

**None.** This pass was documentation-only. No source files were modified.

### Classification

This pass was **documentation-only**. All findings are recorded in `docs/INTEROP-RAILCRAFT-AUDIT.md` and `docs/NEXT.md`.
