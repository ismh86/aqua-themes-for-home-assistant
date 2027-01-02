# Aqua Themes for Home Assistant

Eight Home Assistant themes inspired by the history of the Mac, from the first version of Aqua to Liquid Glass.

![The Original theme on Home Assistant's demo dashboard](docs/original-light.jpg)

## The Themes

| Theme | Light | Dark |
|---|---|---|
| **Aqua: Original**<br>Mac OS X 10.0 Cheetah and<br>10.1 Puma | <a href="docs/original-light.jpg"><img src="docs/original-light.jpg" width="260" alt="Original in light mode: pale blue striped cards over a deep blue wallpaper"></a> | <a href="docs/original-dark.jpg"><img src="docs/original-dark.jpg" width="260" alt="Original in dark mode: dark blue striped cards over a midnight blue wallpaper"></a> |
| **Aqua: Pinstripes**<br>Mac OS X 10.2 Jaguar | <a href="docs/pinstripes-light.jpg"><img src="docs/pinstripes-light.jpg" width="260" alt="Pinstripes in light mode: soft white cards over light gray stripes"></a> | <a href="docs/pinstripes-dark.jpg"><img src="docs/pinstripes-dark.jpg" width="260" alt="Pinstripes in dark mode: glossy charcoal cards over dark gray stripes"></a> |
| **Aqua: Brushed Metal**<br>Mac OS X 10.3 Panther | <a href="docs/brushed-metal-light.jpg"><img src="docs/brushed-metal-light.jpg" width="260" alt="Brushed Metal in light mode: flat white cards set into brushed aluminum"></a> | <a href="docs/brushed-metal-dark.jpg"><img src="docs/brushed-metal-dark.jpg" width="260" alt="Brushed Metal in dark mode: flat charcoal cards set into dark brushed metal"></a> |
| **Aqua: Aurora**<br>Mac OS X 10.5 Leopard and<br>10.6 Snow Leopard | <a href="docs/aurora-light.jpg"><img src="docs/aurora-light.jpg" width="260" alt="Aurora in light mode: white cards and a gray top bar over a bright magenta and violet aurora with stars"></a> | <a href="docs/aurora-dark.jpg"><img src="docs/aurora-dark.jpg" width="260" alt="Aurora in dark mode: black glass cards over a dimmed magenta aurora with stars"></a> |
| **Aqua: Rich Corinthian Leather**<br>Mac OS X 10.7 Lion and<br>OS X 10.8 Mountain Lion | <a href="docs/rich-corinthian-leather-light.jpg"><img src="docs/rich-corinthian-leather-light.jpg" width="260" alt="Rich Corinthian Leather in light mode: paper cards over dark linen, with a strip of torn yellow notepad under a stitched brown leather toolbar"></a> | <a href="docs/rich-corinthian-leather-dark.jpg"><img src="docs/rich-corinthian-leather-dark.jpg" width="260" alt="Rich Corinthian Leather in dark mode: dark paper cards over linen, with a strip of torn notepad under a stitched dark leather toolbar"></a> |
| **Aqua: Jony**<br>OS X 10.10 Yosemite,<br>with a touch of iOS 7 | <a href="docs/jony-light.jpg"><img src="docs/jony-light.jpg" width="260" alt="Jony in light mode: thin headings and pale cards tinted by a blurred sunset"></a> | <a href="docs/jony-dark.jpg"><img src="docs/jony-dark.jpg" width="260" alt="Jony in dark mode: thin headings and dark cards tinted by a blurred dusk sky"></a> |
| **Aqua: Squircle**<br>macOS 11 Big Sur | <a href="docs/squircle-light.jpg"><img src="docs/squircle-light.jpg" width="260" alt="Squircle in light mode: frosted cards over red, purple, blue and gold"></a> | <a href="docs/squircle-dark.jpg"><img src="docs/squircle-dark.jpg" width="260" alt="Squircle in dark mode: dark frosted cards over deep blue, purple and red"></a> |
| **Aqua: Alan**<br>macOS 26 Tahoe and<br>macOS 27 Golden Gate | <a href="docs/alan-light.jpg"><img src="docs/alan-light.jpg" width="260" alt="Alan in light mode: clear glass cards over pale blue waves"></a> | <a href="docs/alan-dark.jpg"><img src="docs/alan-dark.jpg" width="260" alt="Alan in dark mode: clear glass cards over deep indigo waves"></a> |

Click a picture to see it full size. They all use Home Assistant's [demo dashboard](https://demo.home-assistant.io).

The themes only need Home Assistant itself; there are no custom cards or add-ons to install.

## Install

You'll need Home Assistant 2026.12 or later.

First, make sure `configuration.yaml` loads themes. If these lines aren't there already, add them and restart Home Assistant. If you already have a `frontend:` line, just add the `themes:` line under it.

```yaml
frontend:
  themes: !include_dir_merge_named themes
```

### From the Marketplace

The Marketplace is the new home of HACS, and it's built into Home Assistant.

1. Go to **Settings > Marketplace** and click **Add from link**. On a phone, it's just a link icon. If you've never opened the Marketplace before, you'll need to accept a warning first.
2. Paste `https://github.com/ismh86/aqua-themes-for-home-assistant` and click **Add**. It'll ask you to connect to GitHub if you haven't already.
3. Search for Aqua Themes, open it and click **Install**.

### By Hand

Copy [`themes/aqua-themes.yaml`](themes/aqua-themes.yaml) into the `themes` folder next to your `configuration.yaml`. If there isn't one yet, create it. Then go to **Settings > Tools > Actions** and run `frontend.reload_themes`.

### Turn One On

Click your name at the bottom of the sidebar and pick a theme. Their names all start with "Aqua:".

## Good to Know

- Every theme has a light and a dark version, and switches with your device. To stick with one, set **Theme mode** to **Light** or **Dark** right below where you pick the theme.
- Each theme comes with its own light and dark wallpapers, and its colors are picked to match. If a dashboard page already has a background picture, that shows instead. To remove it, edit the page, open the **Background** tab and click **Clear picture**.
- The fonts come from your device, so these look best on a Mac, iPhone or iPad.
- Squircle and Alan blur what's behind every card, which may feel slow on an older tablet.
- On Original, Aurora, Rich Corinthian Leather, Jony and Squircle in light mode, a colored icon next to a section heading can get lost against the wallpaper. Set its color to **None** and it'll match the heading. If you add a button there, set its color to **White**.
- On those same themes in light mode, a dashboard title is dark text right on the wallpaper. Edit the title and set its style to **Card** to make it easier to read.
- Those themes also make some buttons and previews hard to see while you're editing a dashboard in light mode. Switch to dark mode until you're done.
- On Original and Rich Corinthian Leather, calendar events can show through the day names as you scroll. In light mode, the labels in some charts also look extra bold. The stripes and paper on the cards cause it.

## Make Your Own Changes

Want to change a color or swap out a wallpaper? Here's how. You'll need a copy of this repo and [Node.js](https://nodejs.org), and nothing else.

1. To change a color or other setting, open the theme's file in `src/themes`. Anything under `settings` applies to both modes; `light` and `dark` only apply to their own.
2. To change a wallpaper or texture, replace the picture in `src/art` with another one in the same format, and keep the file name the same.
3. Run `node tools/build.mjs`. This puts everything together in `themes/aqua-themes.yaml`.
4. Copy that file into the `themes` folder in Home Assistant and run `frontend.reload_themes`.

Don't edit `themes/aqua-themes.yaml` directly; your changes will be lost the next time you run the script.

If you installed the themes from the Marketplace, remove that version first. Both use the same names, so they'll clash.

## Inspiration & Fine Print

The [Aqua Screenshot Library](https://512pixels.net/projects/aqua-screenshot-library/) and collection of [every default Mac wallpaper](https://512pixels.net/projects/default-mac-wallpapers-in-5k/) at 512 Pixels were used as reference materials.

This project isn't connected to Apple. Aqua, Mac, and macOS are Apple's trademarks.

The themes are in the public domain under the [Unlicense](LICENSE), so do whatever you'd like with them.
