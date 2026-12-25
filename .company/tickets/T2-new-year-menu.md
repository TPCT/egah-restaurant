# T2 — New Year menu button + image popup

Size: S. File: `index.html` ONLY. Never touch `images/`. No libraries, no build step, no formatting churn
(keep the file's existing line endings and BOM state; the diff must contain only the lines this needs).

## Context
Static single page (inline CSS + JS), English/LTR and Arabic/RTL, switched by `applyLang(lang)` with
`data-i18n` keys in `T.en` / `T.ar`. Links live in `<ul class="socials">` inside `#connect`; first row is "Menu".

Images are already live on jsDelivr. Base:
`https://cdn.jsdelivr.net/gh/TPCT/egah-restaurant@83c92d4dd2ccec02d1f7b941299c0f9174ef635a/images/`
- `new-year-2027-ar-1080.webp` (1080x1532), `new-year-2027-ar-1748.webp` (1748x2480)
- `new-year-2027-en-1080.webp` (1080x1532), `new-year-2027-en-1748.webp` (1748x2480)

## Changes
1. New FIRST row in `.socials`, before Menu, same markup pattern (`a.reveal` > `.n`, `.lbl[data-i18n="newYearMenu"]`, svg).
   It is an `<a href="<EN 1748 image>" target="_blank" rel="noopener" aria-haspopup="dialog">` so it still works
   without JS / without `<dialog>` support. `applyLang` keeps its href on the current language's 1748 image.
   Icon: a simple plus or expand glyph in the same 16x16 stroke style, since it opens in place rather than leaving the site.
   Renumber the rows 01 to 07.
2. Translations: en `newYearMenu: 'New Year Menu'`; ar `قائمة طعام رأس السنة`, wrapped in the same IBM Plex Sans Arabic span
   the other Arabic rows use.
3. A native `<dialog>` popup opened with `showModal()` on click (preventDefault only when showModal exists; let
   ctrl/cmd/shift/middle clicks through):
   - Image for the CURRENT language: `srcset` 1080w/1748w, sensible `sizes`, width/height attributes so space is reserved,
     and alt text in that language that states what it is and the price
     (en: "EGAH New Year 2027 set menu, 600 SAR per 2 persons"; ar: "قائمة طعام رأس السنة 2027 من إيجة، 600 ريال للفردين").
   - LAZY: no menu image request before the first open (nothing in the HTML src/srcset, no preload).
   - A quiet loading state until the image loads. If it fails, show a short message in the current language with a link
     to the image; reopening retries.
   - Close with an X button (min 44x44px, always visible while the image scrolls, aria-label in the current language),
     with Esc, and with a click on the backdrop/outside the image. Focus returns to the row.
   - The page behind doesn't scroll while open, and returns to exactly the same scroll position with no layout jump.
     Restore on the dialog's `close` event so every way of closing is covered.
   - Readable on phones: at 390px the small print is too small at fit-width. Open at fit-width (portrait image scrolls
     vertically inside the dialog on wide screens if needed; on desktop fit the whole image in the viewport height), and
     tapping the image toggles a zoomed state (about 2.2x fit-width on phones, natural width up to about 1100px on desktop)
     that scrolls in both directions, centred on the tapped point. Must work in RTL (scrollLeft is negative in RTL: set
     `dir="ltr"` on the scroll container). Make the zoom control keyboard-operable (a real button around the image,
     aria-pressed, label in the current language). Reset zoom on each open. Don't block native pinch zoom.
   - Style: existing tokens only (`--black`, `--copper`, `--line`, `--white`, `--ease`). Flat, no coloured accent borders.
     Use `100dvh` with a `100vh` fallback and safe-area insets. Short fade allowed; none under prefers-reduced-motion.
4. No console errors, and nothing else on the page changes.

## Acceptance
- Both inline scripts pass `node --check` (extract to a temp file under $TMPDIR and delete it).
- `git diff --stat` shows only `index.html`, with a small diff (no whole-file rewrite).
- Rows read 01 New Year Menu, 02 Menu, 03 Location, 04 Instagram, 05 TikTok, 06 Snapchat, 07 Facebook.
- Do NOT use Playwright, a headless browser or Docker. The reviewer checks it in a real browser.
