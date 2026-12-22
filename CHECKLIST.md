# Korea Launch Checklist — Condensed Edition (32 checks)

A representative subset of the 84-item Korea Launch Checklist, for indie developers and small teams outside Korea shipping a web app, SaaS product, or mobile app to users in South Korea. Mark each item `Done`, `Not applicable`, or `Risk accepted` — and test with Korean text, a Korean name, a Korean mobile number, and a Korean address, not with the English version.

> General product information, checked against public sources on **2026-12-22** (official Korean sources first). **Not legal, tax, or regulatory advice.** Rules change; re-verify regulatory items against official sources and qualified Korean counsel before launch. The full 84-item checklist with the complete source list is a free download: https://willowform.gumroad.com/l/korea-launch-checklist?utm_source=github&utm_medium=referral

## 1. Korean voice: pick one politeness level

Korean forces a politeness choice in almost every sentence. Mixing levels in one flow makes the product look careless, even when every word is technically correct.

- [ ] **Pick a default speech level for product UI.** Friendly polite endings (`-해요`, `-예요`) suit most consumer and SaaS onboarding, empty states, and help text. Reserve formal polite endings (`-합니다`, `-입니다`) for legal notices, receipts, and security notices — or use them everywhere if your brand is deliberately formal. Do not alternate by screen, and never use casual speech (`반말`) in product UI unless a Korean reviewer has approved every surface, including payment failures.
- [ ] **Keep buttons short, and write errors that say what happened and what to do next.** Buttons read better as short noun/verb forms (`결제하기` Pay, `저장` Save, `취소` Cancel) than as full sentences. Avoid literal translations of "Oops! Something went wrong."
- [ ] **Decide how you address the user, and freeze a glossary.** Korean often drops the pronoun; repeated `당신` ("you") sounds translated or confrontational. Prefer no pronoun, or the user's name with `님`. Decide one Korean term each for workspace, project, billing, subscription, refund, delete, and account — and use it in the app, emails, help center, and store listing.

**Quick test:** read sign-up, checkout, password-reset, and delete-account screens in sequence. If the tone changes between screens, you do not have a voice yet.

## 2. Names: do not force a Western name form

Korean names are usually written family name first, and many full names are only two or three Hangul characters.

- [ ] **Prefer one full-name field (`이름`)** over separate first-name/last-name fields. Western-order fields lead to swapped names on parcels, invoices, and support tickets. If you must split the name, label the order explicitly and test how the stored value is displayed back.
- [ ] **Accept Hangul, short names, and no spaces.** Rejecting Korean characters is a launch-blocking bug. Do not require a middle name, a space, or an English-style minimum length. Test with `김민준`, `이서연`, a two-character name such as `박준`, and a romanized name.

## 3. Addresses: search first, detail second

Korea uses road-name addresses as the official system, with a five-digit postal code since August 2015. A US-style Street / City / State / ZIP form forces Korean users to guess how to split their address.

- [ ] **Offer address search** (e.g. Kakao Postcode or the government Juso API) that fills the postal code and road-name address, then let the user type the detail address (building, unit, floor) in a second field. If you cannot integrate search yet, use at minimum `우편번호` (5-digit postal code) + `주소` + `상세주소`. Do not ask for "State."
- [ ] **Store the postal code as text.** Seoul codes begin with `0`; storing the code as a number silently deletes the leading zero. Keep the detail address separate from the searched address — geocoders and delivery systems often match only down to the building.
- [ ] **Display largest-to-smallest and test real cases.** Province/city → district → road → building number → detail, e.g. `서울특별시 종로구 세종대로 209` plus a detail line. Accept lot-number addresses if users paste manually, and test an apartment detail such as `101동 1203호`.

## 4. Phone numbers: design for 010

Korean mobile numbers commonly start with `010` and are written like `010-1234-5678`.

- [ ] **Accept the domestic format** without forcing `+82`; if you store numbers internationally, convert `010-…` to `+82 10-…` yourself. Accept input with or without hyphens and spaces, and do not apply a US 10-digit rule — Korean mobile numbers are typically 11 digits in domestic format. Show the number back in a familiar grouping so users can spot a typo.
- [ ] **Test SMS delivery to Korean carriers before relying on SMS codes** for sign-up or password reset, and decide the fallback (email, authenticator app, support path) when SMS fails. A code that never arrives looks like your product is broken.

## 5. Dates, times, numbers, and money

