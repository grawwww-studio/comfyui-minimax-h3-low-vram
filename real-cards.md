# My own runs on real cards

I rented these cards by the hour on Runpod, one at a time, with 17 to 29 GB of system RAM and no screen connected.
ComfyUI 0.49.3, the same files and switches as the workflows here: int8 model, 4-step LoRA, sparse attention.
Every time is a first run: ComfyUI had just started and read the files from disk. A second clip is usually quicker.

## RTX 3070, 8 GB (0.14 USD an hour)

| Size of the clip | Length | How | Time | Clips |
|---|---|---|---|---|
| 832x480 | 6 s (141 frames) | drawn at this size | 1:20 to 1:28 | 4 |
| 832x480 | 10 s (243 frames) | drawn at this size | 2:09 to 2:10 | 2 |
| 832x480 | 15 s (362 frames) | drawn at this size | 2:57 to 3:04 | 4 |
| 1344x768 | 6 s (141 frames) | drawn at this size | 2:48 to 3:04 | 3 |
| 1344x768 | 10 s (243 frames) | drawn at this size | ran out of memory after 1:18 | 0 |
| 1344x768 | 6 s (141 frames) | drawn at 672x384, doubled with RelayVSR | 1:22 to 1:30 | 2 |
| 1344x768 | 15 s (362 frames) | drawn at 672x384, doubled with RelayVSR | 2:29 | 1 |
| 768x1344 | 15 s (362 frames) | drawn at 384x672, doubled with RelayVSR | 2:28 | 2 |

## RTX 4070 Ti, 12 GB (0.20 USD an hour)

| Size of the clip | Length | How | Time | Clips |
|---|---|---|---|---|
| 832x480 | 6 s (141 frames) | drawn at this size | 0:51 | 2 |
| 832x480 | 10 s (243 frames) | drawn at this size | 1:14 | 1 |
| 832x480 | 15 s (362 frames) | drawn at this size | 1:44 | 1 |
| 1344x768 | 6 s (141 frames) | drawn at this size | 1:44 to 1:48 | 2 |
| 1344x768 | 10 s (243 frames) | drawn at this size | 3:03 | 1 |
| 1344x768 | 15 s (362 frames) | drawn at this size | 4:37 to 4:44 | 2 |
| 1344x768 | 15 s (362 frames) | drawn at 672x384, doubled with RelayVSR | 1:38 | 1 |

## RTX 5080, 16 GB (0.40 USD an hour)

| Size of the clip | Length | How | Time | Clips |
|---|---|---|---|---|
| 832x480 | 6 s (141 frames) | drawn at this size | 0:38 to 0:47 | 2 |
| 832x480 | 10 s (243 frames) | drawn at this size | 0:53 | 1 |
| 832x480 | 15 s (362 frames) | drawn at this size | 1:14 | 1 |
| 1344x768 | 6 s (141 frames) | drawn at this size | 1:13 to 1:18 | 2 |
| 1344x768 | 10 s (243 frames) | drawn at this size | 2:11 | 1 |
| 1344x768 | 15 s (362 frames) | drawn at this size | 3:17 to 3:27 | 2 |
| 1920x1088 | 10 s (243 frames) | drawn at this size | 5:00 | 1 |
| 1344x768 | 15 s (362 frames) | drawn at 672x384, doubled with RelayVSR | 1:14 | 1 |
