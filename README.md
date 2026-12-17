# Flexoki for Typora

## Typora 2

[Flexoki](themes/yzdame.flexoki) follows the app’s appearance. Choose Standard or LXGW WenKai under **Settings → View → Typeface**.

![Flexoki in light and dark mode](themes/yzdame.flexoki/cover.webp)

Open the packaged `.typora-theme` file with Typora 2 and confirm installation. To install from source, use **Settings → View → Open Folder** and copy [the flexoki folder](themes/yzdame.flexoki/themes/flexoki) into `Themes/`. Choose Flexoki in the Themes menu.

To build the installable file from the repository root:

```sh
cd themes/yzdame.flexoki
zip -X -r ../../yzdame.flexoki-2.0.0.typora-theme LICENSE README.md typora-extension.json cover.webp themes -x '*/.*'
```

The [store package](themes/yzdame.flexoki) maps directly to the same path in [typora/typora-extensions](https://github.com/typora/typora-extensions).

## Typora 1

Four Typora themes based on the [Flexoki palette](https://stephango.com/flexoki):

- Flexoki Light
- Flexoki Dark
- Flexoki Wenkai Light
- Flexoki Wenkai Dark

### Install

1. Download and unzip `flexoki-typora.zip` from [Releases](https://github.com/YZDame/flexoki-typora/releases/latest).
2. In Typora, open the theme folder under **Preferences / Appearance**.
3. Copy the four CSS files and the `flexoki/` folder into the theme folder.
4. Restart Typora and pick a theme from the **Themes** menu.

For the Wenkai variants, install [LXGW WenKai Mono or LXGW WenKai](https://github.com/lxgw/LxgwWenKai/releases/latest).

Original theme by [Guido Vicino](https://github.com/guidovicino/flexoki-typora). Palette by [Steph Ango](https://stephango.com/flexoki). [MIT License](LICENSE).
