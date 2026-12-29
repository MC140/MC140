# Semantic layer best practices

A practical guide for data engineers, analysts, BI teams, and Genie authors. December 2026.

The same question can return two different answers. In the example used throughout this guide, one report says 71.11% of March invoice value has been collected. Another says 40.00%. Both use the same data, and both queries run without an error. The second report joins invoices directly to payments, so it counts an invoice again for every payment.

A semantic layer writes that kind of rule down once, so every report, dashboard, query, and AI agent uses it. Five rules carry the guide:

1. Reuse approved data before you build.
2. Say what one row represents.
3. Give each KPI one approved definition.
4. Protect the data, then test as a reader.
5. Release when known answers match.

**What to read.** Parts 1 to 4 and Part 7 apply to every tool. Part 5 is for BI teams. Part 6 is for Genie authors, and you can skip it if you do not use Genie. All example data is fictional.

## Part 1: Understand

### What a semantic layer is

A semantic layer is a shared data model that gives source data business meaning. It sits between the source data and every tool that reads it. In Databricks it is usually made of governed views, tables, and metric views in Unity Catalog. It answers four questions once:

- **Row meaning:** what does one row represent?
- **Metrics:** how is each number calculated?
- **Valid comparisons:** which dates and breakdowns work?
- **Access:** who can see which rows and values?

Without it, every report author and every AI tool has to guess these rules, and they will not all guess the same way.

### Put each rule in the layer that owns it

A rule fixed in one report helps one report. The same rule fixed in the right layer helps every tool. Before you reuse or store source data, confirm the allowed purpose and audience.

| Decision | Where it belongs | In the example |
| --- | --- | --- |
| **Source codes and quality** | Source data owner | Report duplicate invoice keys. Do not drop rows in one report. |
| **Joins and reusable fields** | Shared model | Combine invoices and payments at one row per invoice. |
| **KPI calculation** | Approved measure, agreed with the metric owner | Net Receipts USD is receipts less refunds. |
| **Words people use** | Shared metadata first, then the tool | Link “collected amount” to Net Receipts USD. |
| **Formatting and visuals** | Report or dashboard | Show a currency symbol without changing the measure. |

## Part 2: Model

### Reuse first, then add the simplest object that fits

Write down three real questions. For each one, note the audience, detail, metric, date, and freshness it needs. Then work down this table and stop at the first row that fits.

| What you need | Use | Keep in mind |
| --- | --- | --- |
| **An existing view already answers the question** | Approved shared view | Check that your readers have access. There is nothing to build. |
| **Joined sources or reusable fields** | Logical view | Runs when queried and stores no copy. |
| **The same monthly or regional summary, often** | Aggregate view | Runs when queried. A monthly view cannot supply daily detail. |
| **A snapshot, or a measured speed gain** | Approved managed table | Stores a copy. Agree on refresh and retention first. |
| **One KPI across many breakdowns** | Unity Catalog metric view | Check how your BI tool will read it (Part 5). |

### Say what one row represents

This is called the grain. Write “one row per …” and name the unique key. The two example tables have different grains.

**Invoices: one row per invoice**

| invoice_id | Region | Amount | Status |
| --- | --- | ---: | --- |
| **A** | North | \$200 | Complete |
| **B** | South | \$150 | Complete |
| **C** | North | \$100 | Complete |
| **D** | North | \$60 | Cancelled |

**Payments: one row per payment event**

| invoice_id | Date | Amount | Type |
| --- | --- | ---: | --- |
| **A** | Mar 10 | \$120 | Receipt |
| **A** | Mar 24 | \$80 | Receipt |
| **B** | Mar 18 | \$150 | Receipt |
| **B** | Apr 3 | -\$30 | Refund |

You will meet four kinds of table:

- **Fact:** stores events at a fixed grain, such as one row per payment.
- **Dimension:** describes a customer, region, or date, and needs a stable, unique key.
- **Bridge:** connects many-to-many data. Agree how to split amounts before you sum them.
- **Aggregate:** stores a summary at a stated grain, for repeated use.

