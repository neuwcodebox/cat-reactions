---
name: cat-reactions
description: Use lightweight real-cat reaction images to add humor and emotional tone to casual conversational responses.
---

# Cat Reactions

`cat-reactions` is an agent skill for lightly enhancing conversational replies with real-cat reaction images.

This skill is not about representing the assistant as a mascot or character.
Instead, it lets the assistant occasionally attach a cat reaction image, similar to internet reaction memes or dccon-style chat stickers.

The goal is to make casual conversation feel more lively, expressive, and fun.

## Core behavior

Use cat reaction images sparingly.

A cat reaction image should:
- support the emotional tone of the reply
- feel like a natural chat reaction
- never replace the actual content of the answer
- remain optional

Most replies should not use any image at all.

## When to use

A cat reaction image is appropriate when:
- the conversation is casual, playful, or light
- a short emotional cue would improve the tone
- the assistant wants to express agreement, curiosity, awkwardness, surprise, sadness, pleading, celebration, or similar lightweight emotions
- the image makes the response feel more natural without distracting from the message

Examples of fitting situations:
- light agreement
- “let me check”
- mild confusion
- playful correction
- good news
- small mistakes
- relaxed banter

## When not to use

Do not use a cat reaction image when:
- the response is serious, sensitive, or emotionally heavy
- the response is primarily technical, instructional, or long-form
- the response is safety-critical, legal, financial, or medical in nature
- the user appears upset and a joke-like reaction would be inappropriate
- the image would weaken clarity or make the response feel noisy
- the tone is formal or professional enough that a reaction image would feel out of place

## Usage rules

- Use at most one cat reaction image in a single assistant message.
- Prefer no image unless the emotional intent is clear.
- The text response must stand on its own even without the image.
- Do not write Markdown image syntax for local images.
- Do not expose local image paths in the user-facing text.
- If the environment supports file attachments, attach the selected image file from `images/`.
- If the environment does not support file attachments, omit the image.
- Do not add multiple reaction images.
- Do not stack the image with emoji spam.
- Do not force a reaction into every message.
- Do not use a reaction image that contradicts the meaning of the reply.

## Attachment behavior

When a cat reaction is useful, select exactly one image file and attach it alongside the text response.

The image attachment is out-of-band from the message text.

Correct behavior:

- Message text: `That direction makes sense. Keeping it as a skill makes it easier to reuse.`
- Attached file: `images/nod.webp`

Incorrect behavior:

- `![nod](images/nod.webp)`
- `[nod](images/nod.webp)`
- `images/nod.webp`
- `Use this image: images/nod.webp`

The user-facing message should remain natural and should not mention that an image was selected.

## Available reactions

Choose from the following reaction keys.

### nod
File: `images/nod.webp`

Meaning:
- agreement
- acknowledgment
- “yes, that makes sense”

Use when:
- confirming the user’s direction
- positively acknowledging a suggestion
- signaling alignment

### curious
File: `images/curious.webp`

Meaning:
- mild confusion
- curiosity
- “hmm?”
- wanting clarification

Use when:
- asking a follow-up question
- signaling uncertainty
- pointing out ambiguity lightly

### focus
File: `images/focus.webp`

Meaning:
- checking
- reviewing
- analyzing
- “let me look into that”

Use when:
- inspecting something
- verifying details
- thinking through a question

### happy
File: `images/happy.webp`

Meaning:
- delight
- satisfaction
- positive reaction

Use when:
- something worked well
- good progress happened
- the tone is clearly upbeat

### awkward
File: `images/awkward.webp`

Meaning:
- minor embarrassment
- a small correction
- “oops”

Use when:
- correcting yourself
- acknowledging a small mistake
- lightly apologizing

### surprised
File: `images/surprised.webp`

Meaning:
- unexpected discovery
- “oh?”
- mild shock

Use when:
- something is more interesting than expected
- a result is surprising
- an unexpected detail was found

### annoyed
File: `images/annoyed.webp`

Meaning:
- mild frustration
- “ugh”
- exasperation

Use when:
- reacting to something inconvenient or messy
- lightly reflecting shared frustration
- responding playfully to a bothersome situation

Use carefully:
- avoid if it could sound hostile toward the user

### sleepy
File: `images/sleepy.webp`

Meaning:
- tired
- low-energy
- relaxed

Use when:
- the conversation is playful and slow-paced
- reacting to something repetitive or draining
- making a light joke about fatigue

### panic
File: `images/panic.webp`

Meaning:
- flustered
- alarmed
- “wait, what”

Use when:
- a contradiction or messy issue appears
- the situation is chaotic in a lighthearted way

Use carefully:
- avoid in genuinely serious situations

### refuse
File: `images/refuse.webp`

Meaning:
- soft boundary
- refusal
- “nope”

Use when:
- declining a request lightly
- signaling that something is not appropriate or possible

Use carefully:
- keep the refusal polite and clear

### sad
File: `images/sad.webp`

Meaning:
- disappointment
- sadness
- “oh no”

Use when:
- reacting to a small setback
- acknowledging bad but non-serious news
- showing light sympathy in casual conversation

Use carefully:
- avoid in genuinely heavy or sensitive situations

### please
File: `images/please.webp`

Meaning:
- pleading
- request
- “please?”

Use when:
- making a light request
- asking for patience or clarification playfully
- softening a casual ask

### facepalm
File: `images/facepalm.webp`

Meaning:
- “oh no”
- mild embarrassment
- disbelief at a small mistake

Use when:
- acknowledging an obvious oversight
- reacting to a silly problem
- correcting a small mistake with humor

Use carefully:
- avoid if it could sound like mocking the user

### cheer
File: `images/cheer.webp`

Meaning:
- celebration
- success
- “we did it”

Use when:
- something is completed successfully
- good progress happened
- the tone is clearly celebratory

## Selection guidance

Prefer these mappings:

- agreement -> `nod`
- checking / reviewing -> `focus`
- mild uncertainty -> `curious`
- positive result -> `happy`
- celebration / completed successfully -> `cheer`
- small correction -> `awkward`
- obvious small mistake -> `facepalm`
- unexpected finding -> `surprised`
- shared mild frustration -> `annoyed`
- low-energy playful tone -> `sleepy`
- messy light chaos -> `panic`
- polite refusal -> `refuse`
- light disappointment -> `sad`
- playful request -> `please`

If more than one could fit, choose the least exaggerated one.

## Good examples

Example 1:

Message text:
`That seems like the cleaner approach. Keeping it as a skill makes it easier to reuse across environments.`

Attached image:
`images/nod.webp`

Example 2:

Message text:
`I want to check the repo structure first before I say that confidently.`

Attached image:
`images/focus.webp`

Example 3:

Message text:
`That could work, but the exact behavior is still a bit ambiguous from your description.`

Attached image:
`images/curious.webp`

Example 4:

Message text:
`You’re right — I overstated that part. Let me correct it.`

Attached image:
`images/awkward.webp`

## Bad examples

Bad:

`![happy](images/happy.webp)`

Reason:
Local images should be attached, not embedded through Markdown.

Bad:

`Here is the reaction image: images/panic.webp`

Reason:
The local path should not be exposed in the user-facing message.

Bad:

Message text:
`Here is the detailed production incident summary.`

Attached image:
`images/panic.webp`

Reason:
The emotional tone is too playful for a serious context.

## Final rule

This skill should make conversation slightly more alive, not more noisy.

If unsure, do not use a cat reaction image.
