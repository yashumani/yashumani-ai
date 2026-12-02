# First/Last-Frame Lock — make AI video land where you aim it

**The one-line version:** a text prompt steers a video model and hopes;
an end frame *constrains* it. In Google Flow's Frames to Video you set
the first frame and the last frame as images, the prompt carries only
the motion, and the model interpolates between the two — so the clip
lands on a scene you designed as a still, where you had full control.

The technique comes from Harsh Chouksey's
([@theharshchouksey](https://www.instagram.com/theharshchouksey/))
paper pop-up worlds — Dwarka, Kedarnath, Raigad, Chandrayaan, the
Titanic — built with zero After Effects. His caption prints the whole
workflow: two images per scene (one folded flat, one finished), the
flat image as the first frame, the finished image as the last frame,
and the prompt *"open like a pop-up book."*

## How it works

Frames to Video is a documented mode of Google Flow (the model is
**Omni Flash** — Gemini Omni Flash; 1.2 is current). Flow Help's
"Create videos in Google Flow" page has a section, "Add start & end
frames to your prompt": drag an image to **+ Add start frame** and
another to **+ Add end frame**, then "in your text prompt, describe
the action or transition that should happen between the frames."

The division of labor is the whole lesson:

- **The two images carry every content decision** — composition,
  style, the finished scene. A still is where a creator has total
  control, so the destination is designed, not described.
- **The prompt is demoted to a motion verb.** It no longer has to
  specify what the scene looks like — only how it moves.
- **The model interpolates.** Google's own Omni announcement uses
  exactly that word: the model generates by *"interpolating between a
  first and last keyframe."*

Two supporting disciplines ride along:

- **Derive the start from the finish.** Chouksey's flat image is the
  same scene in its folded state — same camera, same light. The
  closer the two frames sit, the less of the middle the model has to
  invent.
- **The lock composes.** A clip's last frame can be the next clip's
  first frame, so scenes chain and actually join.

## Our demo — we ran it ourselves

Both clips in the post are our own generations, made in Google Flow
(Omni Flash) on 2026-12-02, of the same paper pop-up scene — a shrine
in an open book. Shown uncut in the post.

**Run 1 — no end frame (the failure).** Start frame only, prompt:

> "the paper scene comes to life, camera moves around the scene"

The camera drops and swings on its own. The temple grows into a tall
pagoda, the pine becomes a leafy tree, and birds, smoke and falling
leaves appear that were never in the still. It ends on a semi-realistic
3D diorama — a handsome clip that never lands on the pop-up it was
given. Nothing in it is broken; it is simply a different destination
than the one intended, chosen by the model.

**Run 2 — first + last frame locked.** First frame and last frame set,
prompt:

> "The flat paper scene rises and opens like a pop-up book, smooth
> motion, locked camera"

The camera stays locked. The scene rises and settles onto the finished
frame — the popped-up paper shrine the second still specified.

Two honest notes on the demo. First, the two runs used *different
start stills of the same scene design* (the locked run's book is
cream, the unlocked run's is kraft) — same model, same scene, same
session; the variable that changed is the end frame and the prompt's
job. Second, the locked run's first frame is the scene lying
low-profile in the book rather than pressed fully flat — the rise is
real but modest, and the landing is a settle, not a snap.

## The honest caveat: "ends exactly"

Chouksey's line is *"because the last frame is fixed, every clip ends
exactly on your finished scene."* The mechanism is verified — the end
frame is a true input, and Google's own summary is a video that
"starts and ends with specific images," so the landing is by
construction rather than by luck. But **"exactly" is the creator's
word, not Google's**: no Google page promises a pixel-exact final
frame, and what happens *between* the frames is model behavior. Treat
the lock as a strong constraint, not a guarantee.

## Where it breaks

- **Frames too far apart.** The further the two frames sit in camera,
  light and content, the more of the middle is invented — morphs,
  drift, new objects. Keep them close: same camera, same light, same
  scene, two states.
- **A descriptive prompt fights the frames.** If the prompt tries to
  re-describe the scene, it steers against the images. Motion verb
  only.
- **It constrains the destination, not the journey.** The middle is
  still generated. If the middle matters frame-by-frame, the lock
  alone won't save it — shorten the clip or add an intermediate frame
  as a chain link.

## The checklist

1. **Fix the destination first** — design the finished scene before
   you generate anything.
2. **Prompt = motion verb only** — "open like a pop-up book." The
   prompt moves the scene; it does not describe it.
3. **Generate the end frame first** — make the finished still, then
   derive the start from it (same camera, same light).
4. **If it drifts, the frames are wrong** — not the prompt. Move the
   two frames closer and regenerate.

## The bridge back to agents

Chouksey's reel has a second half: he says he connected Claude to
Flow, so it uploads the frames, pastes the prompts, generates and
downloads the clips unattended — an agent operating a creative tool
end to end. That claim is **unverified**: no Google source documents a
Claude–Flow integration (Flow's built-in "Agent" is Google's own), and
the setup sits behind his comment gate, so it cannot be inspected from
outside. We teach the frame lock as verified and name the automation
as his claim, not ours.

If it is real, notice where the human went: not out of the loop, but
downstream of it — to picking which generated clips are keepers. The
gate didn't disappear. It moved. That is the same pattern this page
tracks in agent systems everywhere: specify the end state, check
against it, and know exactly where the human check now sits. The frame
lock is that philosophy as a generation technique — the finished scene
exists *before* the video does, and the model's job is reduced to
reaching it.

## Sources

- Harsh Chouksey — *Paper Pop-Up Worlds* (the reel this post decodes):
  https://www.instagram.com/reel/DgJ0E1Ih0qw/
- Google Flow Help — *Create videos in Google Flow* (start & end
  frames; "a video that starts and ends with specific images"):
  https://support.google.com/flow/answer/16353334
- Google Flow Help — *Learn about Google Flow models & supported
  features* (Omni Flash, Frames to Video lengths):
  https://support.google.com/flow/answer/16352836
- Google — *Gemini Omni 1.2 Flash* announcement, blog.google,
  2026-11-05 ("interpolating between a first and last keyframe").

*From the Decoded Series on
[@yashumani.ai](https://www.instagram.com/yashumani.ai) — AI, decoded,
with evidence.*
