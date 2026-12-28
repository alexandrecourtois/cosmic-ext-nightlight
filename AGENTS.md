# Notes for AI agents

## Writing for users

The README, release notes (`docs/release-notes/`), `debian/changelog` and
AppStream release descriptions are read by users, not developers. Keep them
short and plain, and follow [docs/release-notes/README.md](docs/release-notes/README.md):

- Say what the user notices, not how the code works.
- One short sentence per item. Link to a doc for the details. First drafts
  are almost always too wordy, so cut each item down before showing it.
- No em dashes, no jargon, and don't explain design decisions.
- Don't join two sentences with a colon or semicolon. Use a period. A colon
  before a list, a command or a code block is fine.
- Leave out CI, test and internal changes.

Docs aimed at developers (like `docs/flatpak-design.md`) can go into as much
detail as they need. Code comments can't. See below.

## Writing code

Write code a person can read from top to bottom without stopping.

- Most code needs no comment. Use a clear name instead.
- When a comment is needed, say why in one or two lines. Don't repeat what the
  code says.
- Don't tell the history of old bugs or argue against designs we didn't pick.
  That belongs in the commit message.
- Put longer reasoning in `docs/architecture.md` or `docs/flatpak-design.md`.
- Always keep `SAFETY` notes, and short warnings about hardware, compositor and
  polkit behavior that the code can't show. Losing one brings the bug back.
- No em dashes in comments or log messages.
- Reuse what is there before writing a new helper. Don't add a wrapper,
  type or option for something used once unless it makes the code clearer.
- Keep functions short and files about one thing.

## Before opening a pull request

The person you are working with is responsible for this code. Help them
understand it before they submit it.

- Tell them in plain words what changed and why, and point out the parts you
  are least sure about.
- Ask them to read the diff and test the change on their own system.
- List what still needs testing, and give them the steps to test it.
- Don't open the PR until they say they have reviewed and tested it. If they
  choose to skip testing, write "Not tested" in the PR.
- Never say something was reviewed or tested when it wasn't.

## Pull requests

Write the description in short paragraphs, the way you would explain the change
to someone who uses the app but has never seen the code. Most PRs need two to
five sentences in total. Don't use headings, bold labels or bullet lists.

Cover these in order:

1. The problem. Say what the user noticed and why it happened, or link the issue.
2. The fix. Say what the app does now and how that solves the problem.
3. The testing. Say what was tested, and on what computer.

Keep it easy to read:

- Put a blank line between paragraphs. The problem and the fix can share one,
  but testing always gets its own.
- Keep each paragraph to two or three sentences. If it looks like a wall of
  text, split it.
- Describe the main change, not every change. If a PR adds a fade, talk about
  the fade. Don't list each setting, edge case, comment or README edit that came
  with it. The diff and commits already show those.
- Add a sentence when it helps the reader understand. Cut it when it only adds
  detail. Short is good, but clear matters more.
- Use everyday words. Leave out function names, file names and jargon unless the
  PR makes no sense without them.
- If the change does something a user might not expect, mention it.
- The writing rules at the top of this file apply here too.

Be honest about testing:

- Ask the person what they tested and what hardware they used. Never guess it or
  copy it from the example below or from an older PR.
- Passing `cargo test` is not the same as trying the change on a real screen.
  Don't make it sound like it is.
- If nobody has tried it, write "Not tested on hardware yet."
- If the change could affect logging out and back in, sleep and wake, external
  monitors, or the native package and the flatpak, say which of those still need
  checking. One sentence is enough.

Good:

> The sunset time we calculate can be off by around 30 minutes, so the tint
> could switch on while it was still light outside. To fix that, the tint now
> fades in slowly after sunset and fades out before sunrise, so being a little
> early is hard to notice.
>
> I tested it on my Razer Blade 15 with an RTX 3070 Ti and an Intel i7-12700K.

Bad, because it lists small details and never explains the point:

> **Changes**
> - Sunset to Sunrise fades the tint over an hour
> - Brightness fades along with the tint
> - Custom Schedule still switches at the times picked
> - README and the solar.rs comment now mention wide time zones

## Attribution

- Do not add `Co-Authored-By` trailers, `Generated with` footers, session
  links, or other AI credit lines to commits, pull requests, code comments, or
  docs.
