# MiniMax H3 on 8, 12 and 16 GB cards: two workflows and a table

What fits on a small card, how long it takes on real ones, and what 92 owners of small cards got. Video: https://youtu.be/j30lf8Jt6HY

No model weights are in this repository.

## The workflows (`workflows/`)

Drag one into ComfyUI. You need **ComfyUI 0.48 or newer**. No custom nodes.

| File | Use it for | Set to |
|---|---|---|
| `workflow-1-minimax-h3-size-you-type.json` | **Workflow 1.** H3 draws the clip at the size you type, with sound: 832x480 on any of these cards, 1344x768 too | 832 x 480, 141 frames |
| `workflow-2-minimax-h3-half-then-doubled.json` | **Workflow 2.** H3 draws the clip at half size and RelayVSR doubles it: 1344x768 for up to 15 s on an 8 GB card, and for more than 6 s from a picture on any card | 672 x 384, 141 frames |

Both make a clip from the text prompt. A first picture is optional and comes switched off: click the purple box, press Ctrl+B and choose your picture.

## Which one for your card

| Card | 832x480, up to 15 s | 1344x768, up to 6 s | 1344x768, up to 15 s |
|---|---|---|---|
| 8 GB | workflow 1 | workflow 1, type 1344 x 768 | workflow 2, type 672 x 384 |
| 12 or 16 GB | workflow 1 | workflow 1, type 1344 x 768 | from words alone: workflow 1, type 1344 x 768. From a picture: workflow 2, type 672 x 384 |

Length is set in frames: 141 is 6 seconds, 243 is 10, 362 is 15.

## The seven files

Put them in `ComfyUI/models/`, in the folder shown. Keep the names as they are.

