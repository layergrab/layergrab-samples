# Client-Side 8BPS Layered PSD Specification & MAE Verification

Every `.psd` exported from [LayerGrab Image to PSD](https://layergrab.com/image-to-psd) is assembled directly in the browser as a standard big-endian Adobe **`8BPS` Version 1** binary file so that Adobe Photoshop, Photopea, Affinity Photo 2, Procreate, Clip Studio Paint, and Live2D Cubism Editor open the layer stack without format conversion warnings.

---

## 1. Binary Header Invariants (`8BPS`)

| Offset (Bytes) | Field | Expected Value | Why Downstream Tools Care |
|---|---|---|---|
| `0..3` | Signature | `8BPS` (`0x38 0x42 0x50 0x53`) | Standard Photoshop PSD magic bytes |
| `4..5` | Version | `1` (uint16 BE) | Avoids PSB (`version=2`) rejection in Live2D Cubism & Procreate |
| `12..13` | Channels | `3` or `4` (uint16 BE) | RGB composite with per-layer RGBA alpha channels |
| `14..17` | Height (`rows`) | `1..4096` (uint32 BE) | Exact pixel height matching uploaded source raster |
| `18..21` | Width (`cols`) | `1..4096` (uint32 BE) | Exact pixel width matching uploaded source raster |
| `22..23` | Bit Depth | `8` (uint16 BE) | Mandatory `8-bit/channel` for Live2D Cubism, Spine 2D & DTF RIPs |
| `24..25` | Color Mode | `3` (`RGB`, uint16 BE) | Mandatory `sRGB` color mode (never CMYK or Indexed for rigging) |

For Live2D rigging and iPad Procreate memory ceilings, see [Split Flat Illustration for Procreate & Affinity](https://layergrab.com/blog/split-flat-png-illustration-procreate-affinity) and [Layers for 2.5D Animators](https://layergrab.com/layers-for-animators).

---

## 2. Native-Resolution Reassembly MAE Formula

To audit whether foreground alpha extraction and background inpainting preserve the original visual appearance without hidden downsampling, composite all extracted foreground layers $L_1 \dots L_n$ (bottom-to-top) over the reconstructed background $B$ at the **original input resolution** $(W \times H)$ using standard straight-alpha Porter-Duff `source-over` blending:

$$C_{\text{comp}}(x, y) = \alpha_i(x, y) \cdot L_i(x, y) + (1 - \alpha_i(x, y)) \cdot C_{i-1}(x, y)$$

Then compute Mean Absolute Error across all pixels and RGB channels normalized to $[0, 1]$:

$$\text{MAE} = \frac{1}{3 \cdot W \cdot H} \sum_{x,y,c} \left| C_{\text{comp}}(x,y,c) - I_{\text{orig}}(x,y,c) \right| \times 100\%$$

> **Methodological Caveat**: Never compare MAE scores computed at different pixel resolutions (e.g., a `640 px` downsampled preview vs. a full `2560×1600 px` raster). Downsampling blurs high-frequency typography edges and artificially lowers or distorts MAE. Full cross-tool audit notes are published in the [LayerGrab 2027 Review & 5-Tool Buyer Guide](https://layergrab.com/blog/layergrab-review).

---

## 3. Minimal Python 8BPS Header & MAE Verifier

```python
import struct
from pathlib import Path

def inspect_psd_header(psd_path: str) -> dict:
    data = Path(psd_path).read_bytes()[:26]
    sig, ver, _reserved, channels, height, width, depth, color_mode = struct.unpack(
        ">4sH6sHIIHH", data
    )
    assert sig == b"8BPS", f"Invalid PSD signature: {sig!r}"
    return {
        "signature": sig.decode("ascii"),
        "version": ver,
        "channels": channels,
        "width": width,
        "height": height,
        "depth_bits": depth,
        "color_mode_rgb": color_mode == 3,
    }
```
