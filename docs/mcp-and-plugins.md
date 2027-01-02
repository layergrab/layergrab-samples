# Remote MCP Server & Native Design Plugin Integration

LayerGrab provides three direct integration surfaces so AI coding agents, UI designers, and motion artists can pull separated RGBA/SVG layers directly into their production environments without manual ZIP unpacking.

---

## 1. Remote Streamable HTTP MCP Endpoint (`com.layergrab/mcp`)

- **Endpoint URL**: `https://layergrab.com/api/mcp`
- **Transport**: Streamable HTTP (Model Context Protocol 2025–2027 specification)
- **Canonical Spec & Capability Matrix**: [https://layergrab.com/ai-info](https://layergrab.com/ai-info)

### Example Claude Code / Cursor MCP Configuration

```json
{
  "mcpServers": {
    "layergrab": {
      "type": "http",
      "url": "https://layergrab.com/api/mcp"
    }
  }
}
```

---

## 2. Native Editor Plugins

1. **Adobe Photoshop Plugin**: [https://layergrab.com/plugin-for-photoshop](https://layergrab.com/plugin-for-photoshop) — imports separated foreground objects and the clean inpainted background plate directly as named Photoshop layers in the active document.
2. **Figma Community Plugin**: [https://layergrab.com/figma-plugin](https://layergrab.com/figma-plugin) — places decomposed transparent PNG layers and editable SVG/text elements onto aligned Figma frames for UI localization and ad variant testing (see [Midjourney & AI Image to Editable Figma Layers](https://layergrab.com/blog/midjourney-ai-image-to-editable-layers-figma)).

---

## 3. 2.5D Parallax & Motion Pipelines (After Effects, Godot 4.3+, Spine 2D)

When converting a single flat illustration or key-art frame into multi-plane 2.5D camera parallax:

- Use [LayerGrab for Animators](https://layergrab.com/layers-for-animators) to separate foreground props, midground characters, and the occluded background sky/architecture.
- Follow the unified Z-depth scale compensation formula and downloadable `.jsx` / `.tscn` starter templates in [Split Flat Image into 2.5D Parallax Layers for After Effects, Godot 4.3+ & Spine 2D](https://layergrab.com/blog/image-to-layers-for-after-effects).
