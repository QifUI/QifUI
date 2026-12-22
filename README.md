# Hi, I'm QifUI 👋

**Industrial Designer × AI Agent Workflows** · 把工业设计工作流封装成开箱即用的开源 Agent Skills。

Building open-source, pixel-calibrated AI tooling that bridges product photography, 3D modeling (**Rhino / Blender / SolidWorks**), and automated rendering (**KeyShot Studio**).

---

## End-to-End Industrial Design AI Pipeline

```mermaid
flowchart LR
  A["📷 Product Photo / Sketch"] --> B["🧱 baimo-workshop<br/>5-View Clay Renders + 1:1 mm CAD Kit"]
  B --> C["📐 Rhino / Blender / SolidWorks<br/>1:1 Image-Plane Alignment &amp; Surfacing"]
  C --> D["🎬 keyshot-2026-render-workflow<br/>MCP &amp; Headless Batch Rendering"]
```

---

## Featured Open-Source Projects

### 1. [`baimo-workshop`](https://github.com/QifUI/baimo-workshop) — 白模工坊（主力开源项目）
> **One photo → 5-view clay renders + 1:1 mm CAD blueprints for Rhino & Blender.**
> 随手拍一张产品照 → AI 出五视图哑光白模 + 纯 JS 像素标定 1:1 毫米 CAD 底图规范包。

- Works with **Claude Code**, **Gemini CLI**, **Antigravity**, **Codex**, and **Cursor**
- Quick install: `npx skills add QifUI/baimo-workshop`
- 🌐 [Live Interactive Workbench](https://qifui.github.io/baimo-workshop/)

### 2. [`keyshot-2026-render-workflow`](https://github.com/QifUI/keyshot-2026-render-workflow) — KeyShot 2026 无头批渲染工作流
> **Step 4 of the pipeline**: Headless batch rendering for **KeyShot Studio 2026** via Antigravity MCP or JSON job manifests.

- Natural-language scene inspection, low-sample preview checks, and unattended multi-camera batch renders.

---

<p align="center">
  <em>Always experimenting with practical AI × CAD × Rendering workflows for real industrial design production.</em>
</p>
