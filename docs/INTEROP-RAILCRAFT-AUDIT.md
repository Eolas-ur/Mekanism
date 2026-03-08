# Mekanism Mechanical Pipe Fluid Transfer — Railcraft Interop Audit

## Purpose

Audit how Mekanism Mechanical Pipes discover, cache, validate, and transfer fluids with external block and entity fluid capabilities, to diagnose Railcraft interop failures from the Mekanism side.

## Scope

- Mekanism codebase only (NeoForge 1.21.1, mod version 10.7.18)
- Mechanical Pipe fluid transfer path: pull from acceptors and push (emit) to acceptors
- BlockCapabilityCache lifecycle and invalidation
- No code changes — investigation only

## Classes and Files Inspected

| File | Role |
|------|------|
| `src/main/java/mekanism/common/content/network/transmitter/MechanicalPipe.java` | Pipe transmitter logic: buffer, pull, capacity |
| `src/main/java/mekanism/common/content/network/transmitter/Transmitter.java` | Base transmitter: connection management, acceptor validation |
| `src/main/java/mekanism/common/content/network/transmitter/BufferedTransmitter.java` | Buffered transmitter: orphan management, network merging |
| `src/main/java/mekanism/common/content/network/FluidNetwork.java` | Network-level fluid storage and push (emit) logic |
| `src/main/java/mekanism/common/lib/transmitter/DynamicNetwork.java` | Base network: transmitter/acceptor management, tick lifecycle |
| `src/main/java/mekanism/common/lib/transmitter/DynamicBufferedNetwork.java` | Buffered network: capacity, save shares |
| `src/main/java/mekanism/common/lib/transmitter/acceptor/AcceptorCache.java` | Per-transmitter BlockCapabilityCache creation and lookup |
| `src/main/java/mekanism/common/lib/transmitter/acceptor/AbstractAcceptorCache.java` | Cache initialization, RefreshListener (invalidation callback) |
| `src/main/java/mekanism/common/lib/transmitter/acceptor/NetworkAcceptorCache.java` | Network-level acceptor map: commit/refresh cycle |
| `src/main/java/mekanism/common/tile/transmitter/TileEntityMechanicalPipe.java` | Tile entity: tick calls pullFromAcceptors, capability exposure |
| `src/main/java/mekanism/common/tile/transmitter/TileEntityTransmitter.java` | Base tile: setLevel initializes cache, lifecycle hooks |
| `src/main/java/mekanism/common/lib/transmitter/TransmitterNetworkRegistry.java` | Server tick: orphan assignment, network commit, onUpdate |
| `src/main/java/mekanism/common/content/network/distribution/FluidHandlerTarget.java` | Push distribution target: simulate then execute via fill() |
| `src/main/java/mekanism/common/util/FluidUtils.java` | canFill helper, emit utilities |
| `src/main/java/mekanism/common/util/EmitUtils.java` | Fair-split distribution algorithm |
| `src/main/java/mekanism/common/lib/distribution/Target.java` | Base distribution: simulate/accept/remainder logic |
| `src/main/java/mekanism/common/capabilities/Capabilities.java` | Capability constants (FLUID uses NeoForge FluidHandler.BLOCK) |
| `src/main/java/mekanism/common/capabilities/IMultiTypeCapability.java` | Multi-type capability wrapper (block/item/entity) |
| `src/main/java/mekanism/common/lib/transmitter/ConnectionType.java` | NORMAL, PUSH, PULL, NONE — controls directional behaviour |

## Mechanical Pipe Fluid Transfer Architecture

### Two Phases Per Tick

1. **Pull phase** — `TileEntityMechanicalPipe.onUpdateServer()` calls `MechanicalPipe.pullFromAcceptors()` once per tile tick (every server tick, per pipe tile entity).
2. **Push (emit) phase** — `TransmitterNetworkRegistry.onTick()` calls `DynamicNetwork.onUpdate()` → `FluidNetwork.onUpdate()` → `tickEmit()` once per network per server tick.

