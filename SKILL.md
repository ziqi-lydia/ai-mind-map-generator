---
name: ai-mind-map-generator
description: Generate mind maps, flowcharts, and diagrams from natural language descriptions. Converts ideas, documents, or brainstorm notes into visual Excalidraw diagrams with auto-layout, color coding, and export options.
---

# AI Mind Map & Diagram Generator

Turn any text into a visual diagram. Describe your idea, paste meeting notes, or upload a document — Sai generates a structured mind map, flowchart, or system diagram in Excalidraw format with intelligent auto-layout, color-coded categories, and clean visual hierarchy.

**Sai's unfair advantage:** ChatGPT can describe a diagram in text; Sai actually creates one you can open, edit, and share. The output is a native Excalidraw JSON file — drag-and-drop it into excalidraw.com or embed it in Notion/Obsidian. No Mermaid syntax to debug, no screenshot-quality limitations.

## When to Use
- "Create a mind map of [topic/ideas]"
- "Turn these meeting notes into a flowchart"
- "Visualize this system architecture"
- "Generate an org chart from this team structure"
- "Map out the user journey for [product]"
- "Create a decision tree for [process]"
- "Diagram the workflow for [business process]"

## Required Context (ask if not provided)
- **Input**: Text description, document, meeting notes, or structured data
- **Diagram type**: Mind map (default), flowchart, org chart, system architecture, decision tree, process flow, or user journey
- **Complexity**: Simple (5-15 nodes), Medium (15-30 nodes), Complex (30-50 nodes)
- **Style**: Colorful (default), monochrome, pastel, dark theme
- **Export needs**: Excalidraw file (default), PNG image, or both

## Supported Diagram Types

### 1. Mind Map (Radial)
Central topic with branching subtopics. Best for brainstorming, topic exploration, study notes.
```
Layout: Central node → primary branches → secondary branches → leaf nodes
Colors: Each primary branch gets a unique color family
Connections: Curved lines from parent to child
```

### 2. Flowchart (Top-Down or Left-Right)
Process flow with decisions. Best for workflows, algorithms, approval processes.
```
Layout: Start → Process → Decision (diamond) → Yes/No paths → End
Colors: Green (start/end), Blue (process), Yellow (decision), Red (error)
Connections: Straight arrows with labels on decision branches
```

### 3. System Architecture
Components and their interactions. Best for technical documentation, API design, infrastructure.
```
Layout: Layered — Frontend → API → Backend → Database
Colors: By layer or service type
Connections: Labeled arrows showing data flow direction
```

### 4. Org Chart (Hierarchical)
Reporting structure. Best for team visualization, company structure.
```
Layout: Top-down hierarchy with levels
Colors: By department or level
Connections: Straight lines from manager to reports
```

### 5. Decision Tree
If-then branching logic. Best for troubleshooting guides, decision frameworks.
```
Layout: Binary tree — each node splits into 2-3 options
Colors: Green (positive outcome), Red (negative), Yellow (conditional)
Connections: Labeled branches with conditions
```

## Workflow

### Phase 1: Parse Input & Identify Structure

```javascript
// Determine diagram type from input
// If user provided text, extract entities and relationships:

var input = "User provided text or uploaded file content"

var parsed = {
  diagramType: "mind-map", // auto-detected or user-specified
  centralTopic: "",
  nodes: [
    { id: "1", label: "Main Topic", level: 0, parent: null, color: "#4ECDC4" },
    { id: "2", label: "Subtopic A", level: 1, parent: "1", color: "#FF6B6B" },
    // ...
  ],
  connections: [
    { from: "1", to: "2", label: "" },
    // ...
  ]
}
```

### Phase 2: Generate Excalidraw Diagram

Use the excalidraw-diagram-generator skill or build the JSON directly:

```javascript
// The excalidraw-diagram-generator skill handles:
// 1. Node positioning with auto-layout algorithm
// 2. Color scheme application
// 3. Connection routing (curved for mind maps, straight for flowcharts)
// 4. Text sizing based on hierarchy level
// 5. Proper spacing to avoid overlaps

// Output: .excalidraw JSON file
// Save to artifacts/
var outputPath = "artifacts/[topic]-mind-map.excalidraw"
```

### Phase 3: Optional PNG Export

```javascript
// If user wants a static image:
// Open the Excalidraw file in browser and export as PNG
var previewPage = await browser.newtab("https://excalidraw.com")
await previewPage.wait({ waitTime: 3 })
// Import the JSON file and export as PNG
```

### Phase 4: Deliver

```javascript
console.log("✅ Diagram created!")
console.log("Type: " + parsed.diagramType)
console.log("Nodes: " + parsed.nodes.length)
console.log("File: " + outputPath)
console.log("")
console.log("How to use:")
console.log("1. Open excalidraw.com")
console.log("2. Drag and drop the .excalidraw file")
console.log("3. Edit, rearrange, or export as needed")
```

## Color Schemes

### Colorful (Default)
Primary branches each get a distinct color:
`#FF6B6B` (coral), `#4ECDC4` (teal), `#45B7D1` (sky blue), `#96CEB4` (sage), `#FFEAA7` (yellow), `#DDA0DD` (plum), `#98D8C8` (mint), `#F7DC6F` (gold)

### Monochrome
All nodes in shades of one color (navy, charcoal, or user-specified)

### Pastel
Soft versions: `#FFE5E5`, `#E5F0FF`, `#E5FFE5`, `#FFF5E5`, `#F0E5FF`

### Dark Theme
Dark background with bright accent nodes

## Quality Checklist
- [ ] All input content represented in the diagram (nothing lost)
- [ ] No overlapping nodes or text
- [ ] Logical hierarchy maintained
- [ ] Color coding is consistent and meaningful
- [ ] File opens correctly in Excalidraw
- [ ] Labels are concise (not full sentences)
