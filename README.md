# Fieldnote

A WebMCP-ready crop-health workspace for farmers and developers. It turns satellite signals and crop observations into field-level health summaries that compatible AI assistants can use.

## Run locally

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173).

## WebMCP tools

When the browser provides `navigator.modelContext.registerTool`, Fieldnote registers:

- `get_crop_health_summary` — returns current health scores, crop-health signals, and satellite recency for every field.
- `analyze_crop_observation` — evaluates a field observation and returns a structured health assessment and next-step recommendation.

The interface remains fully usable in browsers without the WebMCP API: users can explore health signals, select a field, and run the crop-analysis workflow.