Pull operates on individual pipe transmitters. Push operates at the network level across all connected acceptors.

### Pull Phase Detail (MechanicalPipe.pullFromAcceptors)

1. Checks `hasPullSide` — a boolean cached whenever connection types change. If no side is set to PULL, exits immediately.
2. Checks `getAvailablePull()` — min of `tier.getPipePullAmount()` and network (or buffer) remaining capacity. If zero, exits.
3. Iterates all 6 `Direction`s. For each side:
   - Skips unless `isConnectionType(side, ConnectionType.PULL)` is true.
   - Calls `acceptorCache.getConnectedAcceptor(side)` to get the cached `IFluidHandler`.
   - If handler is non-null:
     - If pipe buffer is empty: calls `handler.drain(availablePull, SIMULATE)` (untyped drain).
     - If pipe buffer has fluid: calls `handler.drain(bufferFluid.copyWithAmount(availablePull), SIMULATE)` (typed drain).
     - If simulated drain returned non-empty AND `takeFluid(received, SIMULATE)` returns empty (meaning all can be inserted):
       - Calls `handler.drain(received.copy(), EXECUTE)` to actually extract.
       - Calls `takeFluid(drained, EXECUTE)` to insert into pipe/network.

**Key observation**: Pull always simulates first on the external handler, then simulates insertion into the pipe, then executes extraction, then executes insertion. The simulate-then-execute pattern is correct and safe.

### Push Phase Detail (FluidNetwork.tickEmit → FluidHandlerTarget)

1. `FluidNetwork.onUpdate()` checks if `fluidTank` is non-empty.
2. Calls `tickEmit(fluidTank.getFluid())`.
3. `tickEmit` iterates `acceptorCache.getAcceptorValues()` — a `Collection<Map<Direction, IFluidHandler>>`.
4. For each handler, calls `FluidUtils.canFill(handler, fluidToSend)` which does `handler.fill(stack.copy(), SIMULATE) > 0`.
5. Handlers that pass the filter are added to a `FluidHandlerTarget`.
6. `EmitUtils.sendToAcceptors(target, amount, fluidStack)` distributes fluid fairly.
7. Distribution calls `FluidHandlerTarget.simulate()` → `handler.fill(copy, SIMULATE)` then `acceptAmount()` → `handler.fill(copy, EXECUTE)`.
8. The amount actually pushed is subtracted from the network's fluid tank.

**Key observation**: Push uses fill() on external handlers. If a handler returns 0 from fill(SIMULATE), it is excluded entirely.

## Capability Lookup Path

### Sided Block Capability

`MechanicalPipe.createAcceptorCache()` creates `AcceptorCache<IFluidHandler>(tile, Capabilities.FLUID.block())`.

`Capabilities.FLUID.block()` is `net.neoforged.neoforge.capabilities.Capabilities.FluidHandler.BLOCK` — the standard NeoForge sided block fluid capability.

### Cache Creation

`AcceptorCache.initializeCache()` is called from `AbstractAcceptorCache.initializeCache(ServerLevel)` which is triggered by `TileEntityTransmitter.setLevel()` when the tile entity is placed in the world.

For each of the 6 directions, it creates:

```
BlockCapabilityCache.create(capability, level, neighbourPos, side.getOpposite(), refreshListener, refreshListener)
```

- `capability` = `FluidHandler.BLOCK`
- `level` = the server level
- `neighbourPos` = `transmitterPos.relative(side)` — the position of the block adjacent to the pipe on that side
- `side.getOpposite()` = the face of the neighbour that the pipe is looking at (e.g., if pipe checks NORTH, neighbour is queried on SOUTH)
- `refreshListener` serves both as the validity check (`BooleanSupplier`) and the invalidation callback (`Runnable`)

### Lookup Direction

The lookup is **always sided**. The direction passed to the neighbour is the **opposite** of the side the pipe is checking. This is correct NeoForge convention: if a pipe is to the NORTH of a block, it queries the block's SOUTH face.

### Cache Access

