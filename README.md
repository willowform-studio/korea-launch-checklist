# Korea Launch Checklist — Korean Localization for Indie Developers

**A practical South Korea launch checklist for indie developers, solo founders, and small SaaS / web / mobile app teams shipping to Korean users.**

Translation is the easy part. Korean users will judge your product by its forms, payment options, consent screens, and tone — often before they read your headline.

This repository is a free, condensed subset (32 checks) of the 84-item Korea Launch Checklist. It covers the mistakes that most often make a translated product still feel foreign in South Korea: Korean honorifics and UX writing, name / address / phone-number forms, Kakao and Naver login, Korean payment methods (local cards, Kakao Pay, Naver Pay), PIPA privacy consent, marketing-message rules, e-commerce disclosures and refunds, and App Store / Google Play requirements in Korea.

> **Not legal advice.** This is general product information, checked against public sources on **2026-12-22** (official Korean sources first — see [Sources](#sources)). Korean privacy, e-commerce, marketing, payments, and game-rating rules change and depend on your product and business structure. Confirm your obligations with qualified Korean counsel before launch.

## Who this is for

- Indie developers and small teams **outside Korea** selling a web app, SaaS product, or mobile app to Korean users, without a Korean entity or office.
- Teams whose Korean version is translated but not yet localized: forms, checkout, consent, and support still follow US/EU patterns.

If you already have a Korean entity, office, or business registration, the seller-identification, mail-order filing, and domestic-agent checks apply differently — the full checklist flags where.

## How to use it

1. Open **[CHECKLIST.md](CHECKLIST.md)** and mark each item `Done`, `Not applicable`, or `Risk accepted`.
2. Do not mark an item done because the English version works. Test with Korean text, a two-character Korean name (e.g. `박준`), a Korean mobile number (`010-1234-5678`), and a Korean road-name address with a building/unit detail (`101동 1203호`).
3. Run the 10-minute pre-launch test at the end of CHECKLIST.md with a Korean-speaking tester before you announce.

## What's covered

| Area | What breaks if you skip it |
|---|---|
| Korean voice & UX writing | Mixed politeness levels (`-해요` vs `-합니다` vs casual speech) make the product look careless |
| Names, addresses, phone numbers | Western first/last-name fields, "State" fields, and US phone validation reject valid Korean input |
| Dates, money, typography | Month-first dates, `₩39,900.00`-style prices, and missing `word-break: keep-all` |
| Sign-up & login | Google/Apple-only login feels foreign; Kakao/Naver login has provider review gates |
| Payments | International cards alone miss Korean local cards and expected wallets (Kakao Pay, Naver Pay) |
| Privacy & consent (PIPA) | A single bundled "I agree to everything" checkbox is the pattern most likely to be wrong |
| Marketing messages | Advertising needs prior consent, a `(광고)` label, and no non-email ads 21:00–08:00 KST |
| Selling to Korean consumers | Seller identification, seven-day withdrawal, and refund timing under the E-Commerce Act |
| App stores in Korea | Korea-specific App Store age ratings and GRAC rating numbers for games; Google Play Korea billing options |
| Support & discovery | Support hours in Korea time, Korean help articles, Naver indexability, one fixed Korean brand spelling |

## Get the full free checklist (84 items)

This repo contains 32 representative checks so you can evaluate the approach in the open. The complete free checklist — all **84 items** across 13 sections, with the full source list — is available as a free download (Markdown / HTML / PDF):

**→ [Korea Launch Checklist (free, 84 items) on Gumroad](https://willowform.gumroad.com/l/korea-launch-checklist?utm_source=github&utm_medium=referral)**

## Sources

Content checked **2026-12-22**. Official sources first: Korea's National Law Information Center (law.go.kr) for the Personal Information Protection Act (PIPA), the Network Act, and the E-Commerce Act; the Fair Trade Commission; Kakao Developers documentation; and Apple and Google developer documentation. Practical localization references are secondary summaries — useful for implementation detail, not authority for what the law requires. The full source list with URLs is in the free download above; re-verify regulatory items against the official sources before each release.

## About this checklist

Maintained by **Willowform**. It was drafted with AI assistance and checked against the sources above; it has not been reviewed by Korean legal counsel, which is why regulatory items are written as checks to verify, not conclusions. If you find an error — especially a regulatory one — please open an issue with a source link. Corrections with official sources are the most valuable contribution this repo can receive.

## License

The contents of this repository are licensed under [CC BY 4.0](LICENSE) — share and adapt with attribution to Willowform and a link to this repository. The license covers this repository only; it does not extend to Willowform's separately distributed downloads.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Short version: sourced corrections and field reports ("this broke for us in Korea because…") are welcome; unsourced legal claims are not merged.

---

*Want the worked fixes, not just the checks? The paid **Korea Launch Pack** adds 30 detailed fix items with severity ratings (Blocker / Trust-killer / Polish), each with the problem, the fix, and a test you can run; 40 ready-to-adapt Korean UI strings (CSV/JSON); and a 45-case QA checklist with a Korean test-data pack. One-time purchase: https://willowform.gumroad.com/l/korea-launch-pack?utm_source=github&utm_medium=referral*
