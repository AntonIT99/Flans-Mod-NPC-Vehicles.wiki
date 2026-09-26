# Compatibility

## Supported target

- Minecraft 1.7.10 / Java 8 / Forge 1.7.10
- CustomNPC+ 1.11.1
- Flan's Mod 6.0.4 family
- Flan's Mod Ultimate Stability Edition 1.60
- inspected older and newer TAP-style forks

Use only one Flan implementation at a time and only one Wolff jar.

## OptiFine and Angelica

The renderer is designed to retain correct textures, transparency, animation and conservative off-screen visibility with either OptiFine or Angelica. They cannot be installed together; players choose one or use plain Forge.

Renderer performance varies by models and implementation. Use the built-in [Benchmarking](Benchmarking) commands for controlled comparisons instead of comparing the displayed F3 number alone.

## Flan fork differences

Compatibility adapters handle known differences in vehicle health/hitbox access, vectors and gun animation signatures. The code does not modify either Flan jar. Unknown future forks may still require a log and crash report for analysis.

## Dedicated servers

Client-only render and profiler classes are registered from the client proxy. Dedicated servers use common/server code without loading those client-only classes. Always test a new jar on a backed-up staging server before production use.