- [ ] **Write dates year-first** — `2026. 11. 17.` or `2026년 11월 17일` — in the product, invoices, emails, and exports. A month-first date such as `11/01/2026` can be misread.
- [ ] **Show won amounts without decimals:** `39,900원` in running text, not `₩39,900.00`. Check thousands separators, refunds, and "free" states (`0원` and `무료` are not interchangeable in every context), and use metric units.
- [ ] **Set timezone logic deliberately.** Korean users expect Korea Standard Time (UTC+9, no daylight saving). A renewal or deadline shown in the server's timezone will be read as the wrong day.

## 6. Typography and layout with real Hangul

- [ ] **Use a font with full Hangul coverage and set `word-break: keep-all`** for Korean body text, so lines break between words instead of splitting a word between syllables. A Latin-only web font falls back to a system font for Korean, leaving two typefaces on one page.
- [ ] **Prototype with real Korean copy and audit string concatenation.** Check navigation, cards, checkout, and emails on a narrow phone screen — do not assume Korean is always shorter. Korean particles (`은/는`, `이/가`, `을/를`) change with the preceding word, so `"{name}을 삭제"`-style templates break for some names and nouns.

## 7. Sign-up and login: Kakao and Naver are expected options

Many Korean users would rather sign in with Kakao or Naver than create another password. Google and Apple alone can feel like a foreign product's login page.

- [ ] **Decide whether Kakao Login and/or Naver Login belong in your first Korean release.** For consumer products, treat this as a product decision, not a nice-to-have, and request only the profile fields you need — each extra consent item is a reason to abandon sign-up.
- [ ] **Budget time for provider review.** Kakao's gate is item by item: nickname and profile image are available to every app, the email consent level needs a business app (비즈 앱), and items such as name and phone number need an additional-feature permission obtained through review (Kakao states 3–5 business days). Secondary guides report that Naver only lets registered test accounts log in until the app passes review — verify that against Naver's official developer documentation before planning a launch date around it.
- [ ] **Do not ask for the resident registration number (주민등록번호).** PIPA Article 24-2 prohibits processing it unless a law specifically requires or permits it or a narrow exception applies. If you need identity verification (본인인증), plan it as a separate integration with a Korean provider and contract — it is not a form field you add. Also test account linking: what happens when the same person first joins with Kakao and later with email?

## 8. Payments: cards are necessary, wallets are expected

Cards are essential in Korean online payments, and easy-pay services such as Naver Pay and Kakao Pay are widely expected at checkout; Toss Pay and Samsung Pay are also worth evaluating depending on your channel. (No market-share claim here — check current official payment statistics if you need one for a business case.)

- [ ] **Price in won** for Korean customers, and check whether your processor actually supports Korean local cards — not only Visa/Mastercard issued in Korea. A global processor does not automatically support Korean local cards and every wallet.
- [ ] **Decide your wallet set deliberately:** at minimum evaluate Naver Pay and Kakao Pay alongside local cards, then Samsung Pay and Toss Pay depending on channel and processor. Expect card authentication to happen in the card issuer's or bank's app; a checkout built only around typing a 16-digit number looks foreign.
- [ ] **Verify recurring billing per payment method** (a wallet that works for one-time payment may not work the same way for renewals), state the total, renewal date, and cancellation path in Korean before purchase, and write the failure path in Korean: declined card, cancelled wallet authentication, duplicate charge.

## 9. Privacy and consent: PIPA is granular

South Korea's Personal Information Protection Act (PIPA) is one of the most consent-granular regimes in Asia-Pacific. A single bundled "I agree to everything" checkbox is the pattern most likely to be wrong.

- [ ] **Separate consent by purpose.** Present each matter that needs consent clearly and separately, mark optional items as optional, say what is collected, why, and for how long — and do not refuse service to a user who declines optional items or marketing consent. Keep consent records: who consented, to what version, when, through which screen.
- [ ] **Check the legal basis for sensitive information, third-party provision, and overseas transfer separately.** Separate consent is one basis, not the only one: overseas transfer (Article 28-8, including overseas storage and entrusted processing) can also rest on a law/treaty provision, on contract-necessary entrustment or storage disclosed in the privacy policy or notified to the user, on a certified recipient, or on a recognised equivalent-protection destination. Record which basis each data flow relies on.
- [ ] **Cover the operational duties:** a privacy policy with items, purposes, retention, third parties, user rights, cookie tools and refusal, and the privacy officer's contact; legal-representative consent for children under 14; working paths for access, correction, deletion, and suspension; and a breach process — notice to affected individuals within 72 hours of becoming aware (Article 34(1)), reporting to the PIPC/KISA within 72 hours in covered cases, and the breach-possibility notification added 2026-09-11 (Article 34(2)). If you operate from outside Korea, check the domestic-agent thresholds (Article 31-2) before worrying: they apply only at large scale, so most indie launches are far below — record the assessment either way.

