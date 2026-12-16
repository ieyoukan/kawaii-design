# kawaii-design

Give UI itself cuteness, but when there are characters or works as content, UI plays a supporting role that makes them shine.

kawaii-design is a Skill for Claude Code, Codex, and other agents. It turns the Japanese idea of「かわいい」(familiarity, affection, the urge to protect) into UI — design driven by the main character, illustration, or product, with the screen built around them. It avoids the "cute slop" of pastel gradients and ✨.

### When there's a character

![Comparison: without Skill vs with kawaii-design. Same character art and profile, made into a yokan introduction page](docs/compare-character.webp)

Given the same character art and profile with "make a cute introduction page," without the Skill the character art is small inside a frame with decorations like moon and bells around it. With kawaii-design, the character art fills the screen height and breaks out of the frame, floating above the background with shadows and borders. The main character stands out most.

### Yumekawaii SNS

![Comparison: without Skill vs with kawaii-design. Same "yumekawaii Twitter-like SNS" request, resulting screens](docs/compare-sns.webp)

The same request — "make a timeline screen for a yumekawaii, Twitter-like SNS" — produced: pink, lavender, light blue, and white; frosted-glass UI over a marbled pastel background; avatars and post images in the same style.

Left: without Skill. Right: with kawaii-design. The only difference is whether `SKILL.md` was included. Original code is in [examples/compare/](examples/compare/).

### Change style with instructions

![4 timelines made with the same Skill. Simple, Liquid Glass, Glitter, Yokan SNS](docs/styles-sns.webp)

Timeline screens made by adding one phrase to the same Skill: "make it simple," "make it glossy Liquid Glass," "make it glitter glass." Liquid Glass is a custom glass where only the edge stretches the background and slightly picks up the palette color. Refraction is heavy, so it's used only in a few places like nav and buttons; posts are frosted glass. Glitter fades from the card edge inward like makeup glitter. The submit button is packed with glitter. Bottom right: SNS with yokan as a character — this looks cutest lined up, showing why this Skill prioritizes reading character. Original code is in [examples/sns/](examples/sns/).

## Installation

### Claude Code (recommended)

Install as a plugin. To use it in all projects:

```bash
claude plugin install kawaii-design --marketplace ieyoukan/kawaii-design
```

If an older Claude Code doesn't support `--marketplace`, run in two steps:

```bash
claude plugin marketplace add ieyoukan/kawaii-design
claude plugin install kawaii-design@ieyoukan
```

After installation, restart Claude Code or run `/reload-plugins` in the open session.

<details>
<summary>Single project only / team use</summary>

- **This project only**: Run the install command with `--scope local` in the project root folder where you launch Claude Code.
- **Team everyone**: Run with `--scope project` and commit the resulting `.claude/settings.json`. Each team member runs once in their own project copy:

  ```bash
  claude plugin marketplace add ieyoukan/kawaii-design
  claude plugin install kawaii-design@ieyoukan --scope project
  ```

</details>

<details>
<summary>Update / uninstall</summary>

- Update: `claude plugin update kawaii-design@ieyoukan`. You can also turn on automatic updates for ieyoukan in the Marketplaces of `/plugin`.
- Uninstall: `claude plugin uninstall kawaii-design@ieyoukan`

</details>

> [!NOTE]
> If you previously copied or symlinked to `~/.claude/skills/kawaii-design` or the project's `.claude/skills/kawaii-design` manually, delete it. Otherwise the old copy will be used instead of the plugin version.

### Codex

Install directly from this repository:

```
$skill-installer install https://github.com/ieyoukan/kawaii-design/tree/main/skills/kawaii-design
```

### Other agents (manual copy)

Copy the `skills/kawaii-design` folder to your agent's skills folder:

```bash
git clone https://github.com/ieyoukan/kawaii-design
# Claude Code (without plugin)
mkdir -p ~/.claude/skills && cp -r kawaii-design/skills/kawaii-design ~/.claude/skills/
# Codex
mkdir -p ~/.agents/skills && cp -r kawaii-design/skills/kawaii-design ~/.agents/skills/
```

For a single project only, copy into that project's `.claude/skills/` or `.agents/skills/`.

## Usage

In Claude Code, write `/kawaii-design` followed by what you want to do. If another Skill has a name conflict, use `/kawaii-design:kawaii-design`. In Codex, use `$kawaii-design`. You can just say "make it cute" or "make it yuru-kawaii" and the agent picks the Skill itself.

```
/kawaii-design make this login screen cute
/kawaii-design make my VTuber's introduction page. character art is in assets/
/kawaii-design make https://example.com product page with the product as the star
```

It investigates materials and brand colors, proposes a direction (Direction), then edits. Say "おまかせ" (leave it to me) and it goes all the way without confirmation.

On pages where the character's name is the star and there's no existing logo, it can propose a name logo after showing the first draft. Upon request, it creates editable SVG roughs colored per character or motif, and production memos for designers. SVG roughs are turned into images early so revisions can be compared.

## What it does

