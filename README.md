# chrome-skill

An Agent Skill that helps an image model make realistic polished chrome. You can either turn an element of an existing image into chrome (lettering, a logo, an object, a person, a building, water) or create a chrome object, lettering, logo, Y2K shape or wallpaper, in base, dark or milky mode.

## Install

```sh
npx skills add Playful-Design/chrome-skill
```

Or clone it straight into your skills folder, `~/.claude/skills/` (every project) or `.claude/skills/` (one project):

```sh
git clone https://github.com/Playful-Design/chrome-skill.git ~/.claude/skills/chrome-skill
```

Then ask in plain words, with or without an image:

```
Turn the building into chrome.
The word Playful in puffy chrome bubble lettering on a light background.
A milky chrome phone wallpaper with soft waves.
```

## Before and after examples

### Creating from scratch

Same request and same model; on the left without the skill, on the right with it.

Prompt: "Create a liquid chrome wallpaper with deep glossy folds and soft silver reflections." 

| Before · no skill | After · with skill |
| --- | --- |
| ![Before: repetitive striped metal](examples/background-before.jpg) | ![After: thick liquid silver with deep folds](examples/background-after.jpg) |

Prompt: "A chrome logo for a music app called ECHO: a round sound-wave icon next to the word ECHO." 

| Before · no skill | After · with skill |
| --- | --- |
| ![Before: flat chrome logo on black](examples/logo-before.jpg) | ![After: polished chrome logo in relief](examples/logo-after.jpg) |

### Turning an existing image into chrome

Prompt: "Turn the black lettering of this post into chrome. Keep everything else as it is." 

| Original | With skill |
| --- | --- |
| ![Original: poster with black lettering](examples/type-original.jpg) | ![With skill: chrome lettering, rest of the poster unchanged](examples/type-after.jpg) |

Prompt: "Turn the statue into chrome." 

| Original | With skill |
| --- | --- |
| ![Original: white marble statue of a woman](examples/sculpture-original.jpg) | ![With skill: the same statue in polished chrome](examples/sculpture-after.jpg) |


## Why this skill exists

### What designers struggle with

Chrome is one of the hardest materials to fake. It has no colour of its own: everything you see on it is a reflection of its surroundings. Getting it right usually means 3D software, a lit studio or an HDR environment, and careful work on the reflections, the highlights and the dark areas that give the metal its volume. Painting it by hand rarely holds up well, one wrong reflection and it reads as grey plastic, flat designs or too reflective with its environment.

### What models struggle with

Image models already know roughly what chrome looks like, but they keep making the same mistakes:

- **The scene gets replaced** : Asked for a chrome object, they drop it into a forest, a dungeon or a neon street.
- **A studio is forced onto real images** :  An edited object reflects light boxes and a glass roof instead of the sky or room it sits in, and the studio sometimes appears in the picture itself.
- **The metal gets flattened**  : Wallpapers turn into pure black and white, or a flat panel with a ceiling above it, instead of thick liquid metal.
- **Lettering loses its style** : "Gothic" becomes merely angular, "bubble" becomes flat, and neon or rainbow tints creep in.
- **Dark mode turns black** : The object becomes black glass instead of silver on a dark background.
- **Edits spill over** : Neighbouring elements turn silver, or the metal mirrors the text printed around it.

### Why use a skill?

Because chrome is only a mirror, the result depends entirely on what the metal reflects. The skill tells the model where that reflected world comes from and what makes the metal read as metal, so you get the same quality from one model to another, in one sentence.


## How it works


### 1. Two kinds of requests

| Request | What the chrome reflects |
| --- | --- |
| **Editing part of an image**: an object, a person, a building, water | The world of the image itself. The skill first reads whether the picture is outdoors (sky, daylight), indoors (a room, window light) or a flat graphic design (a soft neutral world tinted by the page), then matches the direction, colour and brightness of its light. No studio. |
| **Creating**, or editing lettering, logos and graphic shapes | A studio chosen for the target, described only as reflections inside the metal. |

