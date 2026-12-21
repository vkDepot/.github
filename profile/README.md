![vkDepot — Vulkan tools for game assets](./vkdepot.png)

I built these tools for my own game.

### Ecosystem

| Library | What it does | Avg. GPU speedup | Status |
| --- | --- | --- | --- |
| [**vkdeflate**](https://github.com/krisoft20/vkdeflate) | GDeflate compression on CPU<br>Decompression on CPU or GPU | **2.2×** over the Khronos layer<br>![2.2×](./decode.svg) | Available now |
| **vkbc7** | BC7 texture encoding on GPU<br>Mipmap generation | **20.2×** over Compressonator<br>![20.2×](./encode.svg) | Coming soon |
| **vkpack** | Asset packing and streaming<br>per mip level from `.vkp` archives | — | Coming soon |

GPU kernel speedups are geometric means across Silesia files for vkdeflate and eight quality-matched runs for vkbc7.
