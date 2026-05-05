# AURA — Adaptive Universal Relational Archive

A new kind of file format and interactive viewer for the AI era.

AURA stores ideas not as flat text but as a **connected web of thoughts** — nodes linked by named relationships, navigated visually on a physics-driven canvas.

> Open `index.html` in any modern browser. No install. No server. No dependencies.

---

## What is `.aura`?

A `.aura` file is plain JSON with two arrays: `nodes` and `edges`.

```json
{
  "aura": "1.0",
  "title": "my-thoughts",
  "created": "2026-05-03T00:00:00Z",
  "nodes": [
    {
      "id": "n1",
      "type": "concept",
      "label": "AURA format",
      "content": "A graph-based way to store and explore ideas.",
      "weight": 0.9,
      "pulse": 0.55,
      "tags": [],
      "x": 0,
      "y": 0
    }
  ],
  "edges": [
    {
      "id": "e1",
      "from": "n1",
      "to": "n2",
      "type": "supports",
      "strength": 0.8
    }
  ]
}
```

You can open any `.aura` file in a text editor — it is just JSON.

---

## How to use

**Open the app**

Drag `index.html` into Firefox, Chrome, or any modern browser.
Do not use VS Code's built-in preview tab — it sandboxes JavaScript. Use a browser directly, or VS Code Live Server (`http://127.0.0.1:5500`).

**Editor mode**

1. Pick a node type from the six colored chips
2. Type a label (short title, max 64 characters)
3. Write content (the full description of the idea)
4. Adjust weight (controls how large the node appears) and pulse (controls glow ring animation speed)
5. Click **+ Add node to canvas**
6. Click any node on the canvas to select it — the panel switches to edit mode for that node
7. To connect two nodes: select a node → click **Connect to another node** → choose a relationship type → click the target node on the canvas

**Player mode**

Click **Player** in the top bar to switch. Click any node to read its full content and see all its connections listed in the panel. Click a connection to jump to that node. Your navigation path is tracked as a trail at the bottom of the panel.

**Canvas controls**

| Action | Result |
|---|---|
| Scroll wheel | Zoom in / out |
| Drag canvas | Pan |
| Drag a node | Reposition it |
| Double-click canvas | Fit all nodes in view |
| `F` key | Fit all nodes in view |
| `Esc` | Cancel connection / deselect |
| `Delete` or `Backspace` | Delete selected node |

**File operations**

- **New** — clears the canvas (asks for confirmation if there are nodes)
- **Open…** — loads a `.aura` or `.json` file from your computer
- **Save** — downloads the current graph as a `.aura` file

---

## Node types

| Type | Color | When to use |
|---|---|---|
| Concept | Blue | A general idea or subject |
| Question | Yellow | Something you are asking or exploring |
| Insight | Green | A conclusion or realization |
| Memory | Purple | A past event or stored experience |
| Emotion | Red | A feeling connected to an idea |
| Fact | Teal | A verifiable piece of information |

---

## Edge (relationship) types

`causes` · `supports` · `questions` · `inspires` · `contradicts` · `transforms` · `leads to`

Each edge has a `strength` value between 0 and 1. Stronger edges pull connected nodes closer together in the physics simulation.

---

## Node fields

| Field | Type | Description |
|---|---|---|
| `id` | string | Unique identifier, e.g. `n1` |
| `type` | string | One of the six node types |
| `label` | string | Short title shown under the node |
| `content` | string | Full description, shown in the Player panel |
| `weight` | number 0–1 | Controls node radius (`13 + weight × 11` px) |
| `pulse` | number 0–1 | Controls glow ring animation speed |
| `tags` | array | String tags stored in the file (no UI yet) |
| `x`, `y` | number | Position in world space |

---

## Tech

- Single HTML file — vanilla JavaScript, no frameworks, no build step
- Canvas 2D rendering with Device Pixel Ratio scaling for sharp display
- Force-directed physics: inverse square repulsion between all nodes, spring attraction along edges
- Node size: `radius = 13 + weight × 11`
- Edge spring length: `120 + (1 − strength) × 50`

---

## Repository contents

```
aura/
├── index.html        # The entire app — editor + player + renderer
├── test-sample.aura  # A sample file with 8 nodes and 9 edges to test with
├── README.md
├── LICENSE
└── .gitignore
```

---

## Getting started with the sample file

1. Open `index.html` in your browser
2. Click **Open…** in the top right
3. Select `test-sample.aura`
4. The graph loads with 8 connected nodes
5. Click **Player** to explore, or stay in **Editor** to modify

---

## License

MIT — see `LICENSE`.
