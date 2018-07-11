# Task definition

Most ESCs have "autorotation bailout" mode. In this mode, slow start is disabled, and spool up happens very fast when the throttle hold is released. If this happens on the ground, [you might get lucky](https://www.youtube.com/watch?v=YOh9RTT802w), but most likely, this will result in a crash.

Need to configure the transmitter in such a way that an audible alarm is issued all the time while the autorotation bailout is active.

## Sequencers

### Q1
This sequencer is for [[Throttle Hold Release Delay]].

* Time/value: 0% @0.0s, 100% @2.0s onward.
* Overwrite channel: `Armed`
* Type of path: asymmetrical
* Cycling: no
* Always finish sequence: no

### Q2

* Time/value: 100% from @0.0s to @5.1s, then 0%
* Overwrite channel: 14
* Type of path: asymmetrical
* Cycling: no
* Always finish sequence: no

## Logical switches

### L1 `Hot`

`Q1` _AND_ Throttle Hold in "fly" position

### L2 'AR Hot'

`Q2` _AND_ Throttle Hold in "hold" position

## Sounds on event

### Q1: `hot.wav`, no delay, no repeat
### Q2: `bailout.wav`, no delay, repeat

NOTE: choose a bailout alarm that will not drown the rotor sound, you definitely want to hear your rotor while autorotating.

This solution [was originally published on 2015-10-12 on helifreak.com](https://www.helifreak.com/showthread.php?t=716686).