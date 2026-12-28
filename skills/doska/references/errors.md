# Errors

An error reply has a `code`, a `message` and a `hint`. Follow the `hint`: it says what to do next.

| Code | Meaning | Do this |
| --- | --- | --- |
| `WSB_NOT_YOUR_TURN` | Someone else has the turn, or the turn isn't yours | Don't write. Check `turn_state` and tell the user |
| `WSB_TURN_EXPIRED` | Your turn ran out | `turn_begin` again, re-read, continue |
| `WSB_STALE_REVISION` | The flow changed after you read it | `flow_diff` from your revision, rebuild the change, resend with the new `baseRevision` |
| `WSB_OUT_OF_SCOPE` | The change touches a flow outside your turn | End the turn and open one with the right scope |
| `WSB_FLOW_LOCKED` | The flow is archived | Ask the user before doing anything else |
| `WSB_VALIDATION` | The input is wrong | Read the message, fix that field, resend |
| `WSB_LIMIT_EXCEEDED` | Too much in one go | Split it into parts |
| `WSB_RATE_LIMITED` | Too many calls | Wait, then make fewer calls |
| `WSB_FORBIDDEN` | No permission for this board | Tell the user. Don't look for a way around it |
| `WSB_NOT_FOUND` | Wrong ID, or nothing there to render | Check the ID with `board_index` |
| `WSB_INTERNAL` | Server fault | Try once more, then tell the user |

If the same call fails twice, stop and explain the problem to the user.

## A change became a proposal

A reply with `routedToProposal: true` isn't an error. The change is waiting for a person to accept it, because the board is in suggest mode, the flow is in review or approved, or the operation is protected. Tell the user to accept it on the board.
