# `changes_apply`: precise edits

Use it to edit an existing flow or to build a process diagram. Read the flow first, then send only what changes. A call takes 1–100 operations.

- Every operation needs its own `opId`. If you resend a call after a lost reply, keep the same `opId`s so nothing is applied twice.
- New items get a `tempId` that starts with `tmp_`. Later operations in the same call can refer to it.
- Don't send coordinates. `after` continues the main path (below the given node in a top-down flow) and `near` puts a branch beside it. The server finds the exact place.
- Arrows are straight lines. An arrow that jumps over several steps crosses their text, so end a branch beside its decision instead of looping back to the top.
- After building a diagram, look at it with `flow_render`.

## Operations

| `op` | Main fields |
| --- | --- |
| `flow.create` | `tempId`, `key`, `title`, `type`, `purpose` |
| `flow.update` | `flowId`, `patch` (`title`, `purpose`, …) |
| `flow.archive` | `flowId` |
| `node.add` | `flowId`, `tempId`, `kind`, `label`, `body?`, `props?`, `near?`, `after?`, `parentId?` |
| `node.update` | `nodeId`, `patch` (`label`, `body`, `kind`, `props`, `parentId`) |
| `node.move` | `nodeId`, `position`. Only when the user asks |
| `node.remove` | `nodeId` |
| `edge.add` | `flowId`, `tempId`, `from`, `to`, `kind`, `label?` |
| `edge.update` | `edgeId`, `patch` (`label`, `kind`, `from`, `to`, `order`) |
| `edge.remove` | `edgeId` |
| `link.add` | `tempId`, `from`, `to` (each `{flowId, nodeId}`; `nodeId` may be `null`), `kind`, `label?` |
| `link.remove` | `linkId` |
| `layout.apply` | `flowId`, `algorithm` (`layered`, `tree`, `none`). Only when the user asks |

To reroute an arrow, use `edge.update` rather than deleting it and adding a new one.

## Kinds

- **Flow types:** `flowchart`, `architecture`, `sequence`, `mindmap`, `wireframe`, `freeform`.
- **Diagram nodes:** `start`, `end`, `step`, `decision`, `io`, `data`, `actor`, `system`, `screen`, `note`, `group`. Use `custom` only if nothing else fits. Keep labels to 6 words or fewer.
- **Content nodes:** `card`, `text`, `code`, `image`. Here `label` is the title and `body` is the text or code.
- **Edges:** `sequence`, `conditional`, `data`, `dependency`, `reference`. Every edge leaving a `decision` needs a `label`, such as "yes" or "no".
- **Links between flows:** `continues`, `details`, `uses`, `replaces`.

## `props` for content nodes

All values are strings.

| Prop | Values |
| --- | --- |
| `color` | `blue`, `green`, `yellow`, `purple`, `red`, `orange`, `gray`, `none` |
| `fill` | `header`, `full` |
| `size` | `title`, `subtitle`, `small` |
| `width`, `height`, `align` | Size and text alignment |
| `lang` | Code language |
| `fileId` | Image from `image_upload` |

## Example: fix a label and add a step

```json
[
  { "op": "node.update", "opId": "op-1", "nodeId": "nod_…", "patch": { "label": "Check the password" } },
  { "op": "node.add", "opId": "op-2", "flowId": "flw_…", "tempId": "tmp_lock", "kind": "step", "label": "Lock after 5 tries", "after": "nod_…" },
  { "op": "edge.add", "opId": "op-3", "flowId": "flw_…", "tempId": "tmp_e1", "from": "nod_…", "to": "tmp_lock", "kind": "sequence" }
]
```

For a whole flowchart, see [flowchart.json](../examples/flowchart.json).