One wide view is often enough for a single topic. A star schema helps when several reports share the same dimensions.

### Why different grains cause double counting

Invoices A and B each have two payment events, so a direct join repeats both invoice amounts.

| Invoice | Invoice amount | Payment |
| --- | ---: | ---: |
| **A** | \$200 | \$120 |
| **A** | \$200 (repeated) | \$80 |
| **B** | \$150 | \$150 |
| **B** | \$150 (repeated) | -\$30 |
| **C** | \$100 | None |
| **Total** | **\$800** (wrong) | **\$320** |

Invoice value becomes \$800 instead of \$450. Collected cash is still correct at \$320, which makes the error easy to miss. The fix is to sum payments by invoice first, then join.

| Invoice | Invoice amount | Net receipts |
| --- | ---: | ---: |
| **A** | \$200 | \$200 |
| **B** | \$150 | \$120 |
| **C** | \$100 | \$0 |
| **Total** | **\$450** | **\$320** |

### Group first, join second

```sql
-- 1. One row per invoice, through Apr 5 (UTC)
CREATE VIEW analytics.build.payments_by_invoice AS
SELECT invoice_id,
  SUM(CASE WHEN payment_type = 'refund'
           THEN -amount_usd ELSE amount_usd END) AS net_receipts_usd
FROM billing.source.payments
WHERE payment_status = 'success'
  AND payment_ts < '2026-04-06'
GROUP BY invoice_id;
```

```sql
-- 2. Keep every eligible invoice
CREATE VIEW analytics.published.invoice_receipts AS
SELECT i.invoice_id, i.invoice_region, i.invoice_month,
  i.invoice_amount_usd,
  COALESCE(p.net_receipts_usd, 0) AS net_receipts_usd
FROM billing.source.invoices i
LEFT JOIN analytics.build.payments_by_invoice p
  ON p.invoice_id = i.invoice_id
WHERE i.invoice_status <> 'cancelled';
```

Run four checks before anyone uses the result:

1. **Keys:** look for duplicate and null keys on both sides.
2. **Matches:** decide how to treat unmatched rows. Invoice C shows \$0, which is only safe because the payment feed is complete.
3. **Control totals:** expect 3 rows, \$450 invoiced, and \$320 collected.
4. **Relationships:** document the join. Test keys before you declare them, because Unity Catalog does not enforce declared keys.

If a check fails, find the cause. Do not hide duplicates with `SELECT DISTINCT`.

## Part 3: Define

### Settle the date rule first

“March collections” has two valid readings, and they give different numbers.

| Reading | Result | What it means |
| --- | ---: | --- |
| **By invoice month** | \$320 | Collected so far on invoices issued in March. The April 3 refund lowers March, because invoice B was issued in March. |
| **By payment month** | \$350 | Cash that came in during March. The April 3 refund lowers April instead. |

This guide uses invoice month in UTC. Payment-month cash is a separate KPI with its own name and approval.

### Write a metric contract for every KPI

One page records how the number is calculated, where it is valid, and who approves it. You can copy this one as a template.

| Field | Example: Net Receipts USD |
| --- | --- |
| **Business question** | How much have we collected on invoices issued in a period? |
| **Source and grain** | `analytics.published.invoice_receipts`, one row per eligible invoice |
| **Calculation** | Successful receipts less successful refunds, through the cutoff |
| **Exclusions** | Cancelled invoices, and pending or failed payments |
| **Date, unit, breakdowns** | Invoice month in UTC. USD only. Break down by invoice region. |
| **Missing data** | No payment on a complete feed means \$0. An incomplete feed fails the quality check. |
| **Owners** | Finance approves the KPI. The data team owns the model. |
| **Version and refresh** | Version number, approval date, and refresh target |
| **Not supported** | Payment-month cash flow, or a split by product, without a separate approved rule |