`AcceptorCache.getConnectedAcceptor(side)` calls `cachedAcceptors.get(side).acceptor()` which calls `cache.getCapability()` on the `BlockCapabilityCache`. This is a direct NeoForge cache read — **no separate null caching is done by Mekanism**. Null/non-null is entirely determined by the NeoForge `BlockCapabilityCache` implementation.

## Cache Lifecycle and Invalidation Behaviour

### NeoForge BlockCapabilityCache Contract

`BlockCapabilityCache` automatically:
- Returns the current capability value (or null) on `getCapability()`.
- Calls the invalidation listener (`Runnable`) when the capability changes (including from non-null to null or null to non-null).
- Calls the validity check (`BooleanSupplier`) to determine if the listener is still relevant.

### Mekanism's RefreshListener (AbstractAcceptorCache.RefreshListener)

When the NeoForge cache fires invalidation:

1. `getAsBoolean()` — returns `true` if the `WeakReference<TileEntityTransmitter>` is still alive. This keeps the listener valid as long as the pipe tile exists.
2. `run()` — if the transmitter is valid (not removed, chunk loaded), calls `transmitter.markDirtyAcceptor(side)`.

### markDirtyAcceptor → Network Acceptor Refresh

`Transmitter.markDirtyAcceptor(side)`:
- If transmitter has a network, calls `network.acceptorChanged(transmitter, side)`.

`DynamicNetwork.acceptorChanged(transmitter, side)`:
- Adds the transmitter+side to `NetworkAcceptorCache.changedAcceptors` map.
- Calls `TransmitterNetworkRegistry.registerChangedNetwork(network)` to schedule the network for commit.

On the next server tick, `TransmitterNetworkRegistry.commitChanges()` calls `network.commit()` → `NetworkAcceptorCache.commit()`:
- For each changed transmitter+side pair:
  - Calls `updateTransmitterOnSide(transmitter, side)`.
  - This calls `transmitter.refreshAcceptorConnections(side)` which re-evaluates whether the side has a valid acceptor.
  - Then calls `transmitter.getAcceptor(side)` which reads the `BlockCapabilityCache` again.
  - Updates the network's cached acceptor map accordingly (adds or removes).

### Critical Timing Detail

The invalidation callback (`run()`) does **not** immediately re-query the capability. It only marks the side as dirty. The actual re-query happens on the next `commit()` call during the server tick. The comment in `RefreshListener.run()` explicitly states:

> "Call markDirtyAcceptor so we don't evaluate the changed block until the server tick so that blocks hopefully had a chance to figure out their caps"

This is a deliberate one-tick delay to allow the neighbouring block to finish setting up its capability before the pipe queries it.

### Whether Null Results Are Cached

**No.** Mekanism does not separately cache null results. The `BlockCapabilityCache` handles this internally. Each call to `getConnectedAcceptor(side)` delegates to `BlockCapabilityCache.getCapability()` which returns the current value (null or non-null). When the capability changes (e.g., a multiblock forms and starts exposing a handler), NeoForge fires the invalidation listener, Mekanism marks the side dirty, and on the next tick the network re-evaluates and either adds or removes the acceptor.

### What Invalidates or Refreshes the Cache

1. **NeoForge capability invalidation** — any call to `level.invalidateCapabilities(pos)` or block entity `invalidateCapabilities()` triggers the `BlockCapabilityCache` invalidation listener.
2. **Neighbour block change** — `TileEntityTransmitter.onNeighborBlockChange(side)` calls `transmitter.refreshConnections(side)` which rechecks acceptors.
3. **Transmitter connection type change** — changing NONE/NORMAL/PUSH/PULL re-evaluates connections.
4. **Redstone state change** — if redstone-reactive, refreshes all connections.
5. **Chunk load/unload** — `TileEntityTransmitter.chunkAccessibilityChange()` handles transmitter lifecycle across chunk ticket changes.

## Transfer Semantics

### Simulate vs Execute

