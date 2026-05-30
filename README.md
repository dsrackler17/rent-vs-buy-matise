# rent-vs-buy-matise

A single-file, mobile-first **rent vs. buy calculator** built for the
[Matise Mortgage Team](https://matisemortgage.com) — Bastrop Home Loans page.

It answers one question for a homebuyer: *should I buy or keep renting?* The tool
compares the cumulative net cost of both paths over time and reports the
**breakeven year** where buying becomes cheaper — with a live chart and an
opinionated headline verdict.

## Features
- Pure vanilla **HTML / CSS / JS** — no frameworks, no build step, no dependencies
- Custom SVG chart (no Chart.js); the whole page is ~41 KB
- Mobile-first, designed for iPhone Safari
- Texas-tuned defaults (2% property tax, $2,400/yr insurance)
- Handles edge cases cleanly: 0% down (USDA/VA), all-cash, 0% rate, $5M+ homes
- **Shareable scenarios** — every input encodes into the URL
- No tracking, no analytics, no localStorage/cookies

## Live
Served via GitHub Pages: **https://dsrackler17.github.io/rent-vs-buy-matise/**

## How to embed (Squarespace)
Add a **Code Block** to the page and paste:

```html
<iframe id="rvb-calc"
        src="https://dsrackler17.github.io/rent-vs-buy-matise/"
        title="Rent vs. Buy Calculator"
        loading="lazy"
        style="width:100%;height:1750px;border:0;display:block;"></iframe>
<script>
  window.addEventListener("message", function (e) {
    if (e.origin !== "https://dsrackler17.github.io") return;
    if (e.data && typeof e.data.rvbHeight === "number") {
      var f = document.getElementById("rvb-calc");
      if (f) f.style.height = e.data.rvbHeight + "px";
    }
  });
</script>
```

The calculator reports its own height, so the iframe resizes to fit on any device
(including when the "Advanced" section is expanded). The `1750px` is just a
fallback shown before the script runs.

## Editing
Everything lives in `index.html`. The math (amortization, buy/rent net-cost
curves, breakeven detection) is in the `<script>` block with inline comments.

## License
[MIT](LICENSE) © 2026 Davis Rackler