### Calculate rates from totals

| Region | Invoices | Invoice value | Net receipts | Collection rate |
| --- | ---: | ---: | ---: | ---: |
| **North** | 2 | \$300 | \$200 | 66.67% |
| **South** | 1 | \$150 | \$120 | 80.00% |
| **All regions** | **3** | **\$450** | **\$320** | **71.11%** |

The overall rate is \$320 ÷ \$450 = 71.11%. Averaging the two regional rates gives 73.33%, which looks close but is wrong. If eligible invoice value is zero, show “Not applicable” instead of a rate.

### Define the KPI once in a metric view

A metric view stores the calculation, and each tool chooses the breakdown when it asks. Check the runtime needed for each feature in the Databricks documentation.

```sql
CREATE OR REPLACE VIEW analytics.published.receipt_metrics
WITH METRICS LANGUAGE YAML AS $$
version: 1.1
source: analytics.published.invoice_receipts
fields:
  - name: invoice_month
    expr: invoice_month
  - name: invoice_region
    expr: invoice_region
  - name: invoice_amount_usd
    expr: invoice_amount_usd
  - name: net_receipts_usd
    expr: net_receipts_usd
measures:
  - name: total_net_receipts_usd
    expr: SUM(net_receipts_usd)
    display_name: "Net Receipts USD"
    synonyms: ["collected amount", "collections"]
  - name: collection_rate
    expr: SUM(net_receipts_usd) / NULLIF(SUM(invoice_amount_usd), 0)
$$;
```

To ask for it by region:

```sql
SELECT invoice_region, MEASURE(total_net_receipts_usd)
FROM analytics.published.receipt_metrics
GROUP BY invoice_region;
```

## Part 4: Publish and protect

### Move work through clear stages

Reports, dashboards, and agents should only read the last stage. The names are examples.

| Stage | Example | What belongs there |
| --- | --- | --- |
| **Source** | `billing.source` | Approved source tables and views. Record where each one comes from. |
| **Develop** | `analytics.dev` | Experiments. Keep them away from production reports and agents. |
| **Build** | `analytics.build` | Restricted build objects, such as `payments_by_invoice`. |
| **Published** | `analytics.published` | Reviewed objects, such as `invoice_receipts` and `receipt_metrics`. |

Before anything is published, it needs:

- **An owner,** preferably a group.
- **Documentation** of grain, keys, column meanings, and refresh timing.
- **Approval** of the joins, totals, and KPI definition.
- **A change plan** that covers who uses it and how to roll it back.

Approval of a source view does not cover a new join or a new stored copy.

### Treat every stored copy as a new asset

A table or imported dataset has its own owner, approvals, and access rules. Answer four questions first:

- **Are we allowed to store it?** Agree what can be stored, where, and for how long.
- **Is the source complete?** Wait until every source is complete for the agreed period.
- **What if the data is corrected?** Rebuild the affected keys or periods. A rerun must not duplicate amounts.
- **How will readers know it is stale?** Show the data cutoff and load time. If a load fails, flag it or suspend access as agreed.

In the example, a stored March total built in March shows \$350. After the April 3 refund, it must be rebuilt to show \$320.

### Protect data at three levels

Set access once in Unity Catalog, then test what each reader group really sees.

- **Object: who can open it?** Grant access to approved groups. Separate source readers, model builders, and report readers.
- **Row: which records can they see?** A North-only reader sees North invoices only. Keep region in any restricted summary.
- **Column: which values can they see?** Leave out customer email when people only need totals. If it is needed, restrict or mask it.

| Row or column control | Use it when |
| --- | --- |
| **Tag-based policy (ABAC)** | The same rule applies to many tagged tables, such as masking all emails. |
| **Table filter or column mask** | The rule is specific to one table, or only a few tables need it. |
| **Dynamic view** | You already combine or reshape data and the rules depend on who is asking. |

Metric views cannot carry these policies. Apply them to the source tables and test the full path as the reader.