Both pull and push always simulate before executing:
- **Pull**: `drain(SIMULATE)` → `takeFluid(SIMULATE)` → `drain(EXECUTE)` → `takeFluid(EXECUTE)`
- **Push**: `fill(SIMULATE)` to filter candidates and calculate amounts → `fill(EXECUTE)` to actually send

### Push vs Pull

Both are supported but controlled by the `ConnectionType` per side:
- **PULL** sides: pipe **actively drains** from the adjacent handler each tick (the only mode that triggers the `pullFromAcceptors()` drain loop). Also allows the pipe to be pushed to by the network.
- **PUSH** sides: pipe's network distributes (emits) to the adjacent handler each tick. Does NOT actively pull. External blocks can push fluid into the pipe on this side.
- **NORMAL** sides: the network can push (emit) to the adjacent handler, and external blocks can push fluid into the pipe. **NORMAL does NOT trigger active pull/drain.** The pipe will not actively extract fluid from a NORMAL-connected neighbour. `canAccept()` = true, `canSendTo()` = true, but active drain requires PULL.
- **NONE** sides: no connection at all

Default is NORMAL on all sides. Players cycle through types via sneak-right-click.

**Critical distinction**: Active pull (the pipe calling `drain()` on the neighbour) only happens on PULL sides. On NORMAL and PUSH sides, the pipe only pushes fluid outward (via the network emit) and passively accepts fluid pushed into it by external blocks. This means a drain-only handler (like Coke Oven) connected to a NORMAL side will never have fluid extracted from it by the pipe — the user must explicitly set the side to PULL.

### Sidedness

All lookups are sided. The pipe queries the neighbour on the face opposite to the pipe's connection direction. For example, a pipe on the NORTH face of a block queries `FluidHandler.BLOCK` on the block at `pipePos.relative(NORTH)` with `Direction.SOUTH`.

### Block vs Entity Differences

**Mechanical Pipes only interact with block capabilities.** The entire acceptor cache system (`AcceptorCache`, `BlockCapabilityCache`) is built exclusively for `BlockCapability`. There is no entity fluid handler interaction in the pipe/network code. The `Capabilities.FLUID` object does define an `entity()` capability, but it is not used by the pipe transfer system.

Entity fluid interaction (e.g., Tank Minecart) would require a different mechanism. The pipe system has no code path to discover or interact with entities adjacent to pipes.

## Acceptance or Rejection Conditions for External Handlers

### For Pull (drain from external)

1. Side must be `ConnectionType.PULL`.
2. `acceptorCache.getConnectedAcceptor(side)` must return non-null (the neighbour must expose `FluidHandler.BLOCK` on the facing side).
3. `handler.drain(amount, SIMULATE)` must return a non-empty FluidStack.
4. If the pipe already has fluid buffered, it only attempts typed drain matching the buffered fluid type.
5. `takeFluid(received, SIMULATE)` must succeed (the pipe/network must have capacity).
6. **No rejection based on tank count, isFluidValid, or handler type.** The pipe calls `drain()` and accepts whatever comes back.

### For Push (fill external)

1. The acceptor must be in the network's acceptor cache (i.e., the `BlockCapabilityCache` returned non-null at commit time, and the side has `canSendTo()` = true).
2. `FluidUtils.canFill(handler, fluidToSend)` must return true — this does `handler.fill(stack.copy(), SIMULATE) > 0`.
3. If `fill(SIMULATE)` returns 0, the handler is excluded from distribution.
4. **No rejection based on tank count, isFluidValid, or handler wrapper type.** The pipe calls `fill()` and accepts whatever the handler reports.

### For Acceptor Discovery (isValidAcceptor)

`Transmitter.isValidAcceptor(tile, side)` (line 390-396):
- If the tile IS a TileEntityTransmitter of the same transmission type, it is NOT treated as an acceptor (it would be a transmitter connection instead).
- Otherwise, calls `getAcceptorCache().getConnectedAcceptor(side) != null` — the acceptor is valid if the `BlockCapabilityCache` returns non-null.

## Likely Railcraft Interop Risk Points

