# Project notes

## Known Bugs: default container color expectation — 2026-11-07

`default_encoder_omits_colr_box` expects the default AVIF to omit a colr
property, but the current serializer emits explicit nclx primaries 1,
transfer 13, matrix 6 and full range. The existing 10-bit depth assertion
passes. The full library run has 22 passes and this one failure.

An isolated control with archmage/macros/magetypes 0.9.30 and moxcms 0.9.1
fails the same omission assertion as the stable 0.9.31/0.9.2 graph, keeping
all other source and dependency versions fixed. This is not introduced by
those two releases. The source and expected behavior are retained pending
an owner decision between asserting the explicit metadata and restoring
omission in serialization. Do not weaken or remove the test automatically.