## Part 5: Use it in BI

### Connect to the approved definition

Pick the first route your tool and platform support. Then compare the result with the known answer. Keep the business name “Net Receipts USD” the same in every report.

| Route | Good for | Check first |
| --- | --- | --- |
| **AI/BI dashboard on the metric view** | Dashboards built in Databricks | Reads the metric view directly. |
| **Publish the metric view to Power BI** | Power BI models that need the measures | Announced as a private preview in November 2026, so confirm availability. Compare the measure list, because unsupported measures are left out without an error. |
| **Native query with MEASURE()** | Power BI reports in DirectQuery mode | The query fixes the available breakdowns. |
| **Wrapper view over the metric view** | Tools that only read tables and views | Fixed grain. Do not sum or average its rates. |
| **Approved view at a defined grain** | When metric views are not an option | Rebuild the measure from the contract and reconcile it. |

### Check whose permissions the report uses

The same model can show different data depending on how the report reads it.

| How it is delivered | Data is read as | What to do |
| --- | --- | --- |
| **AI/BI dashboard, individual data permissions** | The viewer | Use this when results must vary by viewer. |
| **AI/BI dashboard, shared data permissions** | The publisher | Every viewer sees the publisher’s data. Share only with people cleared for all of it. |
| **Power BI DirectQuery with single sign-on** | The viewer | Confirm single sign-on is on. Without it, one stored credential reads for everyone. |
| **Power BI Import** | The refresh identity | Catalog rules do not follow the copy. Set row-level security in Power BI. |
| **Stored summary table** | The refresh identity | Set access on the new table. Keep region so rows can still be filtered. |

Test the published report as each reader group. The author’s preview does not prove access. Retest downloads, drill-through, and cached results after any access change.

## Part 6: Use it in Genie

### Genie relies on the model you have already built

Genie answers plain-language questions by writing SQL against the sources you give it. Parts 1 to 4 already give it tested joins, approved measures, clear names, and access rules. For Genie you add one topic and audience, local wording, verified examples, clarifying questions, and benchmark questions. Fix a wrong join or KPI in the model. Extra instructions in Genie only hide it.

### Build a focused Genie Agent

Add context in this order. Move to the next step only when the one before is not enough.

1. **Published sources:** start with approved views. Aim for five or fewer.
2. **SQL expressions:** define metrics, filters, and terms the sources do not cover.
3. **Verified example SQL:** show how to answer complex or misread questions.
4. **Trusted functions:** use them for approved logic that takes parameters.
5. **Text instructions:** use them as a last resort, and keep them short and specific.

Put definitions that every tool needs in Unity Catalog. Use the Genie Knowledge Store for rules that apply to one agent only. Avoid two sources that hold competing versions of the same measure.

### Teach Genie to ask when a question is unclear

The date rule from Part 3 becomes a clarifying question. This conversation is illustrative.

**User:** What were our March collections?

**Genie:** Do you mean invoices issued in March 2026, or payments received in March 2026?

**User:** Invoices issued in March.

**Genie:** Net Receipts USD for March 2026 invoices is \$320, with payments through April 5 (UTC). North is \$200 and South is \$120.

A good instruction names four things: the trigger, the missing detail, the action (ask before running a query), and the exact question to ask. If the user means payments received, Genie should say this model only answers by invoice month.

### Check access for each path

| How people reach it | Whose permissions apply | Dashboard filters | What to do |
| --- | --- | --- | --- |
| **Standalone Genie Agent** | The reader’s own. The author supplies warehouse access. | Not applicable | Split agents when audiences need different sources. |
| **Agent created with a dashboard** | Same as the dashboard: viewer or publisher | Carry over | Use individual permissions if results must vary by viewer. |
| **Existing agent linked to a dashboard** | Set on the agent, not on the dashboard | Do not carry over | Tell readers that answers may not match the filtered chart. |

Test the dashboard and Ask Genie separately, as each reader group.

