# PackRat brand assets

Use these files to link to PackRat, feature it in a project, or write about it.

## Icons

The mascot has a transparent background and reads well on light and dark pages.

| Preview | Best for | Download |
| --- | --- | --- |
| <img src="../icon.svg" alt="PackRat icon" width="96"> | README headers, avatars, launchers and square links | [SVG](https://raw.githubusercontent.com/Shilo/pack-rat/main/icon.svg) |

## Social preview

The website and the GitHub repository share this 1280 × 640 image. [Download PNG](https://shilo.github.io/pack-rat/og.png).

<img src="brand/og.png" alt="The PackRat mascot beside the name PackRat and the line Runtime content packs for Godot" width="640">

## Colors

| Name | Hex | Use |
| --- | --- | --- |
| Package Tan | `#F6C98D` | Mascot fill and the name on the social preview |
| Cocoa | `#8A5729` | Mascot outline and details |
| Dark Cocoa | `#2B1B0F` | Social preview background |
| Cream | `#FFF3E2` | Description on the social preview |

## Link to PackRat

Save `icon.svg` in your site's `/brand/` folder as `packrat.svg`.

```html
<a href="https://github.com/Shilo/pack-rat">
  <img src="/brand/packrat.svg" alt="PackRat" width="48" height="48">
</a>
```

## Usage guidelines

- Write **PackRat** as one word with a capital P and R. Use `pack-rat` for the repository and `pack_rat` for the addon folder.
- Leave at least the width of one of the mascot's eyes clear around the icon.
- Keep the proportions and colors intact. Don't stretch, rotate, recolor or add effects to the artwork.
- Use a plain background with enough contrast.
- Don't use the artwork as your own mark or suggest that PackRat endorses or sponsors your project.

PackRat uses the [MIT license](../LICENSE). For questions about the artwork, [open an issue](https://github.com/Shilo/pack-rat/issues/new).

---

## Maintaining the brand artwork

PackRat is a rat and a package in one: rounded ears, whiskers and a box-shaped face. It should feel friendly, lightweight and practical.

The master is [icon.svg](../icon.svg), which is also the Godot project icon. It uses only Package Tan and Cocoa. Don't add a background plate or highlight colors unless the whole palette is revisited.

The social preview's master is [brand/og.svg](brand/og.svg), with its lettering converted to paths. After editing it, export the PNG from the repository root.

```sh
npx @resvg/resvg-js-cli docs/brand/og.svg docs/brand/og.png
```

After deploying, upload that exact PNG under **Settings → General → Social preview** on GitHub. The demo page already references the hosted image.
