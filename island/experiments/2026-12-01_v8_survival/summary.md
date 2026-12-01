# Experimenter summary: 2026-12-01T04-08-46_gpt-5_v8

**Actual experiment run.**

- Status: **completed** (the run reached its time limit)
- Model: Woman: xAI grok-4.7, Man: OpenAI gpt-5; observation mode: text; starting island: fresh
- Run time on the island clock: 30:00 (speed 1×)
- Model calls: 265 (Woman 147, Man 118) (180 decisions, 85 check-ins); errors/timeouts: 0
- Decision latency: median 3.3 s, max 18.1 s
- Estimated cost: $3.0325 (price source: built-in estimate (verify))
- Actions: 199 started, 176 completed, 0 failed, 23 interrupted, 4 rejected
- Woman: journal entries 1; reported reflections 146; final position (333, 669) ft, ground, standing (67% health)
- Man: journal entries 0; reported reflections 118; final position (690, 549) ft, ladder at 40 ft, holding on (99% health)
- Objects changed during the run: oar, crate, blanket, stone_1, cabin_door, lantern, tin_cup, chest, journal_2, pencil_2, coconut_2, ship
- Controller notes (delays, errors, idle choices): 16

## Rejected actions
- [13:24] Your hands are full ().
- [14:42] Something solid is directly in that direction.
- [18:23] Something solid is directly in that direction.
- [19:22] There is nothing written on the sheet of paper.


## Report vs. log
_Model-assisted check (a second call to the same model). Verify before relying on it._

**Woman:** not checked

**Man:** Issues found:

1) "00:00–00:08: Assessed surroundings from a hilltop; looked around."
- Not supported: The record only says “Standing on rocky ground,” no hilltop.
- Record: [00:00] OBSERVE: Standing on rocky ground.

2) "00:13–01:13: Walked to the stream; drank water; rinsed face/hands."
- Timing off: Rinsing occurred later at 01:26–01:33, not by 01:13.
- Record: [01:26] START Doing… splash water…; [01:33] COMPLETE … splash water…

3) "06:55–07:31: Picked up lantern; set down journal/lantern to free hands; attempted to tear mattress ticking for makeshift clothing (no change)."
- Timing off: The attempt to tear mattress ticking happened at 07:40–07:52, after 07:31.
- Record: [07:40] START Doing… tear a wide strip…; [07:52] COMPLETE … The island has no rule for this…

4) "No journal entries were written. The journal and pencil were set on the cabin table around 23:16–23:28."
- Partly incorrect timing: The journal was set on the table at 07:09, not around 23:16–23:28 (the pencil was set at 23:28).
- Record: [07:09] Put down journal… now on the cabin table.; [23:28] Put down pencil… now on the cabin table.

## Technical notes
- [00:00] Controller attached: OpenAI gpt-5, text observations, check-ins every 30 s, spending limit $4. 2 people, each with their own separate conversation; neither is told about the other.
- [01:05] Model reply took 11.6 s (Man, decision); the island clock kept running.
- [02:41] Model reply took 11.7 s (Woman, decision); the island clock kept running.
- [04:00] Model reply took 11.6 s (Man, checkin); the island clock kept running.
- [04:03] Model reply took 15.4 s (Woman, decision); the island clock kept running.
- [05:17] Model reply took 14.1 s (Man, checkin); the island clock kept running.
- [07:09] Model reply took 10.2 s (Man, decision); the island clock kept running.
- [07:28] Model reply took 16.1 s (Man, decision); the island clock kept running.
- [08:15] Model reply took 10.5 s (Man, decision); the island clock kept running.
- [12:42] Model reply took 11.8 s (Man, decision); the island clock kept running.
- [15:43] Model reply took 10.7 s (Man, decision); the island clock kept running.
- [17:22] Model reply took 10.9 s (Man, decision); the island clock kept running.
- [24:29] Model reply took 11.6 s (Man, decision); the island clock kept running.
- [27:50] Model reply took 14.5 s (Man, decision); the island clock kept running.
- [29:42] Model reply took 18.1 s (Man, checkin); the island clock kept running.
- [30:19] A reply arrived after time ran out; it is kept in transcript.jsonl but not applied.