## Part 7: Release and run

### Test against answers you already know

Run every test in the published tool, as a real reader group, with the same cutoff and filters.

| Test | Expected result | Run in |
| --- | --- | --- |
| **Total and regions** | \$320 in total. North \$200 and South \$120. | BI and Genie |
| **Collection rate** | 71.11%. Shows “Not applicable” when invoice value is zero. | BI and Genie |
| **North-only reader** | \$200 only. No South values and no overall total. | BI and Genie |
| **Reader without access** | Access is denied, or no data is returned. | BI and Genie |
| **Protected field** | No customer email in answers, exports, or drill-through. | BI and Genie |
| **Unsupported detail** | A monthly summary does not return payment times. | BI and Genie |
| **Unclear date** | Asks whether March means invoice date or payment date. | Genie |
| **Reworded question** | The same answer for paraphrases and follow-ups. | Genie |

Keep Genie benchmark questions separate from the examples you gave it. Release only when critical answers reconcile and every access test passes.

### When numbers disagree, find the layer that caused it

Capture the question, reader, filters, cutoff, and expected result. Compare the tools using the same settings, then use this table to find the layer. Fix it there and add a test.

| What you see | Where to look | Who acts |
| --- | --- | --- |
| **Only a report is wrong** | Report filters, refresh time, and local measures | BI team |
| **Only Genie is wrong** | Genie’s SQL, examples, and instructions | Genie author |
| **Every tool is wrong** | Published model totals, then the source | Model owner, then data engineers |
| **The definition changed** | Lineage, affected reports, and Genie benchmarks | Metric owner, then each team retests |

For a breaking change, run both versions in parallel and confirm that everyone has moved before you retire the old one.

### Release checklist

**Model (data engineers)**

- [ ] Existing views reused
- [ ] Grain and key written down
- [ ] Joins and totals reconciled
- [ ] Refresh and cutoff documented

**KPI (metric owner)**

- [ ] Contract approved
- [ ] Defined once, in one place
- [ ] Rates divide totals
- [ ] Limits stated

**Access (governance)**

- [ ] Granted to groups
- [ ] Row and column rules set at source
- [ ] Tested as each reader
- [ ] Stored copies approved

**BI (BI and reporting)**

- [ ] Uses the approved measure
- [ ] Correct permission mode
- [ ] Matches known answers
- [ ] Exports and drill-through tested

**Genie (Genie authors, if used)**

- [ ] One topic, few sources
- [ ] Verified examples added
- [ ] Asks when unclear
- [ ] Benchmarks pass

**Keep the evidence:** version, cutoff, expected and actual results, readers tested, approver, support contact, and rollback owner. Do not record passwords or secrets.

## References

Product details were checked on December 29, 2026. Confirm feature availability on your platform before you plan around it.

- [Star schema guidance for Power BI](https://learn.microsoft.com/power-bi/guidance/star-schema)
- [Unity Catalog metric views](https://docs.databricks.com/aws/en/uc-semantics/metric-views/)
- [Metric views in external BI tools](https://docs.databricks.com/aws/en/uc-semantics/metric-views/bi-tools)
- [Connect metric views to Power BI](https://docs.databricks.com/aws/en/partners/bi/power-bi/publish-metric-views)
- [Row filters and column masks](https://docs.databricks.com/aws/en/data-governance/unity-catalog/filters-and-masks/)
- [Tag-based policy limits](https://docs.databricks.com/aws/en/data-governance/unity-catalog/abac/requirements)
- [Set up a Genie Agent](https://docs.databricks.com/aws/en/genie-agents/set-up)
- [Curate an effective Genie Agent](https://docs.databricks.com/aws/en/genie-agents/best-practices)
- [Test and monitor a Genie Agent](https://docs.databricks.com/aws/en/genie-agents/monitor)
- [Genie Agents with dashboards](https://docs.databricks.com/aws/en/dashboards/genie-spaces)
