---
name: delegation
description: Apply local delegation rules when changing state transitions or recovery.
---

# Delegation

A proposed pure state machine for assigning work and replaying decisions. The caller supplies time, authority, verified facts and durable storage.

Return the current status for a repeated work submission and the saved decision for a repeated event. Preserve report evidence even on rejection. Leave accounting, I/O and transport to the caller. Use neutral examples that stand alone.

Test the successful path, interruption and replay. Keep deterministic rules
independent of the host. Never contact a paid service for a test.
