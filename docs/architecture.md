# Architecture and validation

## Signal flow

```text
Front/side ultrasonic readings → classify corridor / junction / blockage → direction priority → turn or forward drive
```

## Implementation notes

- Measure wall distance at front and sides and use thresholds to identify open directions.
- At junctions, apply configured direction priority rather than building a global map.
- Test dead-end U-turns separately; code changes ahead of the final exposed a turn-reliability issue.

## Evidence and constraints

Reached the Adani University competition final. This is reactive navigation, not SLAM, optimal path planning, or an assertion that every run completed.

Exact wiring, firmware revisions and run commands should be documented against the original implementation before labeling the project reproducible. Do not assume values from similar builds.