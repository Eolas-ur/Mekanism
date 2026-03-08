# Next Step

## Action

Add targeted logging instrumentation to verify live Mechanical Pipe capability discovery and transfer with Railcraft blocks.

## Why This Step Is Next

The audit has identified the exact codepaths and the most likely failure points (capability invalidation on multiblock formation, drain-only handler exclusion from push). The next step is to confirm these hypotheses in a running game by observing actual capability cache state and transfer attempts when Railcraft blocks are present.

## Exact Files/Classes to Instrument

1. `src/main/java/mekanism/common/lib/transmitter/acceptor/AbstractAcceptorCache.java`
   - `RefreshListener.run()` (line 122): Log `transmitterTile.getBlockPos()`, `side`, and whether `markDirtyAcceptor` was called.
   - `getConnectedAcceptor(side)` (line 76): Log the return value (null vs handler class name) when `MekanismAPI.debug` is true.

2. `src/main/java/mekanism/common/lib/transmitter/acceptor/NetworkAcceptorCache.java`
   - `updateTransmitterOnSide()` (line 27): Log whether acceptor was added, removed, or unchanged, along with position and side.

3. `src/main/java/mekanism/common/content/network/transmitter/MechanicalPipe.java`
   - `pullFromAcceptors()` (line 75): Log drain simulate result (fluid type, amount) and whether transfer proceeded.

4. `src/main/java/mekanism/common/util/FluidUtils.java`
   - `canFill()` (line 129): Log handler class name and fill simulate result when `MekanismAPI.debug` is true.

## Acceptance Criteria

- With instrumentation active and `MekanismAPI.debug` enabled:
  - Placing a pipe next to a formed Coke Oven produces a log entry showing whether the capability was discovered.
  - Forming a Coke Oven next to an already-placed pipe produces a log entry showing the invalidation callback firing and the acceptor being added.
  - Confirming that a NORMAL-connected pipe does NOT call `pullFromAcceptors()` drain loop for that side (only PULL triggers active drain).
  - Setting a pipe side to PULL next to a Coke Oven produces log entries showing successful drain simulate/execute.
  - Placing a pipe next to a Tank valve produces log entries showing fill/drain capability checks with their results.

## Stop Condition

Stop once we can confirm or deny each of the top 3 hypotheses from the audit with log evidence from a running game. If all three are confirmed working, the issue is elsewhere (Railcraft-side capability registration). If any fail, we have a concrete Mekanism-side fix target.
