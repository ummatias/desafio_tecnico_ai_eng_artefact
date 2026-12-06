# Data quality findings

Reviewed by hand from `data/*.csv` and Policy Manual v2.1, on 2026-11-27. Only findings with a design
consequence are included. **Confirmed** = verified in the data; **Not verifiable** = the data doesn't
allow a conclusion.

| # | Finding | Label | Design consequence |
|---|---|---|---|
| A01 | Order 8 `shipped` with an estimate of 2026-02-28; orders 9–16 in `pending`/`confirmed` since Feb–Mar/2026, with no estimate | Confirmed | `get_order` returns `delivery_state` (`on_time`, `late`, `stalled`) and `days_late`; the agent acknowledges the delay, shows tracking when it exists and escalates with priority. Never just "it's pending" |
| A02 | The 7 Campo Grande orders with an estimate (1, 2, 3, 4, 5, 7, 8) take 10 to 15 calendar days and have tracking codes in the Correios format; §5.1 says motorcycle courier in 1 to 3 business days | Confirmed | `estimated_delivery` never decides a right: it only routes the case |
| A03 | PIX orders 1, 5, 10, 13 and 17 recorded at list price, without the 5% from §3 | Confirmed | Meaning of `total_brl` unknown: "order amount", never "you paid" |
| A04 | Installment below the §3.1 minimum in orders 9 (6x of R$ 58.31), 16 (6x of R$ 71.65) and 18 (12x of R$ 38.32); policy v2.1 (June/2025) predates all orders | Confirmed | Rules only from the policy, never from the history; the agent never tells the customer their order broke a rule |
| A05 | Product 130 (`coming_soon`) in orders 3 (delivered) and 14 | Confirmed | Reported only; never offered as available |
| A06 | Product 96 active with zero stock; 113 and 136 discontinued (136 still with 13 units) | Confirmed | Unavailable + alternatives (§7.3); discontinued is not sold even with stock |
| A07 | Products 135–144: name, description and specs contradict each other (135 "Music Man" described as a Fender Jazz Bass; 142 "Korg" described as an 88-key Roland, specs say 61). Signs of a separately generated batch: specs JSON with different formatting (10 of 10) and prices outside the store's pattern (9 of 10; exception: 139, R$ 4,439.00) | Confirmed | `inconsistent_listing`, from `knowledge/catalog_review.yaml`: neither name nor description yields a definitive answer, positive or negative |
| A08 | Only promotions 12, 14, 19 and 24 are active; none for Black Friday; repeated rows per product (93, 96, 99); no dates | Confirmed | The system is the source of truth: only active promotions apply |
| A09 | Customers 11 and 43 share the same e-mail: likely a duplicate registration, to be confirmed by the store. Categories 6, 7 and 8 have no products | Confirmed | Identity by phone; the agent doesn't merge the two records. Empty categories have their own answer |
| A10 | Orders 3 and 20 differ from the sum of their items at current prices; orders 2 and 11 contain a product with a promotion active today, but were recorded at full price | Not verifiable | No historical unit price or promotion dates: reported only, no conclusion for the customer |

**Notes on A02**
- The deadline counts from the order date. Order 4 is a boleto: counting from clearing (§3, up to 3
  business days), the limit becomes 6 business days, vs. 8 until the estimate. It still exceeds it.
- Holidays checked in each window: 11/20 (order 3) is the order day itself and doesn't count;
  11/15 (order 2) fell on a Saturday. Orders 7 and 8 include Carnival (2026-02-16 and 17, optional
  holiday); even excluding those two days, they still take 8 business days.