- **Investigate**: Check materials on screen or in the repo, brand colors and fonts, the person's official site, etc. Asks at most 3 questions about what's unclear.
- **Decide the star**: Per region, judge whether there's star content (Star mode) or not (Stage mode). If there is, UI steps back; if not, the UI itself shows cuteness.
- **Direction**: Decide dialect (yuru-kawaii, yumekawaii, one-tone, pop, retro, otona-kawaii), worldview, shape (round, round-corner, organic curve), background atmosphere, typeface, and motion.
- **Assemble**: Arrange shape, whitespace, color, typeface, words, icons, motifs, and motion in that order.
- **Check**: Render and verify — is the star buried, are there small texts or AI-like closing sections, is everything equally cute? Don't make everything claim attention.

## Philosophy

1. **Cute UI on its own**: Color, round corners, whitespace, typography, icons, light decoration create familiarity and affection.
2. **The star changes by situation**: If there's a character, product image, work, or game screen, that's the star.
3. **Cuteness as a foundation**: On empty screens, UI cuteness creates appeal. On screens with strong content, UI steps back and supports.

> Filling blank space with decoration is OK. Decoration that eats the star is NG.

## Samples

All made by an agent given only this Skill. Each HTML starts with a comment of the direction decided by the Skill.

| Sample | Content |
|---|---|
| [examples/youkan/](examples/youkan/) | Star example (Star mode). Introduction page starring a VRChat avatar. One-tone, wave edges, per-character entrance animation |
| [examples/compare/](examples/compare/) | Source of the comparison images above. `character/` (yokan introduction page) and `sns/` (yumekawaii SNS), each with without (`without/`) and with (`with/`) Skill |
| [examples/sns/](examples/sns/) | SNS varied by instruction. `simple/`, `liquid-glass/`, `glitter/` (glitter), `youkan/` (yokan SNS) |
| [examples/styles/liquid-glass/](examples/styles/liquid-glass/) | Yokan introduction page made with Liquid Glass. Glass edge color samples |

Some fonts and motion may not load with `file://`, so open with a local server:

```bash
cd examples && python3 -m http.server
# Open http://localhost:8000/youkan/
```

## Structure

| File | Content |
|---|---|
| [SKILL.md](skills/kawaii-design/SKILL.md) | Principles, Stage / Star mode, cuteness budget, work procedure, checklist |
| [character.md](skills/kawaii-design/references/character.md) | How to read character. Apparent age (child-like, teen, grown-up), temperament, tone of voice — deciding text, shape, color, motion |
| [kawaii-vs-cute.md](skills/kawaii-design/references/kawaii-vs-cute.md) | Translating "kawaii" into concrete design decisions |
| [dialects.md](skills/kawaii-design/references/dialects.md) | Yuru-kawaii, yumekawaii, one-tone, pop, retro, otona-kawaii, busa-kawaii |
| [anti-patterns.md](skills/kawaii-design/references/anti-patterns.md) | Decoration that eats the star, cute slop, small text, AI-like closing, fake cuteness |
| [tokens.md](skills/kawaii-design/references/tokens.md) | Defaults for round corners, whitespace, color, font, icons, motion |
| [shapes-and-patterns.md](skills/kawaii-design/references/shapes-and-patterns.md) | Choosing round / round-corner / organic curves, illustrating, section dividers, patterns |
| [name-logos.md](skills/kawaii-design/references/name-logos.md) | Character name logos, editable-color SVG roughs, texture in text, production memos for designers |
| [backgrounds-and-images.md](skills/kawaii-design/references/backgrounds-and-images.md) | Simple / transparent / yumekawaii backgrounds, finishing main images and shadows |
| [liquid-glass.md](skills/kawaii-design/references/liquid-glass.md) | Liquid Glass colors, edge refraction, glitter usage |
| [kawaii-glass.js](skills/kawaii-design/references/kawaii-glass.js) | Small dependency-free script. Adds glass edge refraction and color. Refraction is Chromium-only; other browsers become frosted glass |
| [kawaii-glitter.js](skills/kawaii-design/references/kawaii-glitter.js) | Small dependency-free script. Adds glitter fading from edge inward, and packed glitter. No motion |
| [refs.md](skills/kawaii-design/references/refs.md) | Techniques gathered from real sites |

## Companion skills

kawaii-design bundles two companion skills as Git submodules. After cloning, initialize them so Codex and Claude can load them:

```bash
git submodule update --init --recursive
```

- **Japanese copy**: `skills/yomiyasu/` — [nanaism/yomiyasu](https://github.com/nanaism/yomiyasu) — refines AI-generated Japanese into natural Japanese.
- **English copy**: `skills/humanizer/` — [blader/humanizer](https://github.com/blader/humanizer) — removes signs of AI-generated writing from English prose.

Both are MIT licensed and not bundled in `git clone` until you run the submodule update above.

## License

[MIT](LICENSE). Free to use, modify, and distribute. However, images (avatars, photos, product images) in `examples/youkan/` and `examples/compare/character/assets/`, and avatars appearing in `docs/compare-character.webp` and `docs/styles-sns.webp`, belong to their respective rightsholders and are outside the MIT scope.