| Folder | File | GB | Needed for |
|---|---|---|---|
| `diffusion_models` | [minimax_h3_fl2va_pruned_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_fl2va_pruned_int8_convrot.safetensors) | 21.0 | both |
| `text_encoders` | [qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors) | 15.7 | both |
| `vae` | [minimax_h3_video_vae_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_video_vae_int8_convrot.safetensors) | 2.8 | both |
| `loras` | [minimax_h3_fl2v_turbo_4step_v1.0_768p_comfyui_bf16.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/loras/minimax_h3_fl2v_turbo_4step_v1.0_768p_comfyui_bf16.safetensors) | 2.0 | both |
| `vae` | [minimax_h3_audio_vae_fp32.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_audio_vae_fp32.safetensors) | 0.6 | both |
| `diffusion_models` | [relayvsr_x2_lightx2v_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/RelayVSR/resolve/main/diffusion_models/relayvsr_x2_lightx2v_int8_convrot.safetensors) | 5.2 | workflow 2 only |
| `vae` | [relayvsr_flash_vae_x2_fp32.safetensors](https://huggingface.co/Comfy-Org/RelayVSR/resolve/main/vae/relayvsr_flash_vae_x2_fp32.safetensors) | 0.13 | workflow 2 only |

MiniMax H3 has its own licence, which limits where the model and its output may be used. Read it on the [model page](https://huggingface.co/Comfy-Org/MiniMax-H3) before you use them.

## Start small

1. Open workflow 1 (`workflow-1-minimax-h3-size-you-type.json`) and press Run with the boxes as they are: 832 x 480, 141 frames (6 seconds).
2. If it works, raise the length: 243 is 10 seconds, 362 is 15 seconds.
3. Then try the big size: type 1344 x 768.
4. If your PC has 16 GB of RAM, start ComfyUI with `--disable-pinned-memory`.

Twenty steps instead of four: bypass (Ctrl+B) the LoRA, *ModelSamplingMiniMaxH3* and *Model Sparse Attention*, then set **steps** to 20 in *BasicScheduler*. It takes far longer.

## Longer than 6 seconds from a picture

Drawn straight at 1344x768, a long clip that starts from a picture can leave it in the first two seconds. Indoors, the room turned into another room in 8 of 8 clips of 15 s. Outdoors the place stayed, but one man came out twice. These are the clips that kept the place and the person from start to end:

| From a picture | Indoors | Outdoors |
|---|---|---|
| 1344x768, 6 s | 9 of 9 | 7 of 7 |
| 1344x768, 10 s | 5 of 7 | 1 of 1 |
| 1344x768, 15 s | 0 of 8 | 4 of 5 |
| 672x384, 15 s, then doubled | 12 of 12 | 6 of 6 |

So for more than 6 s from a picture, use workflow 2, whatever your card. Clips made from words alone stayed in one place at 1344x768 and 15 s (3 of 3).

Full HD (1920x1088) fits on 16 GB up to 10 s, but 4 of my 6 clips lost the place or drew the person twice. H3 was [trained at 1344x768](https://docs.comfy.org/tutorials/video/minimax/minimax-h3).

These clips were made on my RTX 4090, with four steps and sparse attention. In October reasy0000 reported [a related fault](https://huggingface.co/Comfy-Org/MiniMax-H3/discussions/67) after about 310 clips: from a picture, the room goes black near the start, depending on the seed and the size, and never at about half a megapixel. Drawing it small and going up from there cured that one too.

What I also tried on one of the lost rooms, one 15 s clip each at 1344x768 with the same picture and seed: MiniMax's own wording for a start picture, a description of the room in the prompt, a first step without sparse attention, a higher shift, and the same picture as the last frame. The room changed every time. Switching sparse attention off for the whole clip did not save it either, and that took 588 s instead of about 181 s on my RTX 4090. Twenty steps, without the LoRA, the shift or sparse attention, did keep it. I repeated that on two more lost rooms, each with its own picture and seed, and it kept them too: 3 clips of 3. Each one took about 2,675 s, almost 45 minutes.

## Stuck, or just slow?

A stuck card still says it is 99 or 100 % in use, so look at its watts: type `nvidia-smi` in a terminal (it comes with the NVIDIA driver). Write them down while a render is going well: that is your normal. A stuck card drops to somewhere between a quarter and 60 % of it.

| Card | Watts while working | Watts while stuck | Who measured it |
|---|---|---|---|
| RTX 5060 Laptop, 8 GB | 64-98 | 34-36 | [FlowForge](https://github.com/FlowForgeLabAi/ComfyUI-GPU-Stall-Meter) |
| RTX 3070, 8 GB | 159-224 | never got stuck | me, on rented cards |
| RTX 3060, 12 GB | 108-166 | 67-90 | [askules](https://github.com/Comfy-Org/comfy-aimdo/issues/147) |
| RTX 4070 SUPER, 12 GB | 258 | 148, later about 60 | [KuraiYonaka](https://github.com/Comfy-Org/comfy-aimdo/issues/148) |
| RTX 4070 SUPER, 12 GB | 150-220 | about 59 | [sugarkrill](https://github.com/Comfy-Org/comfy-aimdo/issues/128) |
| RTX 4070 Ti, 12 GB | 190-243 | never got stuck | me, on a rented card |
| RTX 4070 Ti SUPER, 16 GB | 210-245 | 57-63 | [mark9009](https://github.com/Comfy-Org/comfy-aimdo/issues/118) |
| RTX 5080, 16 GB | 276-350 | never got stuck | me, on a rented card |

Don't stop it at once. The first big clip can sit at 0 % for more than 100 seconds and be fine ([zth464204365](https://github.com/zth464204365/minimax-h3-low-vram-video)). On one RTX 4070 Ti SUPER, four stalls cleared on their own, after 1:25, 3:50, 4:00 and 6:45, and a fifth was still stuck after 20 minutes ([mark9009](https://github.com/Comfy-Org/comfy-aimdo/issues/118)). Still stuck? Close ComfyUI completely, open it again and try a smaller or shorter clip.

## Errors, and what fixed them for owners

I did not repeat these fixes. Each one links to the owners who say it worked.

| What you see | What fixed it | Who |
|---|---|---|
| `os error 1455` (the paging file is too small) | a bigger page file, on the SSD | [aixinyonghu](https://github.com/Comfy-Org/ComfyUI/issues/17098) |
| `HostBuffer.read_file_slice failed` | start ComfyUI with `--disable-pinned-memory` | [SirWidebottom](https://github.com/Comfy-Org/ComfyUI/issues/15255#issuecomment-5167788579), [Pombaroom](https://github.com/Comfy-Org/ComfyUI/issues/15255#issuecomment-5171447705), [jishuku](https://github.com/Comfy-Org/ComfyUI/issues/15255#issuecomment-5912184863) |
| A blue screen | start ComfyUI with `--disable-comfy-compiler`; it can cost speed | [Jonseed](https://github.com/Comfy-Org/ComfyUI/issues/16246#issuecomment-5918023303) |
| `GPU is lost` | the text encoder on the CPU (`device: cpu` in the CLIP loader), a few minutes slower | [ilker0035](https://github.com/Comfy-Org/ComfyUI/issues/15480#issuecomment-6575963718), [destinyzcw](https://github.com/Comfy-Org/ComfyUI/issues/15480#issuecomment-6967014227) |
| A black or noisy clip and no error | the fp8 file instead of the int8 one; slower | [aixinyonghu](https://github.com/Comfy-Org/ComfyUI/issues/17098#issuecomment-6249715298), [Caacet](https://github.com/Comfy-Org/ComfyUI/issues/18121) |
| `VRAM grow failed` | start ComfyUI with `--async-offload 1`; steps 10 to 13 % slower | [judiazm](https://github.com/Comfy-Org/ComfyUI/issues/17702) |

## The table (`results.md`, also as `results.csv`)

Results that owners of small cards published, grouped by memory: 8 GB and less, 12 GB, 16 GB. Each row has the card, the PC's RAM, the clip, the settings, the time, whether it finished, and a link to the source.

- Find your card first, then check the clip and the settings. A time only compares with another when size, length and steps match.
- "no data" means the source did not say.
- These are other people's results. I did not repeat them.
- Are you in the table and want a row corrected or removed? Open an issue here, or write a comment under the video.

## My own runs (`real-cards.md`)

I rented an RTX 3070 (8 GB), an RTX 4070 Ti (12 GB) and an RTX 5080 (16 GB) by the hour and ran these workflows on them. Every time is there, and so is the clip that ran out of memory.

## Send your result

Leave a comment under the video with: card and its memory, PC RAM, operating system, size and frames, steps, time, and whether it finished.

## Licences

The workflows and texts here are MIT (`LICENSE`). The models are not included and keep their own licences, listed in `NOTICE.md`. The MiniMax H3 licence limits where the model and its output may be used, the EU, the UK, South Korea and the US included, so read it first.

Powered by MiniMax H3. MiniMax H3 is licensed under the MiniMax H3 Community License Agreement.

Made by Grawwww. Not affiliated with MiniMax, ComfyUI, LightX2V, NVIDIA or RunPod.