### 1. Coke Oven: Drain-Only Handler

**Risk: HIGH**

The Coke Oven exposes a drain-only `IFluidHandler`. For push (emit), Mekanism calls `handler.fill(stack, SIMULATE)`. A drain-only handler would return 0 from `fill()`, causing `FluidUtils.canFill()` to return false. The handler would be excluded from push targets.

**However**, for pull, Mekanism calls `handler.drain()` which should work correctly with a drain-only handler. The risk is:
- If the pipe side facing the Coke Oven is set to NORMAL (default), the network will attempt to push to it every tick and fail silently. This is not harmful but wastes cycles.
- If set to PULL, it should work correctly.
- The real risk is if the Coke Oven's capability becomes available only after multiblock formation, and the pipe's `BlockCapabilityCache` doesn't pick up the change. This depends entirely on whether the Coke Oven fires NeoForge capability invalidation on formation. **BUG-0009 reportedly addresses this on the Railcraft side.**

### 2. Coke Oven: Late Capability Availability (Multiblock Formation)

**Risk: MEDIUM-HIGH**

When a Coke Oven forms, member blocks start proxying capability to the master. If the pipe's `BlockCapabilityCache` was created before formation and initially returned null:
- NeoForge's `BlockCapabilityCache` should fire the invalidation listener when the block at the cached position changes its capability exposure (either via `level.invalidateCapabilities(pos)` or block entity `invalidateCapabilities()`).
- Mekanism then marks the side dirty and re-queries on the next tick.
- **If Railcraft does not call `invalidateCapabilities()` on formation**, the pipe will never discover the new handler. This would manifest as the pipe never connecting to the Coke Oven after it forms.

The one-tick delay in Mekanism's refresh (markDirtyAcceptor → commit on next tick) is unlikely to cause issues because multiblock formation is not a single-tick transient event.

### 3. Iron/Steel Tank: Valve-Only Capability with Height-Based Fill/Drain Rules

**Risk: MEDIUM**

Iron/Steel Tank valves expose capability only on valve blocks, with upper valves accepting fill and lower valves accepting drain.

