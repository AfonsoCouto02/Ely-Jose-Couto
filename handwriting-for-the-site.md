# Handwriting for the site (Samsung Tab S6 + S Pen)

Two ways to bring your handwriting onto the site. Start with the first; only do the second if you want handwritten margin notes all over the site.

1. **Handwritten pieces as images (SVG).** A signature, your initials, a few words, a small doodle. Easiest, best quality, most personal.
2. **A font made from your handwriting.** Lets you type any text and have it appear in your hand. More work, and should be used sparingly.

---

## Option 1: Handwritten pieces as SVG (recommended)

SVG is a vector format: it stays sharp at any size, is tiny in file size, and can change colour with the site's light and dark themes.

### What to make

Good candidates, in order of impact:

- Your **signature** for the end of the bio.
- Your **initials** or a small mark for the favicon (or the eye from the cover).
- A handful of **short words or phrases** used as accents, e.g. a margin note beside a story.

Keep the list short. Three or four handwritten pieces across the whole site is plenty.

### Drawing on the Tab S6

Use an app that can **export SVG directly**. That saves you a conversion step.

- **Concepts** (free tier available): vector-based, exports SVG. Probably the best fit.
- **Infinite Painter** or **Autodesk Sketchbook**: export PNG only. Fine, but you'll need to convert to SVG afterwards (see below).
- **Samsung Notes**: exports PDF or image. Usable in a pinch, but not ideal.

App features and free plans change, so check what each one currently offers before committing.

Tips while drawing:

- **Write big.** Fill most of the canvas. Shrinking later looks better than enlarging.
- **Use one pen tool at one size** for everything, so all the pieces feel like the same hand.
- **Black ink on a transparent or white background.** Colour gets added by the site, not the drawing.
- **Write each piece several times** and keep the best. Natural, slightly imperfect strokes look better than over-careful ones.
- **Leave a little empty margin** around each piece.

### Converting PNG to SVG (only if your app can't export SVG)

- **Inkscape** (free, desktop): open the PNG, then *Path → Trace Bitmap*, single scan, brightness cutoff. Delete the original image and save as *Plain SVG*.
- Online vectorizers also exist. Check the result closely; they sometimes add jagged edges.

### Cleaning up the SVG

1. Open it in Inkscape and **crop the canvas to the drawing**: *Edit → Resize Page to Selection*.
2. Make sure the strokes or fills are **pure black (#000000)**.
3. Save as **Plain SVG**.
4. Optionally run it through **SVGOMG** (a free web tool) to shrink the file.

### Putting it on the site

Save the files in `assets/img/hand/`, e.g. `signature.svg`.

**Simplest way** (fixed colour, doesn't adapt to dark mode):

```html
<img class="hand" src="assets/img/hand/signature.svg" alt="Ely José Couto, signature" width="200">
```

**Better way: colour follows the theme.** This uses the SVG as a mask, so the handwriting takes the site's ink colour in both light and dark mode:

```html
<span class="hand-mark signature" role="img" aria-label="Ely José Couto, signature"></span>
```

```css
.hand-mark {
  display: inline-block;
  background-color: var(--ink);        /* or var(--bruise) for the red accent */
  -webkit-mask: var(--src) no-repeat center / contain;
          mask: var(--src) no-repeat center / contain;
}
.signature {
  --src: url("assets/img/hand/signature.svg");
  width: 12rem;
  height: 4rem;                         /* match your drawing's proportions */
}
```

If you'd rather, send me the SVG files and I'll wire them in.

### Accessibility

Always give handwritten pieces a text alternative (`alt` or `aria-label`) so screen readers and search engines know what they say. If a piece is purely decorative, use `alt=""` instead.

---

## Option 2: A font from your handwriting

Only worth it if you want handwriting in several places with changing text, such as margin notes on the short stories page.

### Making the font

**Calligraphr** is the usual tool. Check its current free plan; free tiers typically limit the number of characters or fonts.

1. In Calligraphr, create a template with the characters you need (letters, numbers, basic punctuation, and **accented letters like é, ç, ã** for your name and Portuguese words).
2. Download the template as **PDF or PNG**.
3. Open it on the tablet in an app that lets you write over an image or PDF (Samsung Notes, Concepts, Infinite Painter, or a PDF annotator).
4. Write each character **inside its box**, without touching the edges, using one pen at one size.
5. Export at **high resolution** (PNG or flattened PDF), with **no annotation layers or extra marks**.
6. Upload it back to Calligraphr, check each character, and adjust spacing and baseline in its editor.
7. Download the font as **TTF or OTF**.

Optional: polish individual letters in **FontForge** (free).

### Preparing it for the web

Convert the font to **WOFF2** (smaller, made for the web). Free converters exist; FontForge can also export it. Save it as `assets/fonts/ely-hand.woff2`.

### Using it

```css
@font-face {
  font-family: "Ely Hand";
  src: url("assets/fonts/ely-hand.woff2") format("woff2");
  font-display: swap;
}
.handwritten {
  font-family: "Ely Hand", "Spectral", Georgia, serif;
  font-size: 1.15em;                    /* handwriting usually needs to be a bit larger */
}
```

```html
<p class="handwritten">written at 3am, sorry</p>
```

### Rules for using it

- **Never for body text.** Only short notes, a few words each.
- **Check legibility at small sizes** on a phone.
- Handwriting fonts repeat each letter identically, which can look mechanical in long phrases. For anything that matters, like the signature, use a drawn SVG instead.

---

## Suggested order

1. Draw your signature and two or three short words in Concepts, export as SVG.
2. Send them over to be wired into the bio and wherever else they fit.
3. See how it feels. Only then decide whether a full handwriting font is worth the effort.
