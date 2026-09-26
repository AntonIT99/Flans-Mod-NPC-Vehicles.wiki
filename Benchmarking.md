# Benchmarking

Reports are written to:

```text
.minecraft/logs/wolff-benchmarks/
```

## Client rendering

```text
/wolffbenchmark
/wolffbenchmark 30 angelica-scene-a
/wolffbenchmark 30 5 optifine-scene-a
/wolffbenchmark status
/wolffbenchmark stop
/wolffbenchmark mark scene-a
```

Syntax: `/wolffbenchmark [seconds 1-600] [warmup 0-60] [label]`. Defaults are 30 seconds measurement and 5 seconds warmup.

The client report measures real frame intervals with `System.nanoTime()`, rendered Wolff vehicles, rendered humanoid CustomNPCs, Wolff model CPU time and available ModelRendererTurbo/display-list counters. It writes an authoritative text report, per-frame CSV and cumulative summary CSV.

## Server AI and pathfinding

```text
/wolffserverbenchmark
/wolffserverbenchmark 30 5 combat-scene-a
/wolffserverbenchmark status
/wolffserverbenchmark stop
```

The server report measures TPS/MSPT, CustomNPC update time, ground/flying path searches and progressive target searches. It can run on an integrated or dedicated server.

Client and server benchmarks may run at the same time. Their timers measure different work: a client run aborts on pause/focus loss to avoid misleading FPS, while server wall time continues independently. In singleplayer both threads compete for the same machine, so simultaneous results include that contention.

## Fair comparisons

Keep the same world, camera, NPC/vehicle count, target positions, resolution, render distance, graphics, FPS cap, VSync, shaders, ranges and test duration. Do not pause. Repeat each case, and compare only COMPLETE runs with similar work counts and visible entities.

For server results, compare MSPT/p95/p99/worst and path-search counts—not only TPS. For client results, compare average FPS, 1%/0.1% lows, p99 frame time, rendered counts and model time.

