# Autonomous Maze-Solving Robot

Reactive wall sensing and junction decisions on a differential-drive competition robot.

**Technical study** · Ultrasonic, motion control

## Scope and contribution

Competition differential-drive build for walled-maze navigation.

## System architecture

```text
Front/side ultrasonic readings → classify corridor / junction / blockage → direction priority → turn or forward drive
```

## How it was built and checked

1. Measure wall distance at front and sides and use thresholds to identify open directions.
2. At junctions, apply configured direction priority rather than building a global map.
3. Test dead-end U-turns separately; code changes ahead of the final exposed a turn-reliability issue.

## Results and limitations

Reached the Adani University competition final. This is reactive navigation, not SLAM, optimal path planning, or an assertion that every run completed.

## Contents

| Path | Purpose |
| --- | --- |
| [`docs/architecture.md`](docs/architecture.md) | Engineering details and validation boundary |
| [`media/README.md`](media/README.md) | Project-specific evidence index |

**Source status:** This is a project write-up. The original implementation has not been verified for public release, so this repository does not provide flashable firmware or runnable source.
