# Embedding

`npm run build` writes a static site to `dist/`:

```
dist/
  index.html                 player
  embed-example.html         example host page
  assets/                    player JavaScript and CSS
  demos/index.json
  demos/<id>/demo.json       manifest
  demos/<id>/demo.cast       asciicast v3 recording
  demos/<id>/demo.reduced-motion.cast   the same recording without typing animation
  demos/<id>/assets/         images
```

Host `dist/` on any static file server. It doesn't need a backend or the original source files.

## iframe

```html
<iframe
  src="https://docs.example.com/cliscenes/?demo=figma-touch-id&embed=1"
  title="Interactive walkthrough: sign in to a CLI with Touch ID"
  loading="lazy"
  allow="clipboard-write"
  style="width: 100%; height: 560px; border: 0;"
></iframe>
```

- `demo` chooses the walkthrough. `embed=1` shows only the walkthrough: the terminal, the UI around it, and the playback controls. The page around it supplies the title and introduction.
- `header=1` also shows the walkthrough's title, description, and prerequisites. `steps=1` also shows the clickable step list.
- `title` is required for accessibility. Describe the walkthrough, not "iframe".
- `allow="clipboard-write"` lets **Copy command** work inside the iframe.
- All asset URLs are relative, so `dist/` can live in any subfolder.

### Automatic height

The embedded player posts its content height to the parent page:

```js
{ type: "cliscenes:height", height: 512 }
```

Add this script to the host page to size iframes to fit their content:

```html
<script>
  window.addEventListener("message", (event) => {
    if (event.data?.type !== "cliscenes:height") return;
    for (const frame of document.querySelectorAll("iframe")) {
      if (frame.contentWindow === event.source) frame.style.height = event.data.height + "px";
    }
  });
</script>
```

Without the script, set a fixed height. 520–600px suits most walkthroughs at desktop widths.

### Light and dark mode

By default, the player follows the reader's system setting. Docs sites usually have their own theme toggle, so the host page can choose instead:

- **When the page loads:** add `&theme=light` or `&theme=dark` to the URL. `auto` (the default) follows the system.
- **Live, when the reader toggles the site's theme:** send a message to the iframe. The walkthrough switches without reloading, so the reader keeps their place.

```js
iframe.contentWindow.postMessage({ type: "cliscenes:set-theme", theme: "dark" }, "*");
```

The Docusaurus and Mintlify examples below do this for you.

### Styling the player

The player uses a single, compact terminal frame and follows the selected light or dark mode, including the terminal's ANSI color palette. The iframe has a transparent page background so it fits into the host's layout; the host can add a border if desired.

For a native React or Docusaurus component, optionally set inherited CSS custom properties on its surrounding element. The defaults still follow light/dark mode:

```css
.my-docs-walkthrough {
  --cliscenes-font: system-ui, sans-serif;
  --cliscenes-radius: 6px;
  --cliscenes-surface: #ffffff;
  --cliscenes-surface-muted: #f6f8fa;
  --cliscenes-border: #d8dee4;
  --cliscenes-text: #24292f;
  --cliscenes-text-muted: #59636e;
  --cliscenes-terminal-bg: #f6f8fa;
  --cliscenes-terminal-text: #24292f;
}
```

Set corresponding dark-mode overrides if you provide custom colors. The optional `--cliscenes-terminal-0` through `--cliscenes-terminal-15` properties override individual ANSI colors; ensure their contrast against your terminal background. Per-demo accents still come from the walkthrough's YAML theme. CSS custom properties don't cross iframe boundaries: iframe hosts use the light/dark message above, or supply a stylesheet in their own player build.

### Reduced motion

Readers whose system asks for reduced motion automatically get `demo.reduced-motion.cast`, a recording where commands appear whole instead of being typed. Its timing is identical, so gates and overlays behave the same. Overlay animations are also turned off. Host pages don't need to do anything.

## Opening files directly

Opening `dist/index.html` from disk (`file://`) doesn't work, because browsers block `fetch` for local files. Use `npm run preview` or any static server.

## Docusaurus

Docusaurus sites can use a native component, with no iframe and no separate player to host. Tested with Docusaurus 3.10 and a production build, which renders pages on the server.

