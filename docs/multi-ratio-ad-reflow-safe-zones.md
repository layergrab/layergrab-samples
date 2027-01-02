# Multi-Ratio Ad Reflow Without the PSD: 9:16 & 16:9 Safe-Zone Specification (2027)

When performance marketers or creative teams inherit a flattened `1:1` (`1080×1080` or `2048×2048`) JPG/PNG ad without the `.psd`, standard crop-to-fill and pure outer-border AI outpainting break commercial hierarchy. This specification documents measured pixel coordinates from our public CC BY 4.0 sample `skincare-social-post` and links to the full walkthrough on [Resize a Flat Ad to 9:16 & 16:9 Without the PSD](https://layergrab.com/blog/resize-flat-ad-to-9-16-and-16-9-without-psd).

> **Disclosure**: Maintained by the [LayerGrab](https://layergrab.com/) engineering team. Explore all 8 multi-layer samples on `layergrab.com` with no sign-in, or test 1 free web + 1 free plugin `One layer` split via Google sign-in.

---

## 1. Why Crop-to-Fill & Outer-Edge Outpainting Fail (`2048 × 2048` Measured Coordinates)

- **`9:16` (`1080 × 1920`) Crop-to-Fill**: Crops `448 px` off left and right edges, clipping headline ends and slicing **`51.8%`** off the `30% OFF` promo badge (`x = 1436..1776`).
- **`16:9` (`1920 × 1080`) Crop-to-Fill**: Crops `448 px` off top and bottom edges, chopping **`100%`** of `SUMMER GLOW` (`y = 184..302`), **`100%`** of `Limited time offer` (`y = 366..430`), and **`100%`** of the `Shop now` CTA (`y = 1761..1900`).
- **Pure AI Outpainting (`Generative Expand` / `Magic Expand`)**: Extends outer borders cleanly on text-free photography `[Vendor docs]`, but moves zero interior pixels—leaving `Shop now` trapped at **`Y = 1,349–1,422 px`** directly underneath Meta Reels (`Y > 1,248 px`) and TikTok (`Y > 1,260 px`) caption overlays.

---

## 2. Universal 2027 `9:16` Cross-Platform Safe Box (`1080 × 1920 px`)

| Boundary | Pixel Coordinate Range | Platform UI Cleared |
|---|---|---|
| **Top Margin** | `Y = 0–288 px` | Meta Reels top `14%` (`269 px`) & TikTok header/search (`240 px`) |
| **Bottom Dead Zone** | `Y = 1,248–1,920 px` (`672 px`) | Meta Reels bottom `35%` (`672 px`) & TikTok caption/audio stack (`660 px`) |
| **Right Engagement Rail** | `X = 885–1,080 px` (`195 px`) | TikTok avatar, like, comment, bookmark & share column |
| **Universal Safe Box** | **`X: 120–885 px`, `Y: 288–1,248 px`** | Clears Reels, Stories, TikTok In-Feed, and YouTube Shorts simultaneously |

---

## 3. Measured `skincare-social-post` Split & Handoff Surfaces (`[Measured run]`)

- **Input**: `2048 × 2048 px` flattened ad (`80 s` split, `3.89%` native-resolution recomposite MAE, `734,851` occluded pixels repainted on `base.webp`).
- **Super-Resolution Cutouts**: `Skincare Serum Bottle` (`layer-07.webp`) exports at `754 × 2068 px`, downsampling cleanly onto a `1920 × 1080` widescreen stage (`828 px` tall) with zero upscaling blur.
- **Direct Handoff**:
  - [Poster to Layers](https://layergrab.com/poster-to-layers) and [Image to Layered PSD](https://layergrab.com/image-to-psd) for client-side 8-bit RGB `8BPS` `.psd` export (compatible with Adobe Photoshop and free Photopea).
  - [LayerGrab Figma Plugin](https://layergrab.com/figma-plugin) and [LayerGrab Plugin for Adobe Photoshop](https://layergrab.com/plugin-for-photoshop) (`24.2+`) for direct multi-artboard reflow.
  - [Image to Editable Text PSD (`Text & SVG Beta`)](https://layergrab.com/image-to-editable-text-psd) (`50 cr` Basic / `40 cr` Premium) when narrow display banners require re-wrapping single-line headlines into live `Type` layers, paired with [Separate One Object](https://layergrab.com/separate-object-into-layer) for single-CTA rescues and transparent [LayerGrab Pricing](https://layergrab.com/pricing).
