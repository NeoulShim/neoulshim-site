# Public website design

The public website introduces Shim Neoul and two writing tools. Product applications are separate: do not apply the public-site stylesheet to `kingofrevision/` or `scenariomaster/connect.html`.

- Keep the existing navy text, pale gray surfaces, and restrained rust accent. Use the accent for links and selected controls, not decorative stripes or repeated badges.
- Use self-hosted Pretendard for public Korean UI. Font license lives beside the font. Screenplay examples keep their output typography.
- Present real tasks and examples. Avoid slogan-only headings, decorative numbering, stock illustrations, and repeated benefit cards.
- Write direct Korean instructions. Preserve exact menu labels, permission disclosures, syntax rules and screenplay example text. Do not apply mechanical wording substitutions to these.
- Home links to the tools and portfolio. The ScenarioMaster introduction retains its interactive demo; its controls remain owned by `format-demo.js`.
- Public styles live in `site-design.css`. Load them after page-specific styles. Check narrow screens at 320 and 390px, including expanded controls and long syntax examples.
- Preserve canonical URLs, `robots.txt`, and `sitemap.xml`. New public pages must use the appropriate canonical URL.
- Before publication check local links and fragments, font/image loading, keyboard controls, and actual mobile overflow. Scan changed public copy for exaggerated wording and ornamental punctuation; interpret findings in context.
