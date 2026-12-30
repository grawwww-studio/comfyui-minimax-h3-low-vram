### 8 GB and less

| Card | PC memory, system | Clip | Settings | Time | Finished? | Owner |
|---|---|---|---|---|---|---|
| 3070 Laptop 8 GB | 32 GB, Win 11 | 832x480x121f | 8 steps, int8 + turbo v4 LoRA, sparse attention + 2 KJNodes memory nodes, --lowvram --reserve-vram 1.0, ComfyUI 0.44 | 2:11 | yes | [BareVRAM](https://github.com/barevram/workflows/tree/main/EP001_LTX25_vs_MiniMax_H3), 2026-11-27 |
| 3070 Laptop 8 GB | 32 GB, Win 11 | 1280x704x121f | 8 steps, int8 + turbo v4 LoRA, sparse attention + 2 KJNodes memory nodes, --lowvram --reserve-vram 1.0, ComfyUI 0.44 | 5:22 | yes | [BareVRAM](https://github.com/barevram/workflows/tree/main/EP001_LTX25_vs_MiniMax_H3), 2026-11-27 |
| 3070 Laptop 8 GB | 32 GB, Win 11 | 1280x704x241f | 8 steps, int8 + turbo v4 LoRA, sparse attention + 2 KJNodes memory nodes, --lowvram --reserve-vram 1.0, ComfyUI 0.44 | 13:08 | yes | [BareVRAM](https://github.com/barevram/workflows/tree/main/EP001_LTX25_vs_MiniMax_H3), 2026-11-27 |
| 3070 Laptop 8 GB | 32 GB, Win 11 | 1920x1088x121f | 8 steps, int8 + turbo v4 LoRA, sparse attention + 2 KJNodes memory nodes, --lowvram --reserve-vram 1.0, ComfyUI 0.44 | 71:15 | yes, page file thrashing | [BareVRAM](https://github.com/barevram/workflows/tree/main/EP001_LTX25_vs_MiniMax_H3), 2026-11-27 |
| 3070 Laptop 8 GB | 16 GB (16 of 32 locked), Win 11 | 832x480x121f | 8 steps, int8 + turbo v4 LoRA, sparse attention + 2 KJNodes memory nodes, --lowvram --reserve-vram 1.0, ComfyUI 0.44; 218 GB read from the SSD for one clip | 2:27 | yes | [BareVRAM](https://github.com/barevram/workflows/tree/main/EP002_The_RAM_Wall), 2026-11-29 |
| 3060 Ti 8 GB | 16 GB, Win 11 | 960x544: 3 / 6 / 10 s | 10 steps («hybrid»), int8, --disable-pinned-memory | 2:39 / 5:17 / 9:29 | yes; the 6 s clip run twice, 5:15 and 5:17 | [Stuubzzz](https://www.youtube.com/watch?v=aJg7XkINsac), 2026-11-03 |
| 3060 Ti 8 GB | 16 GB, Win 11 | about 0.5 MP, 6 s | PDMD + H3 cache + int8 VAE | 2:04 | yes | [Stuubzzz](https://www.youtube.com/watch?v=KbxkwbKhP08), 2026-11-15 |
| 3060 Ti 8 GB | 16 GB, Win 11 | 1344x768, 6 s | PDMD / hybrid / 20 steps | 5:29 / 12:26 / 23:08 | yes | [Stuubzzz](https://www.youtube.com/watch?v=aJg7XkINsac), 2026-11-03 |
| 3060 Ti 8 GB | no data | 768x512x73f | 20 steps, sampling only: w6a8 / int8 / GGUF Q4 | 3:44 / 4:11 / 6:54 | yes | [IHaBiS](https://huggingface.co/IHaBiS/MiniMax-H3-FITQ), 2026-12-13 |
| 4060 8 GB | 32 GB | 0.4 MP, 6 s / 10 s | int8 + 8-step LoRA | 4:41 / 7:46 | yes | [Fain](https://www.youtube.com/watch?v=IRwzb2W9bCc), 2026-09-19 |
| 4060 8 GB | 32 GB | 0.6 MP: 3 / 5 / 9-10 / 14 s | Pika H3 Flex, 6 steps, no H3 upscaler | 2:26 / 3:42-3:44 / 7:50-9:34 / 14:19 | yes, nine runs (table on screen at 6:30; Task Manager shows 8.0 GB) | [Fain](https://www.youtube.com/watch?v=X5JDsP4KRMM&t=384), 2026-11-17 |
| 5060 Laptop 8 GB | 32 GB | 0.2 / 480p / 0.7 / 0.9 MP, 10 s | turbo LoRA, 8 steps | 8:00 / 12:16 / 21:13 / 37:51 | yes | [Tensor Alchemist](https://www.youtube.com/watch?v=hyp3YVQ5VUE), 2026-11-19 |
| 5060 Laptop 8 GB | 32 GB | 1 MP, 10 s | turbo LoRA, 8 steps | - | no: out of memory | [Tensor Alchemist](https://www.youtube.com/watch?v=hyp3YVQ5VUE), 2026-11-19 |
| 5060 Laptop 8 GB | 32 GB | 540p, 15 s | TaoMate, 3 steps, int8 VAE | 7:28 | yes | [Tensor Alchemist](https://www.youtube.com/watch?v=-LX9ZCk-3tI), 2026-09-17 |
| 5060 Laptop 8 GB | 16 GB, Win 11 | 768x1024, 10 s | 20 / 8 / 4 steps, --disable-pinned-memory | 34-44 min / 14:18 / ~9 min | yes, after a restart | [FlowForge](https://github.com/FlowForgeLabAi/MiniMax-H3-8GB-Workflows), 2026-09-19 |
| 5060 Laptop 8 GB | no data, Windows | no data | int8, 20 steps, 0.4x | stopped at step 11, 29:23 | no: hostbuf_file_reader_read failed | [WakapatYT](https://github.com/Comfy-Org/ComfyUI/issues/16842), 2026-10-07 |
| 5070 Laptop 8 GB | ~32 GB | 1344x768x124f | FL2VA v1.0 LoRA, 8 steps | 9:02 (text) / 10:32 (2 frames) | yes | [win520-1206](https://github.com/win520-1206/ComfyUI-H3-LowVRAM-Workflows), 2026-12-22 |
| 5070 Laptop 8 GB | 16 GB, NVMe | 1344x768x124f, silent | own engine, 4 steps | 9:08 | yes | [Elain-bit](https://github.com/Elain-bit/H3-LowVRAM), 2026-12-25 |
| 5050 Laptop 8 GB | 16 GB + 64 GB page file | 864x480 / 1344x768, 5.2 s | 20 steps | 11:48 / 36:42 | yes | [zth464204365](https://github.com/zth464204365/minimax-h3-low-vram-video), 2026-08-12 |
| 4060 Laptop 8 GB | no data | 832x480, 5 s | own engine, 4 / 8 steps | 2:39 / 4:30 (the second not in the README) | yes | [quifox](https://github.com/quifox/H3-Turbo-Runtime), 2026-11-22 |
| 4060 Laptop 8 GB | 24 GB | 0.5 MP, 6 s, plus 1.5x second pass | ComfyUI 0.48, no LoRA | 8:16 | yes | [jiechengmingrin-droid](https://github.com/jiechengmingrin-droid/ComfyUI-MiniMaxH3-Opt), 2026-12-15 |
| 4060 8 GB | 32 GB, Win 10 | 1088x1920, 5 s | WanGP, two phases | 14:24-15:36 | yes | [avictrinesolucao-hub](https://github.com/avictrinesolucao-hub/LowVRAMnoProblem), 2026-12-04 |
| 4060 8 GB | 32 GB, Windows | 608x352, 4 s / 15 s | w4a8 «Tiny» + 4B encoder, --lowvram | 1:07 / 4-4:30 | yes | [科技lion](https://www.youtube.com/watch?v=98BZ8tIZEPg), 2026-12-08 |
| 4060 8 GB | 32 GB, Windows | 832x1216, 10 s | w4a8 «Tiny» + 4B encoder, --lowvram | 0 of 16 steps in 9 min | no: stall, 7.6 of 8 GB | [科技lion](https://www.youtube.com/watch?v=98BZ8tIZEPg), 2026-12-08 |
| 3050 8 GB | no data | 768p, 5 s | pi-H3 with DWD, 4 steps | 4:40 | yes | [Smart Vision](https://www.youtube.com/watch?v=Ttuw-LbBi4Q), 2026-11-29 |
| 3050 8 GB | 32 GB, PCIe 3.0, Win 11 | 960x544, five clips | int8 Ref2VA, 20 steps: ComfyUI 0.46 / tela | 186 / 119 min for the five | yes | [ijenhuang](https://www.youtube.com/watch?v=r67MydkNJbQ), 2026-12-16 |
| 3050 8 GB | 16 GB DDR3 | 8 s / 15 s, size no data | 4-bit + 4B encoder + turbo LoRA | ~17 / ~19 min | yes | [ИИ без хайпа](https://www.youtube.com/watch?v=t8OjZHU7QvI), 2026-12-26 |
| 4060 8 GB | 16 GB, Linux | no data | w4a8 + sparse attention, compiler on | - | no: OOM; yes after PR #16148 | [bhusann](https://github.com/Comfy-Org/ComfyUI/issues/16150#issuecomment-5561108084), 2026-09-06 |
| 4060 Laptop 8 GB | 64 GB | 5 s, official workflow | 4 or 8 steps; 55-60 GB of RAM in use | 6-10 min | yes | [@mau7421-m1s](https://www.youtube.com/watch?v=iprgDi1Eq98&lc=Ugwi4ZuOgnUQ04P9KAB4AaABAg.Ad6hy8hSGuHAem1f2qpBFh), 2026-12-23 |
| 4070 8 GB | 96 GB | 10 s, size no data | 3 / 6 steps | 5-6 / ~12 min | yes | [@ReflexBliss](https://www.youtube.com/watch?v=iprgDi1Eq98&lc=Ugz_Fha8vWnXuUVZ76t4AaABAg.Ac40lrpaX5VAc7dROX8IMw), 2026-10-19 |
| 5060 8 GB | no data | 0.5 MP, 8 s, video reference | no data | 30 min | yes; 0.8 MP out of memory | [@rednaxela_x](https://www.youtube.com/watch?v=Rt_X0STyIZc&lc=UgyKoWO4FQlxGkJEfmd4AaABAg), 2026-11-05 |
| 4050 6 GB | 16 GB | 0.2 / 0.4 MP, 5 s | 4 steps | 1:20 / 2:40 | yes | [@Shahafys](https://www.youtube.com/watch?v=UBgrzyj1sfg&lc=UgzGG_nn6fbPTKoXXOF4AaABAg.AcJ3T-Z1QplAcRh0ua25e4), 2026-10-26 |
| 4050 Laptop 6 GB | no data | 0.8 MP, 5 s | 4 steps | ~8:20 | yes; the latent upscaler hung | [rththr](https://huggingface.co/LBH-123-AI/Minimax_h3_latent_Upscaler/discussions/12), 2026-08-21 |
| 3060 Laptop 6 GB | 16 GB | 0.8 MP, 5 s | 8-step LoRA / without it | 14 / 30 min | yes | [@vs3228](https://www.youtube.com/watch?v=IRwzb2W9bCc&lc=Ugyd45vRfnxG-7WYcKV4AaABAg), 2026-09-19 |
| 3060 6 GB | 16 GB | 40 s in chained shots, 0.5 MP, then 2x upscale | 8-step fused int8 | «a bit more of an hour» | yes | [AmberNova Studio](https://www.youtube.com/watch?v=iprgDi1Eq98&lc=Ugxv3sLsfn1JZPra7fZ4AaABAg.AcDcFhV2pV_AcDmhVX0G6Q), 2026-10-21 |
| 3060 6 GB | 16 GB | 40 s, chained | no data | ~107 min | yes | [CG Pixel](https://www.youtube.com/watch?v=85XQ_xcWX7U), 2026-09-23 |
| 3050 6 GB | no data | 0.4 MP, 10 s | no data | 3 h 33 min | yes | [@sharadsharma4782](https://www.youtube.com/watch?v=iprgDi1Eq98&lc=Ugz_Fha8vWnXuUVZ76t4AaABAg), 2026-10-17 |
| 3050 Laptop 4 GB | no data | 640x384x243f | FITQ files, 20 steps, --use-ck-attention --reserve-vram 1.6 | 21:16 | yes, peak 2.25 GB | [IHaBiS](https://huggingface.co/IHaBiS/MiniMax-H3-FITQ), 2026-12-12 |
| 3050 Ti Laptop 4 GB | 32 GB | 0.4 / 0.7 MP, 5 s | w6a8 + w4a8 encoder + int8 VAE, 8-step LoRA | 6 / ≤15 min | yes | [@vii2903](https://www.youtube.com/watch?v=eB1tKTlqeFE&lc=UgyzOjjUl9sS4GyWxBl4AaABAg.AeA6ude-aOSAeD3RuYQb1d), 2026-12-09 |
| 5050 8 GB | no data | 1408x832x362f, sound | Ref2VA int8, half-size draft at 704x416 in 4 steps, latent x2 upscaler, 3 steps more with the H3-Optimizations nodes | 12:39 | yes | [True Visuals](https://www.youtube.com/watch?v=IxQRYTkpH_4), 2026-12-25 |
| 5050 8 GB | no data | 1408x832x362f, sound | Singularity V1.3 int8, half-size draft in 6 steps, latent x2 upscaler, 1 step more | 9:32 | yes | [True Visuals](https://www.youtube.com/watch?v=IxQRYTkpH_4), 2026-12-25 |
| 5050 8 GB | no data | 704x416, 15 s | the A40 workflow with turbo on and the second pass off | 7:36 | yes | [True Visuals](https://www.youtube.com/watch?v=IxQRYTkpH_4&lc=UgzW1yfokO3vFz-BfOF4AaABAg.AesNIew_5hgAesjNrtjX_w), 2026-12-26 |
| 5050 8 GB | no data | 1920x1088x124f | Singularity V1.3 / V3, half-size draft in 6 steps, latent x2 upscaler, 1 step more | about 6:39 / 6:36 | yes | [True Visuals](https://www.youtube.com/watch?v=Ov9iSZEJp8Q), 2026-12-21 |
| 5060 Ti 8 GB | no data | 1408x832x362f / 1536x896x362f / 1792x1024x243f | the A40 workflow, --lowvram | about 7 / 14 / 7.5 min | yes; the second one «starts to spill» | [True Visuals](https://github.com/shisa84/ComfyUI-Workflows/blob/main/MMH3/MiniMax-H3_8GB_TV_v1.0.json), 2026-12-25 |
| 5060 Ti 8 GB | no data | 1920x1088x243f | the A40 workflow, --lowvram | - | no: stall on the first step of the second pass, 55-65 W | [True Visuals](https://github.com/shisa84/ComfyUI-Workflows/blob/main/MMH3/MiniMax-H3_8GB_TV_v1.0.json), 2026-12-25 |
| 5060 Ti 8 GB | no data | 1920x1088x243f / 1536x896x362f | the A41 workflow (Singularity V1.3), --lowvram | about 8.5 / 6.5 min | yes; 15 s at 1080p stalls, about 35 W | [True Visuals](https://github.com/shisa84/ComfyUI-Workflows/blob/main/MMH3/Singularity_v1.3_8GB_TV_v1.0.json), 2026-12-25 |
| 5060 Ti 8 GB | no data | 1216x672x119f, character swap | Swap Pro, one pass: turbo / no turbo / Singularity | about 4 / 14.5 / 3.6 min | yes | [True Visuals](https://www.youtube.com/watch?v=av_Nvmgolgg), 2026-12-05 |
| not named 6 GB | 64 GB | 0.98 MP, 14 s | tela 0.5.25 in ComfyUI, windowed mode, Spark + Spectral | 10:00 | yes; no longer after the update to 0.6.1 | [MaxSMR-01](https://github.com/MieMieeeee/ComfyUI-Mie-Tela/issues/84#issuecomment-8123943210), 2026-12-27 |
| 4050 Laptop 6 GB | 16 GB | 1.0 MP, 10 s | streamed attention, a draft change to H3-Optimizations | about 210 s a step | yes, slowly; out of memory in the standard mode, and one test looked corrupted | [Pizzawookiee](https://github.com/Zironic/H3-Optimizations/pull/26), 2026-08-24 |
| 5060 8 GB | no data | 1 MP, 8 s, character swap | BFS v1.1 DMD | 51 min | yes | [@rednaxela_x](https://www.youtube.com/watch?v=av_Nvmgolgg&lc=UgzRxmdpDaN_6I3nDnd4AaABAg), 2026-12-09 |
| 4060 Laptop 8 GB | no data, Windows | 1280x704x124f / 576x1024x124f / 480x832x260f | w4a8, sparse attention; the first two with a 1080p upscale | 6.5-7.8 / 4.3 / 9.6 min | yes; 576x1024x260f crawled for more than 54 min | [whiteshape](https://github.com/whiteshape/open-shortdrama-8gb), 2026-12-13 |
| not named 8 GB | no data | 800x448x226f, with its own sound file | tela 0.5.1 / 0.5.8, int8, 8 steps | 3:42 / 3:23 | yes; the faster version made faces softer | [a13185250919](https://github.com/sfumato-ai/tela/issues/165#issuecomment-7511242035), 2026-12-08 |
| 3070 Laptop 8 GB | 16 GB, Windows | 736x416x39f, ControlNet | tela 0.5.24, 8 steps | 6:06 | yes; 56 frames or more are refused before starting | [xsqff-svg](https://github.com/sfumato-ai/tela/issues/465), 2026-12-18 |
| 3070 8 GB | 64 GB, Linux | 864x480x124f / 864x480x243f / 960x544x124f | Unsloth Studio, int8, 20 steps, no turbo | 3:25 / 7:55 / 4:04 | yes; with GGUF Q3 the first clip took 8:58. 1344x768x124f is refused before starting | [danielhanchen (Unsloth)](https://github.com/unslothai/unsloth/pull/25915), 2026-12-24 |
| 3070 8 GB | 40 GB | 864x480x277f | turbo LoRA, 8 steps, 2 KJNodes memory nodes | 5:34-5:37 | yes | [kkqiu007](https://github.com/kkqiu007/ComfyUI_Marquee_Director), 2026-12-28 |
| 4060 Ti 8 GB | no data | 896x672x124f | int8 + pi-H3, 2 steps | 3:00-3:15 | yes | [asmdeus13](https://github.com/asmdeus13/h3-8g-int8), 2026-11-27 |
| 3050 8 GB | 32 GB DDR4 | 960x544 / 1056x608 / 1152x640, all 158f | Ref2VA int8 + turbo LoRA, 6 steps, 2 KJNodes memory nodes | 5:26 / 6:59 / 8:31 (means of 6, 5 and 4 runs) | yes; one later run took 2.2 times as long, with the RAM full | [0937BOY](https://github.com/0937BOY/minimax-h3-8gb-benchmark), 2026-11-11 |
| 2060 Laptop 6 GB | 32 GB DDR4 | 640x384x124f | a tela port for this card, w4a8, 6 steps | 1:54, or 2:22 with a new prompt | yes | [wawo-123](https://github.com/sfumato-ai/tela/issues/71#issuecomment-7475802721), 2026-12-07 |

### 12 GB

| Card | PC memory, system | Clip | Settings | Time | Finished? | Owner |
|---|---|---|---|---|---|---|
| 3060 12 GB | 32 GB, Win 11, NVMe | 864x480x124f | int8 + turbo LoRA, 8 steps, --use-ck-attention | 2:27-2:41 | yes | [the_frizzy1](https://github.com/Thefrizzy1/The_frizzy1-Workflows/tree/main/workflows/minimax/h3-ultimate-12gb), 2026-12-04 |
| 3060 12 GB | 32 GB, Win 11, NVMe | 1280x736x124f | int8 + turbo LoRA, 8 steps, --use-ck-attention; pi-H3 at 4 steps | 6:28-6:43; 3:07-3:14 | yes | [the_frizzy1](https://github.com/Thefrizzy1/The_frizzy1-Workflows/tree/main/workflows/minimax/h3-ultimate-12gb), 2026-12-04 |
| 3060 12 GB | 32 GB, Win 11, NVMe | 0.9 MP, 20 s in clips | turbo | ~47 min | yes | [the_frizzy1](https://www.youtube.com/watch?v=bGTv9fySBck), 2026-12-21 |
| 3060 12 GB | no data | 864x480, 5 s | turbo LoRA, 8 steps, int8 VAE | 4:30 | yes | [LabMike3D](https://huggingface.co/Comfy-Org/MiniMax-H3/discussions/35), 2026-08-06 |
| 3060 12 GB | 40 GB, Win 11 | 832x480x124f | w4a8 + turbo LoRA, 8 steps | 11:57-14:38, mean of six 13:16 | yes | [The Logic Room](https://www.youtube.com/watch?v=2VpmnrZtBPM), 2026-10-12 |
| 3060 12 GB | 32 GB | 576x576, 5 s | Forge Neo, turbo LoRA | 2:30 | yes | [cepc2003-hub](https://github.com/Haoming02/sd-webui-forge-classic/issues/1380#issuecomment-6020642262), 2026-10-06 |
| 3060 12 GB | 32 GB, Ubuntu | 960x544 → 1920x1088, 10 s | Ref2VA int8, 6 steps + upscale pass, ComfyUI 0.48 | 9:35-9:44 | yes | [PlotUncovered](https://www.youtube.com/watch?v=DX_2L7eZQj8), 2026-12-18 |
| 3060 12 GB | 32 GB | 1280x768x600f in one pass | DMAD, 4 steps | 22:27 | yes; ~720f stalled, no error | [邵雲壹](https://www.youtube.com/watch?v=xXHysC6uQhI), 2026-10-20 |
| 3060 12 GB | 32 GB | 2336x1312x243f | Ref2VA int8 + DMAD, 4 steps, sparse attention | 33:10 | yes | [邵雲壹](https://www.youtube.com/watch?v=ojkMe6DzNTw), 2026-10-27 |
| 3060 12 GB | no data | 0.4 / 0.7 MP, 6 s | no data | ~2:10 / ~4 min | yes | [@amorgan5844](https://www.youtube.com/watch?v=g2gZ5gaELwY&lc=UgwJ3igxkJ37R8JCPnl4AaABAg.Ae4WkE7ycQCAe9ej4GbbO_), 2026-12-08 |
| 3060 12 GB | 32 GB, NVMe | the_frizzy1's workflow, unchanged | turbo | 10-12 min (the video says ~72 s) | yes, slow | [@Datadynamo-v1j](https://www.youtube.com/watch?v=hwU46k3hIuQ&lc=UgynLog2aAamGfjwB-h4AaABAg), 2026-12-22 |
| 3060 12 GB | 16 GB | ~2 s, size no data | 4 steps, ~73 s a step | 4:52 | yes | [@Adam_sallsa](https://www.youtube.com/watch?v=ZVo_WNnW3rc&lc=UgzTrSPiAtmpAoQZjqx4AaABAg.AduZ4Hpl3TIAdujqK1YHUz), 2026-12-02 |
| 3060 12 GB | no data | 0.98 MP, 5 s | no data | 18 min | yes | [@Игорь-д2ф-в5в](https://www.youtube.com/watch?v=YWRwlfcW_qc&lc=UgyKAoQlIS_pt8Rfwod4AaABAg), 2026-10-07 |
| 3060 12 GB | no data, Linux | 1344x768x362f | FastH3 templates, ComfyUI 0.45 | no data | from text yes; from a picture or a reference no, four times: VRAM grow failed; yes with --async-offload 1 (steps 10-13 % slower) | [judiazm](https://github.com/Comfy-Org/ComfyUI/issues/17702), 2026-11-11 |
| 3060 12 GB | 32 GB, Win 10 | 1080p, 10 s, second pass | 7 steps | 2 h 13 min, 0 steps | no: stall, 67-90 W | [askules](https://github.com/Comfy-Org/comfy-aimdo/issues/147), 2026-12-10 |
| 3060 12 GB | 32 GB, Win 10 | 1080p, 10 s, second pass, 141 frames in context windows | context windows | 2:52:44 | yes, 136 W | [askules](https://github.com/Comfy-Org/comfy-aimdo/issues/147#issuecomment-7674912780), 2026-12-13 |
| 4070 12 GB | no data | 1.0 MP, 10 s / 0.7 MP, 15 s | fused turbo int8 | ~10 / ~16 min | yes | [胡同学_168](https://www.youtube.com/watch?v=5oV69a7uGTY), 2026-09-09 |
| 4070 SUPER 12 GB | 32 GB, Win 11 | 768² / 864² x362f | Ref2VA int8, 8 steps | 7:08 / 10:30 | yes, 258 W | [KuraiYonaka](https://github.com/Comfy-Org/comfy-aimdo/issues/148), 2026-12-11 |
| 4070 SUPER 12 GB | 32 GB, Win 11 | 896² x362f (+7.5 % pixels) | Ref2VA int8, 8 steps | first step 181 s, not 81 | no: slowed to a crawl, 148 W; the owner stopped it | [KuraiYonaka](https://github.com/Comfy-Org/comfy-aimdo/issues/148), 2026-12-11 |
| 4070 Super 12 GB | Win 11 | no data | no data | 20 min to 2 h+ | no: stall, ~59 W | [sugarkrill](https://github.com/Comfy-Org/comfy-aimdo/issues/128), 2026-10-22 |
| 4070 12 GB | 48 GB, Win 11 | template, tested with int8 and nvfp4 | 20 steps, ComfyUI 0.33 | 0 of 20, for ever | no: stall | [Milor123](https://github.com/Comfy-Org/ComfyUI/issues/15628), 2026-08-14 |
| 4070 Ti 12 GB | no data | 1344x768 / 1888x1056, 5 s | pi-H3 | 4:24 / 10:24 | yes | [@Nicetiga](https://www.youtube.com/watch?v=eB1tKTlqeFE&lc=UgxHWodvOh-Ucbo-g254AaABAg), 2026-12-07 |
| 5070 Ti Laptop 12 GB | 32 GB | same clip three ways | default / + kitchen / + Spectrum | 6:06 / 4:33 / 3:33 | yes | [@АлексейРушников-я4я](https://www.youtube.com/watch?v=aJg7XkINsac&lc=UgyH3WN0-3m_JUDs3t14AaABAg), 2026-11-23 |
| 5070 12 GB | 32 GB | over 5 s, size no data | no data | - | no: always runs out of memory | [@hedisurfer](https://www.youtube.com/watch?v=ZVo_WNnW3rc&lc=Ugz07IquvtabVtGMyzl4AaABAg.AdqkQAqDGb9AdriBE6ylFA), 2026-12-01 |
| Arc B580 12 GB | 32 GB | 864x480x362f, reference | 8 steps, --disable-fast-disk | 10:36 | yes; DEVICE_LOST without the flag | [ayi3030](https://github.com/Comfy-Org/ComfyUI/issues/16415#issuecomment-5971365672), 2026-10-03 |
| 4070 12 GB | 32 GB, Win 11 | 1344x768x362f | tela 0.5.25, Ref2VA int8 + Pika Flex, 6 steps, Spark | 8:49 | yes; on 0.5.26 four of five failed at the end for lack of RAM | [stephonye](https://github.com/sfumato-ai/tela/issues/497), 2026-12-20 |
| 3060 12 GB | no data, Windows | 768p, 8 s | pi-H3, 4 / 2 steps | 6:44 / 4:22 | yes | [pixelaigc](https://github.com/pixelaigc/ComfyUI-MiniMax-H3-pi-H3-Workflow), 2026-12-10 |
| 3060 12 GB | 32 GB, Windows | 1280x720x107f | Ref2VA int8 + turbo LoRA, 8 steps, ComfyUI 0.46.3 | 10:45 | yes, one cold run | [simonzhang-film](https://github.com/simonzhang-film/minimax-h3-comfyui-workflows/blob/main/benchmarks/rtx3060-1ref/README.md), 2026-12-19 |
| 3060 12 GB | no data | 960x544, 10 s | tela in ComfyUI / the owner's usual way | about 9 / 12 min | yes | [@PrometheusApollo](https://www.youtube.com/watch?v=NV93OD3LEsg&lc=Ugx3QzOL_lEG70F0FlN4AaABAg), 2026-12-07 |
| 4070 SUPER 12 GB | no data | 672x992x192f | tela, w4a8, 20 steps, no turbo, three ways of loading | 7:06 to 8:49 | yes | [loootte](https://github.com/sfumato-ai/tela/pull/416), 2026-12-16 |
| 3060 12 GB | no data, Linux | 864x480x56f | tela 0.6.1, turbo, 8 steps: automatic / 10 GB budget | 1:00 / 0:45 (medians, warm) | yes | [nabe2030](https://github.com/sfumato-ai/tela/issues/574), 2026-12-26 |

### 16 GB

| Card | PC memory, system | Clip | Settings | Time | Finished? | Owner |
|---|---|---|---|---|---|---|
| 5060 Ti 16 GB | 64 GB | 0.98 MP, 15 s | default template: 8-step LoRA / 4-step LoRA + sparse attention | 54 min / 7:24 | yes; «noticeable difference in quality» | [@DodgeMods](https://www.youtube.com/watch?v=q3T_vu2tmlY&lc=Ugw_p0yqkUAhhhhBuO14AaABAg), 2026-12-25 |
| 4080 16 GB | 64 GB, Linux | 960x960, 10 s | turbo model, sparse attention, no LoRA, 8 steps | just under 3 min | yes | [@davidchamberlain6466](https://www.youtube.com/watch?v=q3T_vu2tmlY&lc=UgyDJkhfklyjgdLL0Zp4AaABAg), 2026-12-26 |
| 5060 Ti 16 GB | no data | size no data | Ref2VA w4a8, 4 / 3 steps (TaoMate) | 1:48 / 1:19 | yes | [@user-sx6nd8zl5k](https://www.youtube.com/watch?v=mMxny2hTnwA&lc=Ugyw4hs_eYInP9rXcqR4AaABAg), 2026-10-19 |
| 5060 Ti 16 GB | 32 GB DDR4 | 0.5 MP, 5 s / 0.98 MP, 12 s | Pika H3 | 1:44 / 13:16 | yes | [smallzero](https://www.youtube.com/watch?v=YjIesRgalVQ), 2026-12-16 |
| 5060 Ti 16 GB | 32 GB | 832x480, 14 clips | w6a8 + turbo LoRA, 8 steps, ComfyUI 0.50 | ~54 min for the 14 | yes | [dev@earth](https://www.youtube.com/watch?v=qawAXEkbxb8), 2026-12-26 |
| 5060 Ti 16 GB | no data | 1344x768 / 2560x1440, 2 s | no data | 3:22 / 25:42 | yes | [Mai Unstoppable](https://www.youtube.com/watch?v=MpNxV6akh6g), 2026-09-15 |
| 5060 Ti 16 GB | no data | 768x1344x124f | no LoRA, launch week | ~33 min | yes | [seldoms](https://github.com/seldoms/comfyui-5060ti-guide), 2026-08-05 |
| 5060 Ti 16 GB | 32 GB | 1080p, 9 s | WanGP 17.17, 8 steps | 27 min | yes | [hoodFX](https://github.com/deepbeepmeep/WanGP/issues/2424#issuecomment-6044771475), 2026-10-07 |
| 5060 Ti 16 GB | no data | 1024x1024, 5 s | no data | ~15 min (same on a 3080 12 GB) | yes | [@Hallko](https://www.youtube.com/watch?v=8uL1dLhudU4&lc=UgzLk1V8ytvRRWTN4ot4AaABAg), 2026-10-30 |
| 2 x 5060 Ti 16 GB | 90 GB in use | 6.6 s is the «safe max» | 25+ steps, no turbo | over 1 h; 8 s takes hours | yes; often stuck at 8 s | [@blackterminal](https://www.youtube.com/watch?v=bGTv9fySBck&lc=Ugz-dQmz7oVPJHD0RQl4AaABAg), 2026-12-25 |
| 4060 Ti 16 GB | 32 GB, Windows | 672x1216x141f | tela, Ref2VA int8, 6 steps | 3:00 | yes | [mrzeng7](https://github.com/sfumato-ai/tela/issues/501), 2026-12-21 |
| 5070 Ti 16 GB | 64 GB | 0.4 / 0.9 / 1.0 / 1.5 MP, 10 s | turbo LoRA, 8 steps | 2:43 / 7:09 / ~8:30 / 14:51 (only 7:09 is written in the description; the rest on screen) | yes | [Tensor Alchemist](https://www.youtube.com/watch?v=hyp3YVQ5VUE), 2026-11-19 |
| 5070 Ti 16 GB | no data | 1216x672, 6 s | Ref2VA int8, 24 steps, no LoRA, 20 clips | 12:08-12:22 | yes | [letsanimate](https://www.youtube.com/watch?v=Rt0YiLI6RC0), 2026-11-13 |
| 5070 Ti 16 GB | 16 GB | 0.6 MP, 6 s | 6 steps, ComfyUI 0.34.2 | 2:17-2:27 | yes; 0.35 crashed the PC | [wittywolk](https://github.com/Comfy-Org/ComfyUI/issues/16150#issuecomment-5603344038), 2026-09-09 |
| 5070 Ti 16 GB | 96 GB | 960x544 → 1920x1088, 15 s | Singularity V3 int8 | 7-9 min | yes | [Fran Solo](https://www.youtube.com/watch?v=CO32mJMkBmU), 2026-12-24 |
| 5070 Ti 16 GB | no data | 1080p, 10 s / 15 s | UltraFrame, 2-3 steps | 8-21 min / - | 10 s yes; 15 s crashed or hung | [The AI Brief](https://www.youtube.com/watch?v=wnzUdb1EPoc), 2026-12-13 |
| 40-series 16 GB | no data, Windows | 1280x736, 10 s | FL2VA, 4-step LoRA at 0.7, 8 steps | 8:04 | yes; stall with the preview node on | [SveSop](https://github.com/kijai/ComfyUI-KJNodes/issues/750), 2026-09-06 |
| 4070 Ti SUPER 16 GB | 64 GB, Win 10 | no data | fp8, models on SATA | stalls of 1.5-20 min | stall, 57-63 W (normal 210-245) | [mark9009](https://github.com/Comfy-Org/comfy-aimdo/issues/118), 2026-09-28 |
| 4070 Ti SUPER 16 GB | 32 GB, Windows | 0.4 MP, 15 s, reference | 6 steps | ~4 min; then 0 of 6 | stall after an update, 69.5 W | [laolaoruqin](https://github.com/Comfy-Org/ComfyUI/issues/18370), 2026-12-11 |
| Tesla T4 16 GB | <13 GB, Linux (Colab) | 640x352x124f / 864x480x124f | 20 steps / 4-step LoRA / pi-H3 4 steps | 11:49 / 3:05 / 3:18; at 480p 26:18 / 6:24 / 6:37 (medians) | yes | [Genxt Tutorials](https://github.com/genxt-tutorials/minimax-h3-t4), 2026-12-24 |
| RX 9070 XT 16 GB | 64 GB, Linux | 848x480x124f / 1344x768x124f | 20 steps | 6:43 / 22:20 | yes | [doplxyz](https://huggingface.co/Comfy-Org/MiniMax-H3/discussions/17), 2026-08-06 |
| RX 9070 16 GB | 64 GB, Linux | 1344x768, 5 s | no data | 9-10 min | yes | [@taplatina](https://www.youtube.com/watch?v=8uL1dLhudU4&lc=Ugztl4Mo7AiAaStN5Bl4AaABAg), 2026-11-01 |
| RX 6900 XT 16 GB | 64 GB, Windows | 2 s | 8 steps | 4:52:02 (hours) | yes, unusable (careful: someone posted a fake fix with malware in that thread; do not run it) | [St0RM53](https://github.com/Comfy-Org/ComfyUI/issues/18693), 2026-12-26 |
| 5080 16 GB | 64 GB, Win 11 | 768x1344x243f | tela, Ref2VA int8 + Pika Flex, 6 steps: ControlNet / reference video | about 300 / 370 s | yes | [cc950132](https://github.com/sfumato-ai/tela/issues/126#issuecomment-7627811714), 2026-12-11 |
| 5080 16 GB | 32 GB | 1344x768, 12 s, 3 references | 8 steps, the owner's own low-memory node, ComfyUI 0.45-0.46 | about 13 min | yes | [ZA1815](https://github.com/ZA1815/comfyui-h3-lowvram), 2026-12-22 |
| 5060 Ti 16 GB | no data, Win 11 | 480x864 → 704x1280, 158f | tela in ComfyUI, two passes | about 350 s | yes | [huntghost-oss](https://github.com/MieMieeeee/ComfyUI-Mie-Tela/pull/5), 2026-12-09 |
| 5060 Ti 16 GB | 64 GB | 0.8 MP, 7 s, character swap | BFS v1.1, 6 steps | about 15 min | yes | [@kahio09](https://www.youtube.com/watch?v=av_Nvmgolgg&lc=UgzXDU0Y-n5G-vPvCa54AaABAg), 2026-12-07 |
| not named 16 GB | no data | 5 / 10 / 12 s, size no data | TaoMate, 3 + 2 steps, sampling only | 2:23 / about 4:45 / about 6 min | yes | [The Local Lab](https://www.youtube.com/watch?v=n0ykxwsv_6o), 2026-12-23 |
| 5070 Ti 16 GB | no data | 10 s, size no data | 20 steps, no turbo: tela with Spark / ComfyUI | 8:19 / 12:30 | yes | [The AI Brief](https://www.youtube.com/watch?v=OaHzN465v84), 2026-12-05 |
