# Design system

An editorial look in full-width colour bands: near-black, pale cream and burnt
orange, with a large light serif over a plain sans. Read this before you edit a page.

## Colours

| Name | Value | Use |
|---|---|---|
| Black | `#020406` | Main background, text on cream and orange |
| Cream | `#f9ffd7` | Light bands, text on black, primary buttons |
| Orange | `#cb8642` | One band per page, small accents on black, the form button |
| Orange for text on cream | `#7c430c` | Orange `#cb8642` is too pale for text on cream |

On `profile.html` the paper cards keep their publisher colours. They carry information.

## Type

- **Newsreader**, weight 300, for h1 and h2. Tight tracking (-0.045em to -0.05em).
  Italic only for the single line in "My story".
- **Montserrat** for everything else. Item titles are weight 700.

## Layout

- The home page is a stack of bands: hero photo, story with logos, career
  and education, photo strip, services, work, EnVisor projects, knowledge, papers, press,
  abroad, photos, ideas, questions, contact, footer. Longer detail sits behind a click
  (`.acc` lists, extra papers, photo grid) or on `profile.html`.
- Two columns: heading on the left, text on the right. One column below 760px.
- Buttons are pills. Photos on bands get the warm brown wash in `.band`.

## Photos

- Show photos whole. The gallery sizes each photo by its own shape (`--r` is width
  divided by height). Only the hero and contact backgrounds are cropped.
- Every photo has a caption: what it shows, where, when. The full description opens on click.
- Gallery copies are in `home/g/` (960px wide WebP). The dialog loads the original file.
- To add a photo, copy a `<figure>` in `#photos`, set `data-c`, `--r`, `data-full` and
  `data-d`. The slideshow and the category buttons read the same figures.
- EnVisor project pictures in `home/e/` are stock footage. Keep the note that says so.

## Motion

- Headings rise word by word, photos open from the top, the career lines draw in, the
  15% to 77% bars grow, and the photo strip drifts.
- A script adds the `anim` class only when the visitor allows motion. Without it, all
  content is visible and nothing moves.
- The photo strip and the slideshow stop on hover, on focus and with their Pause button.
  Keep all three. With reduced motion the slideshow waits for Play.

## Rules

- Press items quote real coverage and link to it. Do not write testimonials.
- Figures on the home page must also appear on `profile.html`.
- EnVisor projects come from `projects.js` and `experts.js` on envisor.org. Each one names
  the expert and the organisation they worked with. The founder's own studies come first.
- Career order: newest first, with Founder of EnVisor last.
- One public email on every page: qashtalani.haramaini@envisor.org.
- The contact form opens WhatsApp or the visitor's email app. It does not store anything.
- Old one-page links such as `/#research` are sent to `profile.html` by a script on
  the home page. Keep it.

## Pages

| Page | Notes |
|---|---|
| `index.html` | Home, own styles. Photos in `home/` |
| `profile.html` | Full profile: all sections of the earlier home page |
| `expertise.html`, `interest.html` | Black variant |
| `energy-expert.html`, `ahli-energi.html` | Cream variant |
| `insights.html` | Private analytics view, not restyled |
| `index-classic.html` | Earlier design, kept as it was |

## How to check a change

1. Open the page at 1440px, 768px and 390px. Nothing scrolls sideways.
2. The console shows no errors.
3. Press Tab from the top: the skip link shows first and focus rings are visible.
