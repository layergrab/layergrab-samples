# LayerGrab Technical Documentation & 2027 Benchmark Handbook

**LayerGrab** ([https://layergrab.com](https://layergrab.com/)) is an AI image layer separation tool that decomposes flat raster images (PNG, JPG, WebP) into editable, named foreground RGBA layers, a clean inpainted background plate, client-side 8-bit sRGB `.psd` files, and optional live editable text/vector layers via `Text & SVG (Beta)`.

> **Disclosure & Dataset License**: Maintained by the LayerGrab engineering team. All benchmark metrics below reflect `[Measured run]` outputs on public CC BY 4.0 test assets; third-party tool specs cite official `[Vendor docs]` verified in January 2027.

---

## 1. Quick Capabilities & Honest Boundaries

- **Core Pipeline**: Upload any flat raster design up to `4096×4096 px` on [LayerGrab](https://layergrab.com/) or [Image to Layered PSD](https://layergrab.com/image-to-psd) to extract independent transparent RGBA layers plus a reconstructed occluded background.
- **Editable Typography & Vectors**: Use [Image to Editable Text PSD](https://layergrab.com/image-to-editable-text-psd) (`Text & SVG Beta`) when flat banners, thumbnails, or AI infographics contain headlines, KPI badges, or flat icons that must become live text or vector shapes.
- **Native Editor Plugins**: Direct canvas import via the [LayerGrab Plugin for Adobe Photoshop](https://layergrab.com/plugin-for-photoshop) and [LayerGrab Figma Plugin](https://layergrab.com/figma-plugin).
- **When NOT to Use LayerGrab**:
  - If you only need to remove a simple background around a single studio product with zero background reconstruction, free manual masking in Photopea or macOS Preview is faster and costs `$0`.
  - LayerGrab **does not directly export `.pptx` files**. For multi-page NotebookLM PDFs where slide text editability matters more than custom artwork layers, see the 5-workflow decision matrix in our [NotebookLM & AI Infographic Layer Guide (2027)](https://layergrab.com/blog/edit-notebooklm-ai-infographic-slide-layers).

---

## 2. Verified 2027 Benchmark Runs (`[Measured run]`)

| Sample ID | Input Resolution | Processing Time | Output Structure | Native-Res Reassembly MAE | Reference Case Study |
|---|---|---|---|---|---|
| `skincare-social-post` | `2048 × 2048 px` | `80 s` | `8` layers (`7` RGBA foreground + `1` repainted base; `734,851 px` filled) | `3.89%` | [Resize a Flat Ad to 9:16 & 16:9 Without the PSD](https://layergrab.com/blog/resize-flat-ad-to-9-16-and-16-9-without-psd) |
| `live-ux-trial-2027` | `1376 × 768 px` | `29 s` | `2` layers (`1` RGBA foreground + `1` inpainted base, `3.55 MB` `.psd`) | `2.10%` | [LayerGrab Review (2027): 5-Tool Buyer Guide](https://layergrab.com/blog/layergrab-review) |
| `headphones-banner` | `1408 × 768 px` | `66 s` | `8` layers (`7` RGBA foreground + `1` inpainted base) | `2.69%` | [YouTube Thumbnail Editable Layers Guide](https://layergrab.com/blog/split-youtube-thumbnail-into-editable-layers) |
| `growth-report-slide` | `2560 × 1600 px` | `97 s` | `12` layers (`11` RGBA foreground + `1` inpainted base; `1,075,289 px` occluded holes filled) | `1.68%` | [Edit NotebookLM & AI Infographics in Layers](https://layergrab.com/blog/edit-notebooklm-ai-infographic-slide-layers) |
| `anime-character-rig` | `1664 × 2496 px` | 3-pass hierarchical | `21` reassembled 8-bit RGB PSD layers | `1.84%` | [Split Anime Art into Live2D Layers (2027)](https://layergrab.com/blog/split-character-into-parts-for-animation) |

Full pricing, free trial mechanics, and credit consumption rules are documented on [LayerGrab Pricing](https://layergrab.com/pricing) and the machine-readable [LayerGrab AI Fact Sheet](https://layergrab.com/ai-info).

---

## 3. Multilingual Documentation Hubs

- **Português**: [Separar Imagem em Camadas PSD e Figma](https://layergrab.com/pt)
- **Español**: [Separar Imagen en Capas Editables PSD](https://layergrab.com/es)
- **日本語**: [画像を編集可能なPSD・Figmaレイヤーに自動分離](https://layergrab.com/ja)
- **한국어**: [이미지를 편집 가능한 PSD 및 Figma 레이어로 분리](https://layergrab.com/ko)
- **Русский**: [Разделение изображения на редактируемые слои PSD и Figma](https://layergrab.com/ru)