- For push (emit): Mekanism calls `fill(SIMULATE)` on whatever handler the valve exposes. If a lower drain-only valve returns 0 from fill, it will be excluded from push targets. Upper fill-accepting valves should work.
- For pull: Mekanism calls `drain(SIMULATE)` on the handler. If an upper fill-only valve returns empty from drain, it will be excluded from pull. Lower drain-accepting valves should work.
- **Potential issue**: If the valve handler implements both fill and drain but returns 0 for the wrong operation based on height, Mekanism handles this correctly (excluded from that operation's targets). If the handler throws or behaves unexpectedly, that would be a Railcraft-side bug.

### 4. Tank Minecart: Entity Fluid Capability

**Risk: HIGH (but known limitation)**

Mekanism Mechanical Pipes have **no entity capability interaction**. The entire transfer system is built on `BlockCapabilityCache` for block neighbours. A Tank Minecart sitting next to a pipe would not be discovered or interacted with.

This is a known architectural limitation of the pipe system, not a bug. Players would need a different mechanism (e.g., a Mekanism Fluid Tank block with entity interaction, or a hopper-like fluid transfer block) to interact with minecart entities.

### 5. Stale Acceptor After Multiblock Disband

**Risk: MEDIUM**

When a Railcraft multiblock disbands:
- If the block entity is removed, NeoForge fires capability invalidation automatically.
- If the block entity remains but stops exposing the capability, it must call `invalidateCapabilities()`.
- Mekanism's `BlockCapabilityCache` will pick this up and the `RefreshListener` will mark the side dirty.
- On the next commit, the pipe will re-query and find null, removing the acceptor from the network.

**If Railcraft does not invalidate capabilities on disband**, the pipe might hold a stale reference. However, `BlockCapabilityCache.getCapability()` always returns the current value, so even without explicit invalidation, the cache may still return null if the provider returns null. The risk depends on whether the Railcraft block entity's capability provider function checks formation state.

## Concrete Hypotheses Ranked by Likelihood

1. **Coke Oven capability not discovered after formation** (HIGH) — If Railcraft does not fire `invalidateCapabilities()` on Coke Oven formation, the pipe's `BlockCapabilityCache` will never transition from null to non-null. BUG-0009 may address this, but needs verification.

2. **Coke Oven not drained on default NORMAL connection** (HIGH) — Default pipe connection is NORMAL, which does NOT actively drain from neighbours. The pipe will attempt to push (fill) to the Coke Oven, which fails silently because the handler is drain-only (fill returns 0). The pipe will never call drain() on a NORMAL side. The user must explicitly set the pipe side to PULL for drain-only handlers like the Coke Oven. This is the most likely cause of "pipe doesn't extract from Coke Oven" reports.

3. **Tank valve height-based operation mismatch** (MEDIUM) — Upper valve connected to a PULL-mode pipe won't drain. Lower valve connected to a NORMAL/PUSH-mode pipe won't accept fill. Users must match pipe connection type to valve position.

4. **Tank Minecart entity not reachable** (HIGH for that use case) — Architectural limitation; pipes cannot interact with entities.

5. **Race condition between multiblock formation and pipe cache refresh** (LOW) — The one-tick delay in Mekanism's dirty acceptor processing should not cause problems, as the `BlockCapabilityCache` is re-queried after the delay, by which time the multiblock should be fully formed.

## Recommended Live Verification Points

### Debug Flag

`MekanismAPI.debug` — a boolean that enables verbose logging in `TransmitterNetworkRegistry`. Set via the `/mek debug` command (see `src/main/java/mekanism/common/command/CommandMek.java`). Enables logging of orphan processing, network merging, and chunk loading events.

### Key Instrumentation Points

1. **AcceptorCache.getConnectedAcceptor(side)** — log return value to verify whether the pipe sees a handler on a given side. File: `AbstractAcceptorCache.java:76`.

2. **RefreshListener.run()** — log when invalidation fires, with tile position and side. File: `AbstractAcceptorCache.java:122`.

3. **NetworkAcceptorCache.updateTransmitterOnSide()** — log whether an acceptor was added or removed from the network cache. File: `NetworkAcceptorCache.java:27`.

4. **MechanicalPipe.pullFromAcceptors()** — log the drain simulate result and whether it succeeded. File: `MechanicalPipe.java:86-104`.

5. **FluidNetwork.tickEmit()** — log how many handlers passed canFill and how much was actually emitted. File: `FluidNetwork.java:152-167`.

6. **FluidUtils.canFill()** — log handler class name and fill simulate result. File: `FluidUtils.java:129-131`.

### Config Flags

No Mekanism config flags directly control fluid transfer behaviour. `MekanismAPI.debug` is the primary diagnostic toggle.

### Computer Integration

`TileEntityMechanicalPipe` implements `IComputerTile` with methods `getBuffer()`, `getCapacity()`, `getNeeded()`, `getFilledPercentage()`. These can be queried via ComputerCraft/OpenComputers to check live pipe state.

## Open Questions

1. Does Railcraft call `level.invalidateCapabilities(pos)` or `blockEntity.invalidateCapabilities()` on Coke Oven formation/disband? BUG-0009 reportedly adds this, but the actual implementation needs verification on the Railcraft side.

2. Does the Railcraft Iron/Steel Tank valve handler return 0 from fill/drain for the "wrong" height, or does it throw or return unexpected values?

3. Are there any Railcraft blocks that change their capability exposure without firing NeoForge invalidation events? This would be the root cause of any "pipe doesn't connect" issues.

4. When a Railcraft multiblock member block proxies to master, does it expose the capability on all faces or only specific faces? Mekanism queries the specific face opposite the pipe.

5. Does the Railcraft Coke Oven handler implement `IFluidHandler.fill()` as a no-op returning 0, or does it not implement it at all? Both should result in the same Mekanism behaviour (excluded from push targets), but could affect error logging differently.
