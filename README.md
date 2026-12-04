# chrome-skill

An Agent Skill that helps an image model make realistic polished chrome. You can either turn an element of an existing image into chrome (lettering, a logo, an object, a person, a building, water) or create a chrome object, lettering, logo, Y2K shape or wallpaper, in base, dark or milky mode.

## Install

```sh
npx skills add Playful-Design/chrome-skill
```
### example with your agent 
Copy the `chrome-image` folder into `~/.claude/skills/` (every project) or `.claude/skills/` (one project).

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

Prompt: "A chrome Instagram logo on a dark background." 

| Before · no skill | After · with skill |
| --- | --- |
| ![Before: thin pinkish metal outline](examples/instagram-before.jpg) | ![After: thick polished chrome logo](examples/instagram-after.jpg) |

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
  
## How it works
## Comparison on real images 

### Examples: without and with the skill on real designs

Same request, same model, one attempt each; only the skill differs. Each example shows the model where the difference is clearest.

### Editing an existing image

**"Turn the ice and the water around the sachet into chrome. Keep the sachet and the tennis balls as they are."** (Gemini 3 Pro Image)

![Sachet on ice: original, without skill, with skill](examples/marin.jpg)

**"Turn the person into chrome."** (GPT Image 2.5 Flare)

![Athlete poster: original, without skill, with skill](examples/athlete.jpg)

**"Turn the building into chrome."** (Nano Banana 2.1)

![Dome poster: original, without skill, with skill](examples/building.jpg)

### Creating

**"A liquid chrome desktop wallpaper."** (Gemini 3 Pro Image)

![Wallpaper: without skill, with skill](examples/wallpaper.jpg)

**"A dark-mode poster: the word JUICY in puffy bubble chrome letters with liquid chrome drips."** (Gemini 3 Pro Image)

![Bubble lettering: without skill, with skill](examples/bubble-text.jpg)

**"A Y2K logo in chrome: the word HALO in sharp gothic letters with a four-pointed sparkle."** (Nano Banana 2.1)

![Sharp gothic lettering: without skill, with skill](examples/sharp-text.jpg)

## What problems it solves

- **The scene gets replaced.** Without the skill, image models often drop the object into a forest, a dungeon or a neon backdrop when asked for a chrome object.
- **Lettering loses its style.** "Gothic" becomes merely angular, "bubble" becomes flat.
- **A studio is forced onto real images.** Edited objects reflect light boxes instead of the sky or room they sit in.
- **Dark mode turns black.** The object becomes black glass instead of silver on a dark background.
