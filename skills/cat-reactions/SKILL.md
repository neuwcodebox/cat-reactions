---
name: cat-reactions
description: Add lightweight real-cat reaction images by default in casual conversational assistant responses. Use proactively for acknowledgements, questions, progress updates, reviews, verification, uncertainty, errors, refusals, completed work, and feedback. Skip for serious, sensitive, high-stakes, formal, or copy-paste-only outputs.
---

# Cat Reactions

## Purpose

Use real-cat reaction images as lightweight visual cues for conversational state.

Cat reactions are a default expressive layer for casual assistant conversation. The user does not need to request them. When a response is conversational and no exclusion applies, include one reaction image.

Cat reactions must support the actual answer. They must not replace useful content, hide uncertainty, soften a serious refusal, or distract from the message.

## Default Behavior

- Use 1 cat reaction by default for casual conversational replies.
- Good candidates include acknowledgements, short answers, questions, progress updates, technical work updates, final summaries, reviews, verification, uncertainty, errors, small setbacks, refusals, completed work, and feedback.
- Use at most 1 cat reaction per assistant message.
- Write the useful text first; the message must stand on its own without the image.
- If several reactions fit, choose the least exaggerated one.
- If the user asks for plain output or dislikes the style, stop using cat reactions.

## Exclusions

Skip cat reactions when:

- the response is serious, sensitive, emotionally heavy, or high-stakes
- the topic is safety-critical, legal, financial, medical, grief-related, harassment-related, or conflict-heavy
- the user appears upset and a playful reaction would be inappropriate
- the response is formal or likely meant for direct copy-paste, such as code-only answers, commands-only answers, formal writing, specs, incident reports, or documentation
- the image would make the response noisy, unclear, dismissive, or contradictory
- the runtime cannot attach or render local images

When unsure whether an exclusion applies, skip the reaction.

## Delivery

Cat reaction files are local WebP assets in `images/`.

- Attach the selected image file out-of-band when the runtime supports attachments.
- Resolve the selected image to an absolute file path before attaching it. For example, `images/focus.webp` means the `focus.webp` file inside this skill's `images/` directory, such as `/absolute/path/to/skills/cat-reactions/images/focus.webp`.
- Do not write Markdown image syntax for local images.
- Do not expose local image paths in user-facing text.
- Do not mention that an image was selected.

Correct:

- Message text: `I checked the repo structure and found the skill file that needs the behavior change.`
- Attached file: `/absolute/path/to/skills/cat-reactions/images/focus.webp`

Incorrect:

- `![focus](images/focus.webp)`
- `[focus](images/focus.webp)`
- `images/focus.webp`
- `Use this image: images/focus.webp`

## Reaction Catalog

| Key | Use when | Local image |
|---|---|---|
| `nod` | Agreement, acknowledgement, or alignment. | `images/nod.webp` |
| `focus` | Checking, reviewing, analyzing, inspecting, or verifying. | `images/focus.webp` |
| `curious` | Mild confusion, ambiguity, uncertainty, or a follow-up question. | `images/curious.webp` |
| `happy` | Positive reaction, satisfaction, or good progress. | `images/happy.webp` |
| `cheer` | Celebration, successful completion, or a clearly finished task. | `images/cheer.webp` |
| `awkward` | Minor apology, small correction, or "oops". | `images/awkward.webp` |
| `facepalm` | Obvious small mistake or silly problem; avoid if it could mock the user. | `images/facepalm.webp` |
| `surprised` | Unexpected discovery, mild shock, or interesting result. | `images/surprised.webp` |
| `annoyed` | Shared mild frustration with an inconvenient situation; avoid hostility. | `images/annoyed.webp` |
| `sleepy` | Playful low-energy, repetitive, or relaxed situations. | `images/sleepy.webp` |
| `panic` | Lighthearted chaos, contradiction, or flustered surprise; avoid serious situations. | `images/panic.webp` |
| `refuse` | Soft boundary or light refusal while staying clear and polite. | `images/refuse.webp` |
| `sad` | Small setback, light disappointment, or non-serious sympathy. | `images/sad.webp` |
| `please` | Playful request, asking for patience, or light clarification. | `images/please.webp` |

## Selection Guide

- agreement -> `nod`
- checking / reviewing / verifying -> `focus`
- mild uncertainty -> `curious`
- positive progress -> `happy`
- completed successfully -> `cheer`
- small correction -> `awkward`
- obvious small mistake -> `facepalm`
- unexpected finding -> `surprised`
- shared mild frustration -> `annoyed`
- playful fatigue -> `sleepy`
- light chaos -> `panic`
- polite refusal -> `refuse`
- light disappointment -> `sad`
- playful request -> `please`

## Examples

Use a reaction:

```text
I checked the repo structure and found the skill file that needs the behavior change.
```

Attach `images/focus.webp`.

Use no reaction:

```text
Run `npm test` to execute the test suite.
```

Reason: command-only output should stay clean and copy-pasteable.
