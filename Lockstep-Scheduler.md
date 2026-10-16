# Lockstep Scheduler (retired name)

This page described the dot-lockstep scheduler (`tick_one_dot()`), which was **retired in v2.0.0 "Timebase"** ([ADR 0029](https://github.com/doublegate/RustyNES/blob/main/docs/adr/0029-one-clock-every-cycle-timebase.md)).

The current model, one master clock with every CPU cycle clocked in two halves and the PPU caught up to each access, is described on the [[Scheduler]] page and specified in [`docs/scheduler.md`](https://github.com/doublegate/RustyNES/blob/main/docs/scheduler.md).
