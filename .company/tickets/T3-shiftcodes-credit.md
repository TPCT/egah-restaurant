# T3: ShiftCodes credit in the footer

Size: S. File: `index.html` ONLY. No formatting churn, keep LF line endings.

## Change
Add a link right after `<small data-i18n="footer">` (last element of the footer `.wrap`), modelled on the Elfakharany site:

    <a class="credit" href="https://shiftcodes.net" target="_blank" rel="noopener"><img ... alt="" width="12" height="12" loading="lazy" decoding="async"><span data-i18n="credit">Powered by <bdi dir="ltr">Shiftcodes</bdi></span></a>

- Image: https://cdn.jsdelivr.net/gh/TPCT/egah-restaurant@3d4269d9ef565f495a9ae8f9948c7c3cc40b8107/images/shiftcodes-mark.webp
- Translations: en `Powered by <bdi dir="ltr">Shiftcodes</bdi>`, ar `تطوير <bdi dir="ltr">Shiftcodes</bdi>`.
- Style: centred under the footer text, inline-flex with a small gap, about 12px (13px in Arabic), `var(--muted)`,
  hover `var(--copper-light)`. No border, no box. The link must be centred itself, not a full-width click area,
  with a tap height of at least 24px. Same type family as the footer `small`.
- No reveal animation, nothing else changes.

## Acceptance
- `git diff --stat` shows only index.html, about 10 added lines. Inline scripts pass `node --check`.