### 2. Studios by target

| Target | Look |
| --- | --- |
| Sharp shapes: stars, bolts, blades, Y2K and gothic lettering | Crisp chamfered facets, every facet either bright or dark, with a sharp ridge |
| Bubble and rounded lettering | Round puffy profile, broad smooth highlights, large dark areas below |
| Small objects: keys, jewellery, bottles | Product-photo look, soft highlights that follow the curves, gentle contrast |
| Blobs, drips, liquid shapes, sculptures | Pale overhead light, restrained exposure, thick volumes, wide smooth holes |
| Wallpapers | Only metal, edge to edge, seen from above: thick liquid silver with rounded swells and soft folds; about half of the surface in mid silver greys |
| Buttons and icons | A balance of the above, with a dark area overhead for round buttons |

These are starting points: if you ask for a specific mood or lighting, your request wins.

### 3. Modes

| Mode | Look |
| --- | --- |
| **base** (default) | Clean, bright polished chrome |
| **dark** | The metal stays silver; only the world around it is dark. Never black obsidian |
| **milky** | Soft, pale, low-contrast satin chrome, like liquid pearl-grey metal |

### 4. What always applies

- Chrome has no colour of its own: it is a mirror, brighter at grazing angles, and reads through contrast between dark and bright reflections.
- The metal is still: no sparkles, flares or light sweeps.
- Lights exist only inside the reflections: no lamps, studio or sky drawn in the picture.
- When editing, only the named element changes; layout, outlines, spelling and detail (feathers, folds, engraving) are kept, and the metal never spills onto its surroundings.




## Comparison on real images 

### Examples: without and with the skill on real designs

Same request, same model, one attempt each; only the skill differs. Each example shows the model where the difference is clearest.

### Editing an existing image

**"Turn the ice and the water around the sachet into chrome. Keep the sachet and the tennis balls as they are."** (Gemini 3 Pro Image)

![Sachet on ice: original, without skill, with skill](examples/marin.jpg)

**"Turn the person into mill chrome."** (GPT Image 2.5 Flare)

![Athlete poster: original, without skill, with skill](examples/milky.jpg)

**"Turn the building into chrome."** (Nano Banana 2.1)

![Dome poster: original, without skill, with skill](examples/building.jpg)

### Creating

**"A liquid chrome desktop wallpaper."** (Gemini 3 Pro Image)

![Wallpaper: without skill, with skill](examples/wallpaper.jpg)

**"A dark-mode poster: the word JUICY in puffy bubble chrome letters with liquid chrome drips."** (Gemini 3 Pro Image)

![Bubble lettering: without skill, with skill](examples/bubble-text.jpg)

**"A Y2K logo in chrome: the word HALO in sharp gothic letters with a four-pointed sparkle."** (Nano Banana 2.1)

![Sharp gothic lettering: without skill, with skill](examples/sharp-text.jpg)

## Your words come first !

What makes this skill useful is its reliability. Indeed, the result reads as real chrome and the model sticks to what you asked instead of inventing its own scene. But it never locks you into one look. Your request always comes first, so you can set the reflections, the light, the background or the mode and then the chrome follows. Same button, same skill, six different prompts (GPT Image 2.5 Flare):

| Prompt | Result |
| --- | --- |
| "A chrome pill-shaped UI button with the label Get started." | ![Default chrome button](examples/button-default.jpg) |
| "… with almost no reflections: smooth, calm metal." | ![Calm satin chrome button](examples/button-calm.jpg) |
| "… lighter and brighter." | ![Light bright chrome button](examples/button-light.jpg) |
| "… darker, dark mode." | ![Dark mode chrome button](examples/button-dark.jpg) |
| "A milky chrome pill-shaped UI button with the label Get started." | ![Milky chrome button](examples/button-milky.jpg) |
| "… lit by daylight from outside, reflecting the sky." | ![Chrome button reflecting a blue sky](examples/button-outdoor.jpg) |


