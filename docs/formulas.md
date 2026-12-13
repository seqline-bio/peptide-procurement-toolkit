# How the procurement workbooks calculate costs

Start with a blank workbook in [templates](../templates/). Enter values in the pale yellow cells. The blue text marks your entries. For a worked order, open the matching workbook in [examples](../examples/). The example companies, quantities, terms and prices are fictional.

The workbooks are independent. Copy amounts between them as values and retain the quote reference. A change in one file does not update another. Keep completed workbooks private.

## Request and purchase order

The [RFQ](../templates/RFQ-Template.xlsx) and [purchase order](../templates/Purchase-Order-Template.xlsx) each accept six item lines in rows 17–22. Specify the product, amount per vial, vials per pack and number of packs. Enter the price **per pack** in the currency in C12. A supplier can return a completed RFQ with pricing.

- Line amount in G = packs in E × pack price in F. The price already covers all vials in one pack.
- G23 adds the completed lines. An unfinished line keeps the subtotal unavailable. Clear an unused line in B–F.
- G25 adds G23 and extra supplier charges in G24. Enter zero if the supplier has included all charges. Record fees paid directly to another party in the landed cost calculator.

The fictional order PO-DEMO-1042 is for two packs of ten vials at USD 120 per pack. The supplier invoice is USD 240. The buyer pays a separate processing fee.

## Landed cost

Use [one calculator](../templates/Landed-Cost-Calculator.xlsx) per offer and pack size. For mixed shipments, allocate shared charges once using a consistent basis. Enter all costs in the quote currency. Confirm the rate, taxable amounts and excluded charges with the written quote and applicable import documents.

| Cells | Calculation or action |
| --- | --- |
| C11–C13 | Enter three-letter currency codes and units of reporting currency per unit of quote currency. Use 1 for identical currencies. |
| C17 and C18 | Vials = packs × vials per pack. Quoted goods = packs × price per pack. |
| F23 | Extra freight uses the charge in D23. |
| F24 and F25 | Extra duty and tax each use their own confirmed taxable base in D multiplied by the rate in E. For a fixed assessment, use its amount as the base and 100% as the rate. |
| C27 | Enter remaining confirmed costs, excluding items already accounted for above or below. |
| F30 | Payment fee = fee base × rate in C29 + fixed fee in C30. A blank C28 uses the goods total. Enter a different base when fees apply to another amount. A zero override is valid. |
| C33 and C34 | Landed cost = (goods + added freight + added duty + added tax + other costs + payment fees) × conversion rate. Divide by vials ordered for cost per vial. |

**Avoid double counting.** The DDP option assumes one bundled price. If the supplier itemizes freight, duty or tax within the DDP total, first convert that total to a price per pack. Select **Included** on all three rows. Any reference breakdown entered in columns D and E then adds zero. An **Extra** or **Pending** charge on a DDP row blocks the total until you reconcile it. Confirm the written terms before selecting a treatment.

For DAP or other terms, mark each cost **Included**, **Extra** or **Pending**. When an extra charge is confirmed as zero, enter zero. Missing required values and pending treatments leave landed cost blank. The sheet estimates cost from the inputs you provide. It cannot determine local tax rates, recoverable taxes or eligibility to import.

In the [fictional DDP example](../examples/Landed-Cost-Calculator.xlsx), the freight and import breakdown adds zero. The buyer pays 2.5% of USD 240, or USD 6. The landed total is USD 246 and the cost per vial is USD 12.30. The sheet calculates at full precision and displays monetary totals to two decimals.

## Comparing offers and quantity breaks

In [Supplier Comparison](../templates/Supplier-Comparison.xlsx), compare up to three offers for the same item and destination. Use a single reporting currency in C8. Copy each full landed total from its calculator into row 22. Row 26 divides by packs × vials per pack. Review row 25 as well. A lower price per vial can require a larger order.

In [MOQ Comparison](../templates/MOQ-Comparison.xlsx), enter one supplier's all-units price tiers. Minimum and maximum are inclusive whole packs. Leave the maximum empty only for an open-ended tier. Check gaps and overlaps against the quote.

1. Round required vials divided by vials per pack up to a whole pack.
2. Use the larger of the required packs and the tier minimum. Above the tier maximum, the offer cannot cover demand.
3. Spare vials = purchased packs × vials per pack − required vials.
4. Goods cost = purchased packs × tier price. Cost per vial uses all purchased vials. Add excluded fees in the landed cost calculator.

The [tier example](../examples/MOQ-Comparison.xlsx) shows why that distinction matters. Buying 30 vials at USD 11 each costs USD 330, compared with USD 240 for the required 20 vials at USD 12 each.

## Supplier scorecard

In the [scorecard](../templates/Supplier-Scorecard.xlsx), choose your own six weights in C13–C18 and score each criterion from 0 to 5 in column D. Document the reason in F. Use a zero weight and a zero score to exclude a criterion. A blank score means the review is incomplete.

Each row contributes weight × score. E21 totals the contributions only when all six pairs are valid and the weights add to 100%. The [fictional review](../examples/Supplier-Scorecard.xlsx) scores 4.25 out of 5 and still has an open claims question. Resolve required document and payment checks separately before committing funds.