## 10. Marketing messages: opt-in, labelled, and not at night

Korea is an opt-in market for advertising messages. Article 50 of the Network Act requires explicit prior consent to transmit advertising information for profit through electronic media.

- [ ] **Get explicit prior consent, practically per channel** (SMS, KakaoTalk, app push, email), and only send on the channels the user chose. Start advertising messages with `(광고)` — at the beginning of the subject line for email, at the start of the message otherwise — with the sender's identity and a free opt-out method.
- [ ] **Do not send non-email ads between 21:00 and 08:00 Korea time** without separate night-time consent (email is exempt; SMS, push, and calls are not). Notify users of the result within 14 days when they consent, refuse, or withdraw, and reconfirm marketing consent every two years. A published email address or a business card is not consent, and adding a promotional banner to a receipt can turn a transactional message into an ad.

## 11. Selling to Korean consumers: disclosures and refunds

If you sell goods or services to Korean consumers online, the Act on Consumer Protection in Electronic Commerce (E-Commerce Act) shapes what your shop must show.

- [ ] **Display seller identification before purchase** (trade name, representative, business address including where complaints are handled, phone, email, business registration number, terms), show price, delivery cost, payment method, and withdrawal procedure before the contract is concluded, and send a contract confirmation after payment. Check whether you must file as a mail-order business (통신판매업) or an exemption applies; for sellers without a Korean address or office, the E-Commerce Act domestic-agent rule from 2027-01-21 is scale-gated — record why it does or does not apply to you.
- [ ] **Plan for the seven-day withdrawal right.** The seven days run from receipt of the contract document or, if supply starts later, from the start of supply. Withdrawal is restricted once provision of digital content has begun — but only if you clearly stated withdrawal is not possible and provided a trial-use or preview route, so a bare "no refunds" line does not create the restriction. Refunds are due within three business days. Write cancellation and refund rules in Korean and check them against Korean consumer law instead of copying your US policy, and make the complaint path usable in Korean with response hours in Korea time.

## 12. App stores in Korea

- [ ] **Games and entertainment apps** on the App Store in Korea receive a region-specific age rating (All, 12+, 15+, 19+) based on the App Store Connect questionnaire, reflecting Game Rating and Administration Committee (GRAC) bands. If your game has an official GRAC rating, you can override the Korean rating with the GRAC Rating Classification Number (RCN); apps with frequent or intense simulated gambling require an RCN to be available in Korea.
- [ ] **On Google Play,** complete developer identity verification and check the payments policy for South Korea, including the alternative-billing option and its service-fee reduction. Localize the store listing properly — Korean title, subtitle, screenshots with Korean UI, Korean support and privacy-policy URLs — and answer the age-rating and data-safety questionnaires for Korea deliberately instead of copying another region's answers.

## 13. Support, search, and trust signals

- [ ] **State support hours in Korea time and the language offered,** and prepare Korean help articles for the top five topics: payment failure, refund, account deletion, password reset, subscription cancellation. "We reply within 24 hours" in a US timezone reads as two business days in Seoul.
- [ ] **Check how Korean users will find you.** Naver is a major discovery channel in Korea; at minimum verify your site is indexable, your Korean pages have Korean titles and descriptions, and your product name has one fixed Korean spelling everywhere — app, store listing, emails, invoices, social accounts.

## The 10-minute pre-launch test

Run these ten checks with a Korean-speaking tester before you announce:

1. Sign up with a two-character Korean name. Does the form accept it?
2. Enter a mobile number as `01012345678` with no hyphens. Is it accepted and displayed back correctly?
3. Search for an address instead of typing it. Can you complete checkout with an apartment unit number?
4. Read the price. Is it in won, with no decimals, with the renewal date in year-first format?
5. Decline marketing consent. Can you still finish sign-up?
6. Read the consent screen. Are required and optional items visibly separate?
7. Fail a payment on purpose. Is the error message in Korean, and does it say what to do next?
8. Cancel the subscription. How many screens, and is any of them in English?
9. Delete the account. Is the path findable without contacting support?
10. Read sign-up, checkout, and delete-account screens in sequence. Does the politeness level stay the same?

If any answer is no, fix that before you spend on Korean marketing. Korean users forgive a small product; they do not forgive a product that rejects their name.

---

*This condensed edition is general information for product planning. It is not legal, tax, or regulatory advice. Full 84-item version with sources: https://willowform.gumroad.com/l/korea-launch-checklist?utm_source=github&utm_medium=referral*
