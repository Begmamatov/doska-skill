# Tools

Every tool except `board_list` takes a `boardId`. `?` marks optional fields.

## Read (no turn needed)

| Tool | Input | Use it to |
| --- | --- | --- |
| `board_list` | | See the boards you can access |
| `board_index` | `includeArchived?`, `group?` | See the flows on a board. Start here |
| `flow_resolve` | `query` | Find the flow a phrase refers to |
| `flow_read` | `flowId`, `level?` (`outline`, `full`), `part?`, `includeResolvedComments?` | Read a flow as text |
| `flow_render` | `flowId`, `scale?`, `includeProposals?` | See a flow as an image |
| `flow_diff` | `fromRevision`, `toRevision?`, `flowId?` | See what changed since you last read |
| `node_get` | `nodeIds` | Read particular nodes in full |
| `selection_get` | | See what the user has selected ("fix this") |
| `image_read` | `fileId` | Look at an image on the board |
| `comment_list` | `flowId?`, `status?`, `kind?`, `anchorId?` | Read comments and questions |
| `turn_state` | | See whose turn it is |
| `revision_list` | `flowId?`, `limit?`, `before?` | See the history |

## Write

| Tool | Input | Use it to |
| --- | --- | --- |
| `turn_begin` | `scope`, `intent` | Open a turn |
| `board_explain` | `turnId`, `baseRevision`, `key` or `flowId`, `title`, `rows`, `rationale`, `subtitle?`, `arrows?`, `summary?`, `dryRun?` | Put a whole explanation on the board |
| `changes_apply` | `turnId`, `baseRevision`, `ops`, `rationale`, `dryRun?` | Make [precise edits](changes-apply.md) |
| `image_upload` | one of `svg`, `url`, `data`, or none | [Upload an image](images.md) |
| `turn_end` | `turnId`, `summary`, `reasoning?`, `openQuestions?`, `next?` | Finish and save |
| `turn_abandon` | `turnId`, `reason` | Cancel the turn |
| `comment_add` | `anchor`, `kind`, `body`, `blocking?`, `replyTo?` | Leave a `note`, `question`, `issue`, `decision` or `todo` |
| `comment_resolve` | `commentId`, `note?` | Close a comment |
| `revision_restore` | `turnNumber`, `flowId?` | Go back to an earlier state. Only when the user asks |

A comment `anchor` is `{"type": "board"}`, or `{"type": "flow" | "node" | "edge", "id": "…"}`, or `{"type": "region", "rect": {"x", "y", "w", "h"}}`.

## `board_explain` limits

- 1–12 rows, 1–12 blocks per row (2–4 look best), up to 40 extra arrows.
- Title: up to 120 characters.
- One call may produce at most 100 operations. Split anything larger: create the first part, then continue with `flowId`.
- `connect: true` on a row draws arrows between its blocks in order.
- `arrows` refer to block `id`s: 1–24 characters from `A-Z a-z 0-9 _ -`, unique within the call.
- Colours: `blue`, `green`, `yellow`, `purple`, `red`, `orange`, `gray`, `none`.

## Choosing a flow

Use the first rule that gives exactly one flow, and name it in the `turn_end` summary.

| Rule | The flow is |
| --- | --- |
| `R-SEL-01` | The one whose ID (or node ID) the user gave |
| `R-SEL-02` | The one the user named |
| `R-SEL-03` | The one the user has selected on the canvas |
| `R-SEL-04` | The one in the user's last handoff |
| `R-SEL-05` | The board's focus flow |
| `R-SEL-06` | The only one changed in the user's last turn |
| `R-SEL-07` | The only unarchived one on the board |
| `R-SEL-08` | None of the above: ask, listing the candidates |

`flow_resolve` applies these rules for you. Never guess between two flows.
