<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/metastack-tcg/.github/main/assets/metastack-logo-dark-1024.png">
  <img src="https://raw.githubusercontent.com/metastack-tcg/.github/main/assets/metastack-logo-1024.png" alt="metastack" width="340">
</picture>

### Local-first desktop tools for Yu-Gi-Oh! players and TCGplayer sellers

Card games run on numbers — opening odds, buylist prices, shipping costs — and most
of the tools around them ask you to trade something for the answer: an account, a
subscription, your collection data, or just trust that the figure on screen is right.

metastack builds the opposite. Every tool here runs on your machine, works on your
own files, and shows its work. If a number can be checked, it ships with the receipt.

---

## What that means in practice

**It runs on your computer.** No accounts, no sign-ups, no server of ours holding
your data. Deck Odds shares a setup as a short code rather than a hosted link;
Envelope Printer keeps your branding in a local config file.

**The math is exact.** Deck Odds computes multivariate hypergeometric odds in
`BigInt`, so there's no floating-point drift, and the math lives in a pure Dart layer
that's unit-tested independently of the interface.

**Numbers come with proof.** Prices are sourced only from TCGPlayer's Gold Star
sellers and Certified Hobby Shops by default, and every row carries a link back to
the exact listing — so a price is something you can hand a seller and defend.

**Honest display.** A tie shows as a range (`2–3`) instead of arbitrarily picking a
winner, and averages are labelled separately from whole-card counts, so `2.5` never
reads as "you most likely hold half a card."

**The output outlives the app.** Buylists are plain `.xlsx` workbooks whose dropdowns
and prices work in Excel with nothing installed — the person on the other end doesn't
need our software to use what you sent them.

---

## For players

**[Deck Odds](https://github.com/metastack-tcg/deck-odds)** — exact multivariate
hypergeometric draw-odds for deck-building. Answers the question players actually
ask: *"in my 40-card deck, what are the odds of opening at least 2 engine in a hand
of 5?"* Buckets, combos, a target solver, London/Vancouver/selective mulligans, and
draws by turn N. Flutter; Windows, macOS, Linux, Android, iOS.

## For sellers

**[YGO TCGplayer Pricer](https://github.com/metastack-tcg/yugioh-tcgplayer-pricer)** —
a CLI that turns a set or a card list into a pricing spreadsheet: name, set number,
rarity, condition, lowest verified price, and a proof link. Re-price an existing sheet
in place without disturbing your own edits. Python.

**[Card Scanner](https://github.com/metastack-tcg/yugioh-card-scanner)** — photograph
a binder page and get a priced buylist. Vision reads each card (handling foils and
glare that break normal OCR), printings resolve against YGOPRODeck, and the result is
an Excel workbook where the seller picks printing and condition from dropdowns and the
prices follow. Bring your own API key; nothing leaves your machine otherwise.

**[Envelope Printer](https://github.com/metastack-tcg/envelope-printer)** — prints
addresses onto #10 envelopes from a TCGplayer shipping export, with your logo and
return address. Live preview, named brand presets, and a dedicated printer queue so
your everyday printing settings stay untouched.

---

## Craft

All four share one editorial design language: warm paper and ink rather than gray,
a single orange accent spent only on the focal figure, two type weights, hairlines
instead of boxes, and tabular figures so columns never jitter. Hierarchy comes from
type and space — the numbers are the design.

<sub>© 2026 metastack.</sub>
