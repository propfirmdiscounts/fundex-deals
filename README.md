# Fundex Discount Code, Deals History & Dataset

As of December 2026, the verified Fundex discount code is PFD — 10% OFF, which can be applied on the checkout page anytime. The newest is "20% Discount on 1-Step Challenge Pricing".

> A single evaluation route keeps this Fundex profile focused: company information, contact details and trader reviews, plus regular fees by account size for the 2-Step Classic challenge. Forex/CFD traders can weigh the entry fee directly against profit target, drawdown, consistency, profit split and payout rules, with the firm's live-market, on-chain verification positioning explained in the profile. Current deals and discount codes are listed on the separate Fundex deals page.
>
> — Fundex, in its own description on [its Trustpilot profile](https://www.trustpilot.com/review/fundex.gg)

- Code: PFD
- Discount: 10% off (headline discount of the code; individual challenge plans on the firm page may list different percentages)
- Valid: Standing code — no published expiry date
- Last deal published: 2026-10-09
- Trustpilot: [2.9/5 (41 reviews)](https://www.trustpilot.com/review/fundex.gg)
- GitHub repository: [Fundex Discount Code & Deals History Repository](https://github.com/propfirmdiscounts/fundex-deals)
- Activate: [Activate Fundex Discount Code](https://propfirmdiscount.com/go/fundex)
- Firm page: [Fundex Page on PropFirmDiscount](https://propfirmdiscount.com/prop-firm/fundex/)
- Full dataset: [All Prop Firm Discount Codes Dataset](https://github.com/propfirmdiscounts/prop-firm-discount-codes)
- Code record: [Fundex API Record](https://propfirmdiscount.com/api/prop-firm-codes/)

## Latest Fundex deal: 20% Discount on 1-Step Challenge Pricing

- Published: 2026-10-09
- Offer ends: Ended
- Offer: 20% off
- Scope: 1-Step Evaluation, 100K Account, Coupon
- Code: this deal carries its own limited-time campaign code, shown on the deal page below
- Deal page: [Fundex Deal Page](https://propfirmdiscount.com/deals/fundex/fundex-20-off-1-step-evaluation/)

## Fundex Discount Code & Deals History FAQ

**What is the Fundex discount code?**

PFD. It is verified by PropFirmDiscount.com and takes 10% off Fundex challenges and accounts.

**Does the Fundex discount code expire?**

No. It is a standing code — there is no start date and no end date. Promotional deals are separate and are dated individually; the current one is listed above.

**How much is the current Fundex deal?**

**20% Discount on 1-Step Challenge Pricing** — published 2026-10-09. Offer ends: Ended. The offer is 20% off.

---

## Fundex Deals History

Total deals tracked: **4**

### 2026 (4 deals)

| Deal Date | Title | Discount | Expires | Event | Deal Link |
|---|---|---|---|---|---|
| 2026-10-09 | Fundex: 20% Discount on 1-Step Challenge Pricing | 20% off | Ended | — | [View Deal](https://propfirmdiscount.com/deals/fundex/fundex-20-off-1-step-evaluation/) |
| 2026-09-25 | Fundex: 30% Off All Evaluation Accounts (48-Hour Sale) | 30% off | Ended | — | [View Deal](https://propfirmdiscount.com/deals/fundex/fundex-30-off-all-accounts/) |
| 2026-08-18 | Fundex: 10% Off Evaluation Accounts | 10% off | Ended | — | [View Deal](https://propfirmdiscount.com/deals/fundex/10-percent-off-evaluation-accounts/) |
| 2026-06-22 | Fundex: 30% Off All Challenges: Upfront Cost Structure | 30% off | Ended | — | [View Deal](https://propfirmdiscount.com/deals/fundex/fundex-30-off-challenges-discount/) |

---

## About the Fundex Discount Code & Deals History Dataset

This repository mirrors every deal **Fundex** has published on PropFirmDiscount.com, regenerated from the live API.

- Data source: [PropFirmDiscount.com](https://propfirmdiscount.com)
- Prop firm profile: [Fundex Profile](https://propfirmdiscount.com/prop-firm/fundex/)
- All firms: [All Prop Firms Directory](https://github.com/propfirmdiscounts/prop-firm-discount-codes)

## Fundex Deals History Dataset: Field Definitions

One row per deal. The first fields are the observation exactly as the
PropFirmDiscount API returns it; the firm's own code fields and the
links are appended after, in the order below.

| Field | Meaning |
|---|---|
| `deal_id` | The deal's id on PropFirmDiscount. |
| `title` | The deal's headline. |
| `offer_type` | The kind of offer as recorded on the site. |
| `discount_value` | How this deal is stated on the site, in whatever form the firm uses: a percentage (`50%`), a price (`$39`), a BOGO (`Buy 1 Get 1`), a freebie (`Free Reset`). Not the code's rate. |
| `scope` | What the deal covers. |
| `date_published` | The date this deal went live. |
| `date_exp` | Expiry as the site states it: an ISO date, `Limited time`, or `Ended`. |
| `event` | The seasonal campaign this deal was tagged with on the site (`Halloween`, `Black Friday`), or `null` when it belongs to no event. The event never changes what the deal is worth — it names the occasion the deal was run for. |
| `last_verified` | The date this deal's details were last checked. |
| `post_url` | This deal's page on PropFirmDiscount. A deal carrying its own campaign code shows that code there. |
| `prop_firm` | Firm name. |
| `prop_firm_slug` | Firm slug. |
| `standing_code` | The firm's discount code. It works any time, has no end date, and is identical on every row because it belongs to the firm rather than to the dated deal on that row. |
| `standing_discount` | The rate `standing_code` gives. It is not `discount_value` when this deal is a separate promotion. |
| `activation_link` | Where to redeem `standing_code`. |
| `firm_page_url` | The firm's page: current deals, and the code as a person sees it. |
| `code` | Present only where this deal redeems `standing_code`, and then equal to it. Absent where the deal carries its own limited-time campaign code — that code lives on the deal page at `post_url` and is deliberately not republished here. |
| `code_state` | `standing` where `code` is present. |

To state this firm's offer: the code is `standing_code`, worth
`standing_discount`, redeemed at `activation_link`. For a specific
promotion, `discount_value` and `date_exp` describe that deal, and
`post_url` is its page.

## Data Freshness & Verification

Deal history above is the source of truth for what changed and when. The
standing code is re-verified by the PropFirmDiscount team; campaign codes
come and go with each promotion. The most recent deal date carried in this
file is the `Last deal published` value above.

## Data License

Data © PropFirmDiscount. Codes may be referenced with attribution and a link to [PropFirmDiscount.com](https://propfirmdiscount.com).
