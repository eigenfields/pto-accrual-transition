# What switching from flexible to accrued PTO actually costs

A services firm with a flexible ("take what you need") PTO policy proposed moving to an accrued,
capped policy: employees earn a defined allowance, unused time carries forward up to a cap, and the
balance is paid out when they leave. Leadership asked the obvious question, "what does this cost us?",
and the honest answer is that it costs three different amounts, depending on which statement you
are looking at.

This repository is the model that answers it and the paper that explains it: a 7,679-formula Excel
workbook that rolls every employee's balance forward month by month, and an eight-page working paper
built from it.

- **Three numbers, routinely confused.** The switch creates a **balance-sheet liability**, books a
  **P&L expense**, and pays out **cash**. They are different sizes and answer different questions.
  Adding them together, or quoting the liability as if it were cash, is the most common error in
  discussing a PTO transition. The model reports each one separately.
- **The liability is large; the cash is not.** Accrued PTO turns into cash only when it is used
  (already inside salary) or paid out on termination. The model sets that termination cash against
  the firm's next-year operating cash under worst, base, and best revenue cases, which is the test
  that actually decides whether the firm can afford the policy.
- **The biggest unknown is treated as one.** The firm never tracked time taken under the flexible
  policy, so there is no history for usage. Usage is a driver, not a benchmark, and the model shows
  the year-end liability across the full 0% to 100% range.
- **Every number traces to a row.** The workbook is employee-level and bottom-up. Firm totals are
  sums of individual balances, each priced at that person's own loaded hourly rate.

> **About the data in this repository.** Halvern is a fictional company. The roster, names, rates,
> balances and financials are synthetic, and no figure here describes a real firm. The model's
> logic, the policy structure, and the accounting and legal framing are the real work.

---

## What is in here

| Path | What it is |
|---|---|
| `model/PTO Accrual Transition Model.xlsx` | The model. Seven sheets, no macros, no Power Query, no external links. Excel 365 (the usage sensitivity uses LET and LAMBDA) |
| `paper/PTO Accrual Transition - PAPER v1.1.pdf` | The companion working paper: method, results, cash serviceability, risks, sources |
| `images/` | The four main sheets as images, for reading without opening Excel |
| `LICENSE` | CC BY 4.0 |

---

## 1. The question

Two questions sit inside "what does it cost?", and they are easily blurred:

1. **Accounting.** What liability does the switch put on the balance sheet, and what expense does it
   book? Under ASC 710 an accrued, vesting PTO balance that is paid out on termination is a
   recorded obligation, so the switch converts an untracked cultural benefit into debt on the
   balance sheet.
2. **Cash.** How much money actually leaves the firm, and can the firm carry it in a year when its
   signed revenue is contracting?

The model answers both, starting from the legacy PTO already on the books under the old policy.

## 2. How the model works

Data flows in one direction only. Drivers and the roster feed the roll-forward, which feeds the cost
components, which feed the summary and the cash test. Nothing reads back upstream, so changing a
driver recalculates everything after it.

```
Drivers ─┐
         ├─> RollForward ─> Components ─┬─> Summary
Roster ──┘                              └─> CashServ ─> Summary
```

| Sheet | Role |
|---|---|
| **Assumptions** | The rulings behind the model, written out: starting anchor, cap, accrual schedule, usage, P&L basis, eligibility, rate basis, disclaimers, sources |
| **Summary** | The six headline figures and a one-line cash context sentence |
| **Drivers** | Every policy and financial input that steers the model, on one sheet |
| **CashServ** | Next-year operating cash under three revenue cases, and termination cash set against the bookings needed to hold cash-neutral |
| **Components** | The three cost components, the month-end liability for each month, and the usage sensitivity |
| **Roster** | One row per eligible employee: entity, country, tenure band, base and loaded hourly rate, frozen hours, monthly accrual and usage |
| **RollForward** | Each employee's balance, January through December, with the cap applied every month |

Each month, for each employee: time taken comes off, the monthly accrual goes on, and the cap clips
anything above it. January adds a front-loaded grant on top of the first month's accrual. Because
the cap is applied after usage, an employee sitting at the cap earns back only what they used.
Balances already above the cap on day one are grandfathered: nothing is forfeited, they simply
accrue nothing until they fall below it.

## 3. The sheets

**Summary.** The six figures leadership asks for, each labeled with what it does and does not mean.

![Summary sheet](images/01_summary.png)

**Drivers.** The steering wheel. Accrual cap, January grant, tenure-band allowances, payroll-tax
gross-up, usage, attrition, and the reference financials. Edit the blue values and the whole model
recalculates.

![Drivers sheet](images/02_drivers.png)

**CashServ.** The test that decides affordability: operating cash before working capital under
worst (backlog only), base (plus weighted pipeline) and best (plus full pipeline) revenue, the
monthly bookings needed to hold cash-neutral, and PTO termination cash as a share of that need.

![CashServ sheet](images/03_cashserv.png)

**Components.** Balance sheet, P&L and cash, side by side, with the month-end liability across the
year and a live usage sensitivity that reruns the full roll-forward at each usage rate.

![Components sheet](images/04_components.png)

## 4. Driving it

Open the workbook, go to **Drivers**, and change any blue value. The useful experiments:

- **Usage.** The swing driver. Moving it shows how much of the year-end liability is really an
  assumption about behavior the firm has never measured.
- **Accrual cap.** The cleanest lever for bounding the liability without forfeiting anything
  already earned.
- **Attrition.** Drives the termination cash, and therefore the cash side of the decision.
- **Company cash.** Components checks the year-end liability against total cash and says whether
  it is within cash.

## 5. The paper

The [working paper](paper/PTO%20Accrual%20Transition%20-%20PAPER%20v1.1.pdf) is the model written up
for a reader who will not open the workbook: where the starting liability comes from and how it ties
to the ledger, the policy and its legal basis, a worked example tracing one employee through the
year, the three cost components, the cash serviceability test, risks and out-of-scope items, and an
optional author's read that can be removed without touching the findings. Every claim is labeled by
source strength (primary law or standard, secondary source, inference, or model output), and every
figure in it is read from the model.

## 6. What this does not do

- **No hires or exits inside the year.** The roster is held constant. Leavers appear only in the
  termination-cash estimate, which is approximated as attrition times the year-end balance.
- **No wage growth.** Hourly rates are held flat through the year.
- **No working capital.** The cash test is before working capital; the release of receivables as
  revenue runs off is noted, not modeled.
- **No legal opinion.** Whether a cap is reasonable in a given state, which countries mandate
  payout, and how a cash-out option would be taxed are determinations for a controller and counsel.
  The model prices the policy; it does not rule on it.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may share and adapt the model and the
paper for any purpose, provided you give credit. See [LICENSE](LICENSE).
