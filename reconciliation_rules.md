# Monthly milk reconciliation: rules

Shwetsar Milk Producers' Cooperative Union (fictional)
Procurement and Accounts team. Version 3, June 2026.

## 1. Why we reconcile

Every month we compare two records of the same milk:

- what each village centre says it collected (the centre's shift summaries), and
- what the plant weighed and tested when that milk arrived (the dock receipts).

A small gap is normal. Milk sticks to cans and some spills. A bigger gap can mean a data problem, a faulty instrument or milk going missing. The reconciliation must tell these apart.

## 2. Units

- Centres record **litres**. The plant weighs **kilograms**.
- Convert with **1 litre of milk = 1.030 kg**. Compare the two sides in kg.
- Fat kg = kg x fat % / 100. SNF kg = kg x SNF % / 100.
- Add fat kg and SNF kg across shifts. Never average fat % or SNF % directly. If you need a monthly fat %, divide total fat kg by total kg.

## 3. One summary per centre per shift

- Each centre's milk collection unit (AMCU) should upload exactly one summary per shift.
- If the system holds more than one summary for the same centre, date and shift, the one with the **latest `uploaded_at`** replaces the earlier ones.
- Rows with `source = MANUAL` were typed in later by the centre secretary from a paper register. Read the operations notes to see how that milk was measured.

## 4. Matching dock receipts to shifts

- Morning milk reaches the plant between **06:00 and 13:59** on the collection date.
- Evening milk reaches the plant between **18:00 and 02:59**. A receipt from **00:00 to 02:59 belongs to the previous date's evening shift**.
- A centre may send one shift's milk in more than one vehicle trip. Add all receipts for the same centre, date and shift.
- The plant export covers receipts from 1 Nov 00:00 to 1 Dec 06:00. Only milk **collected** in November belongs in the November reconciliation.

## 5. Rejections and diversions

- `weight_kg` includes any milk the dock rejected as sour (`rejected_kg`). Keep rejected milk in the comparison and report rejected kg in its own column.
- If a centre's milk never reached the plant and the operations notes record where it went, list it as **diverted**. Leave that shift out of both sides of the variance and show the litres separately.

## 6. Variance and tolerance (per centre, for the whole month)

Variance % = (plant - centre) / centre x 100

| Measure | OK | CHECK | INVESTIGATE |
| --- | --- | --- | --- |
| kg | -0.5% to +0.2% | -1.0% to below -0.5%, or above +0.2% to +0.5% | below -1.0% or above +0.5% |
| fat kg | within +/-1.0% | +/-1.0% to +/-2.0% | beyond +/-2.0% |
| SNF kg | within +/-1.0% | +/-1.0% to +/-2.0% | beyond +/-2.0% |

A centre's status is the **worst** of its three results.

## 7. Instrument problems are not losses

If you find evidence that a measuring device was wrong, do not quietly change the recorded numbers. Show the figure as recorded **and** as adjusted, side by side. Explain the adjustment and how you estimated its size.

## 8. Output

1. One row per centre, using `reconciliation_template.csv`, plus a total row.
2. An exception log: every data problem you found, how many rows it touched and what you did about it.
3. A short memo for the Procurement Head.
