# AV2 decoding on Windows x64 with Pepelaz, dav2d and AVM

Vladimir Baldetskiy, developer of Pepelaz AV2 Decoder · December 2026

I measured software decoding throughput on three 1080p AV2 clips on a Windows x64 PC with an Intel Core i5-10400. The local Pepelaz build delivered **53–70 fps** through its DirectShow and Media Foundation components with 10-bit P010 output. The standalone dav2d build delivered **19–23 fps**, and the AVM reference decoder delivered **7–13 fps**, both configured for four threads. Decoded pixels matched across the tested paths for every frame.

## Throughput

All three inputs were 1920 × 1080, 10-bit 4:2:0 AV2 in IVF. The IVF headers specify 60000/1001 fps. Each row reports one timed run per path, in decoded frames per second.

| Clip | Frames | Pepelaz DirectShow, P010 | Pepelaz MFT, P010 | dav2d CLI, 4 threads | avmdec CLI, 4 threads |
| --- | ---: | ---: | ---: | ---: | ---: |
| RitualDance | 600 | 53.44 | 53.83 | 22.91 | 10.59 |
| FoodMarket | 600 | 57.40 | 60.15 | 18.85 | 7.31 |
| Aerial3200 | 551 | 69.60 | 68.48 | 23.04 | 12.86 |

Both Pepelaz adapter paths averaged above the source rate on Aerial3200. On FoodMarket, Media Foundation averaged just above the source rate and DirectShow averaged below it. On RitualDance, both averaged below it. These averages describe offline throughput. The benchmark collected neither frame presentation intervals nor renderer drop statistics, so playback smoothness remains a separate measurement.

## Configurations and timing

- **Pepelaz DirectShow and MFT.** I used the local development DLLs archived with the original benchmark in early December. Both contain the project's optimized dav2d build and produce P010. The Windows test harness read the IVF packets before starting its timer, then measured the host-side decode path through completion, including P010 output buffer work. The test stopped at decoded samples in memory. The adapter runs used their default decoder thread policy.
- **dav2d CLI.** The standalone Windows x64 executable reported revision `d81bc0b`. I timed command wall time, including process startup and IVF reading, with four decoder threads, film grain enabled, and a null output muxer.
- **AVM CLI.** The Windows x64 reference executable reported AV2 decoder v1.0.0. I timed command wall time with four threads and `--noblit` to skip output processing.

```powershell
dav2d -q -i clip.ivf -o NUL --muxer null --threads 4 --filmgrain 1
avmdec clip.ivf --threads=4 --noblit --summary
```

The timings compare these specific builds and host paths. Thread policy, timing boundaries and output work vary across the columns, so the results cannot isolate how much speed comes from the decoder changes alone. The dataset covers one CPU, three clips, and one timed run per cell. It provides no run-to-run variance estimate.

## Decoded frame verification

I ran a separate verification pass with pixel output enabled. The harness converted the CLI decoders' planar 10-bit YUV output to the same P010 byte layout used by Pepelaz and compared a 64-bit FNV-1a hash per frame. The standalone dav2d and AVM frame hashes each matched the Pepelaz MFT output on **600/600 RitualDance**, **600/600 FoodMarket**, and **551/551 Aerial3200** frames. The Pepelaz DirectShow and MFT runs also matched on frame count, pixel hashes and timestamps. The timestamp comparison covers the two Windows adapters.

## Input identification

| IVF filename | SHA-256 |
| --- | --- |
| `RitualDance_1920x1080_60fps_10bit_420_qp135_600f.ivf` | `4a6b3f298483e9cc8c94fcc5b780f442a02bc1ce60f600606e412a302a9b9b87` |
| `FoodMarket_1920x1080_60fps_10bit_420_qp135_600f.ivf` | `a3f3335ff2de2b5ff446e6ab3551bcd6afd9c3026e9727ca1c85eed571ba0931` |
| `Aerial3200_1920x1080_5994_10bit_420_qp135_551f.ivf` | `a1e1f8779f9a269998d4e854d0a097907d89ed150b32674258908f5fe0a4596e` |

[Pepelaz Windows releases](https://github.com/pepelaz1/pepelaz-av2-downloads/releases) · [dav2d upstream](https://code.videolan.org/videolan/dav2d) · [AOMedia AV2 specification and reference code](https://av2.aomedia.org/)