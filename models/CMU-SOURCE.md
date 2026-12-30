Movements recorded by the CMU Graphics Lab Motion Capture Database, put on the game's skeleton by
`tools/retarget-cmu.mjs`. Take names are subject_number, times are seconds within the take.

`sneak.bin` (walking and waiting on bent knees), 30 frames a second
- creep: 136_09, 3.73-5.03
- lurk: 139_34, 3.35-5.5, there and back

`run.bin` (one cycle of two steps each), 60 frames a second, soles set on the ground (`:run`)
- jogA: 16_36, 0.333-1.108
- jogB: 35_18, 0.633-1.417
- jogC: 104_04, 0.567-1.392
- jogD: 02_03, 0.442-1.233
- runA: 16_46, 0.383-1.058
- runB: 09_01, 0.4-1.133
- runC: 104_48, 0.25-0.967
- runD: 35_24, 0.183-0.925

`dance.bin` (couples recorded together, a whole number of bars each; tools/retarget-dance.mjs)
- basicA-C, turnA-C: takes of subjects 60 and 61

The data used in this project was obtained from mocap.cs.cmu.edu. The database was created with funding from
NSF EIA-0196217. It is free to use, also commercially.