1. **Install CLIscenes** in the site. Until it's on npm, install it from GitHub:

   ```sh
   npm install github:libutcher/CLIscenes
   ```

2. **Add walkthrough files** to a folder in the site, such as `walkthroughs/`. Each `.yaml` file is one walkthrough, written as described in [authoring.md](authoring.md).
3. **Build them into `static/`** so Docusaurus serves them:

   ```sh
   npx cliscenes build walkthroughs --out static/walkthroughs
   ```

   To rebuild them with the site, add this command to the `prestart` and `prebuild` scripts in the site's `package.json`. The command replaces the output folder each time, so give it a folder of its own. It refuses to replace a folder that has other files in it.
4. **Use the component** in any `.mdx` page:

   ```mdx
   import CLIscene from "cliscenes/docusaurus";

   <CLIscene walkthrough="figma-touch-id" />
   ```

   `walkthrough` is the source file's name. The component finds `static/walkthroughs/<name>/` and adds the site's `baseUrl` for you. To load a walkthrough from somewhere else, pass `src="/path/to/folder/"` instead.

   The component shows only the terminal, the UI around it, and the playback controls, so the page's own heading and text introduce it. Add `header` to also show the walkthrough's title, description, and prerequisites, or `steps` to show the clickable step list: `<CLIscene walkthrough="figma-touch-id" header steps />`.

The component loads its own styles, and they only affect the walkthrough. It follows the site's light/dark toggle automatically. On the server, it renders a placeholder, and the walkthrough loads in the browser.

**Other React sites** can use the same component without the Docusaurus parts:

```jsx
import { CLIscene } from "cliscenes/react";
import "cliscenes/style.css";

<CLIscene src="/walkthroughs/figma-touch-id/" />;
```

### Docusaurus with an iframe

If the player is hosted elsewhere, copy [`examples/docusaurus/CLIscenesEmbed.jsx`](../examples/docusaurus/CLIscenesEmbed.jsx) to `src/components/` in the site instead. It embeds the hosted player in an iframe, follows the site's theme toggle, and sizes the iframe to fit.

```mdx
import CLIscenesEmbed from "@site/src/components/CLIscenesEmbed";

<CLIscenesEmbed
  src="https://docs.example.com/cliscenes/?demo=figma-touch-id"
  title="Interactive walkthrough: sign in to the CLI"
/>
```

## Mintlify

Tested with the Mintlify CLI 4.3 (`mint dev`).

1. Copy [`examples/mintlify/cliscenes-embed.jsx`](../examples/mintlify/cliscenes-embed.jsx) to `snippets/cliscenes-embed.jsx` in your docs.
2. Use it in any `.mdx` page:

```mdx
import { CLIscenesEmbed } from "/snippets/cliscenes-embed.jsx";

<CLIscenesEmbed
  src="https://docs.example.com/cliscenes/?demo=figma-touch-id"
  title="Interactive walkthrough: sign in to the CLI"
/>
```

The snippet follows Mintlify's theme menu live (Mintlify marks dark mode with a `dark` class on `<html>`) and resizes the iframe to fit.

Mintlify's content column is narrow (about 520px), so walkthroughs use their stacked layout there: UI outside the terminal appears below it. Keep `terminal.cols` around 60–64 so terminal text stays readable.

## Other documentation platforms

The Mintlify snippet and the Docusaurus iframe option use an iframe. For other platforms (MkDocs, GitBook, and so on):

- **Hosting:** the platform must either serve `dist/` as static files or let you embed an iframe from another origin where `dist/` is hosted.
- **iframes in MDX:** write attributes in camelCase and `style` as an object, for example `style={{ width: "100%", height: 560, border: 0 }}`.
- **Content Security Policy:** if the docs site sets `frame-src`, it must allow the origin hosting the player.
- **Height:** if the platform doesn't let you add the resize script, use a fixed height.
- **Clipboard:** include `allow="clipboard-write"`, or Copy command fails silently in some browsers.
- **Theme:** pass `&theme=` in the URL, or send `cliscenes:set-theme` messages if the platform lets you run a script.
