# PowerPoint build guide: semantic layer best practices

This page has everything needed to rebuild the 26-slide deck with Copilot in PowerPoint: layout, graphics, colours, fonts, text, tables, SQL, and speaker notes.

**Best result, one slide at a time.** Open a blank deck and Copilot. Copy the Setup block, send it, then copy and send each slide block in order, in the same chat. Each block has a copy button in its top right corner.

**Faster, all at once.** Copy this whole page into a Word document and save it to OneDrive. In Copilot, type `/`, pick the file, and send: `Create this presentation exactly as specified, one slide per section, using the Setup rules. Do not summarise.` Then fix any slide by sending its block.

All data in this guide is fictional.

## Update: add context before the problem slide

For a deck that is already built. Afterwards the order is: cover, semantic layer definition, example data, the problem, then the rest. The deck has 27 slides.

**Step 1.** In the slide panel, drag slide 4 ("A semantic layer gives data a shared business meaning") to sit right after the cover. Open it, then send:

~~~text
Edit this slide only (the "A semantic layer gives data a shared business meaning" slide, now slide 2). Keep its layout, diagram, colours, fonts and sizes. Change only this text.

Section label: Start here
Subtitle: A shared data model that defines what each row means, how metrics work, and who sees what.

Speaker notes: A semantic layer is a shared data model that gives source data business meaning. It is not a product name. It sits between the source data and every tool that reads it, and it answers four questions once: what a row means, how each metric is calculated, which comparisons are valid, and who can see what. In Databricks it is usually made of governed views, tables, and metric views in Unity Catalog. Next, we look at the small example used through the deck.
~~~

**Step 2.** Add the example data slide:

~~~text
Add a new slide after slide 2. Match the frame, fonts and colours of the other slides in this deck.
Section label: Start here
Audience tag: For everyone
Title: The example: three invoices issued in March
Subtitle: A fictional company bills its customers in March 2026. We check what it has collected by April 5.

Left (x 0.6, 7.3 in wide): heading "What the data shows" 18 pt bold, then an editable table, 14 pt, column widths 1.0 / 1.0 / 1.5 / 1.2 / 1.2 / 1.4 in, headers on one line, amounts right-aligned, Total row bold:
Invoice | Region | Invoice value | Received | Refunded | Net receipts
A | North | $200 | $200 | $0 | $200
B | South | $150 | $150 | $30 | $120
C | North | $100 | $0 | $0 | $0
Total | | $450 | $350 | $30 | $320
Under the table, 15 pt Grey: "A was paid in two parts and B was partly refunded, which matters on the next slide. A cancelled $60 invoice is left out."

Right (x 8.3, 4.43 in wide): heading "What the terms mean" 18 pt bold, then three stacked Light green cards. Each has a bold Green name on the left, a bold number on the right, and 15 pt text below:
Invoice value | $450 | The amount billed to customers on March invoices, without cancelled ones.
Net receipts | $320 | Money received for those invoices, less refunds, up to April 5.
Collection rate | 71.11% | The share of billed money collected: net receipts ÷ invoice value.

Takeaway bar: Correct answer: $320 ÷ $450 = 71.11%. Keep this number in mind for the next slide.

Speaker notes: All data is fictional. The company billed $450 on three March invoices. By April 5 it had received $350 and refunded $30, so it kept $320. Net receipts divided by invoice value gives the collection rate, 71.11%. On the next slide, two reports use this same data and only one gets it right.
~~~

**Step 3.** Tidy the problem slide:

~~~text
Edit one slide. Keep its layout, colours, fonts and sizes. Change only this text.

Slide 4, "The same question can return two different answers":
Subtitle: The same three invoices give two different collection rates. Both queries run without an error.
~~~

## Update: show how the five rules apply

Rebuilds the five rules slide as a journey, with what to do and why it matters at each step.

~~~text
Rebuild the slide "Five rules, then read the parts you need". Remove its two lists and colour key. Match the fonts, colours and frame of the other slides in this deck.
Section label: How to use this guide
Audience tag: For everyone
Title: Five rules to follow from request to release
Subtitle: Each rule belongs to one step of your work. Together they keep every tool’s answer the same.
Make the title box end before the audience tag, so it does not cover it.

Layout: five equal columns (2.29 in wide, 0.17 in apart, x from 0.6). At y 2.05, a Green arrow shape pointing right (0.62 high) with the step number and name, 18 pt bold white. Under each arrow, a Light green card (y 2.8, 3.45 high) with, from top to bottom: the rule, 16 pt bold Deep green; "What you do", 14 pt bold Green, with its text, 14 pt; "Why it matters", 14 pt bold Green, with its text, 14 pt; and the "Read" line, 14 pt Grey, at the bottom. Line up each part across all five cards.

Step | Rule | What you do | Why it matters | Read
1 Start | Reuse approved data before you build | Look for an approved view first. | No second version of the same number. | Read Parts 1 and 2
2 Model | Agree what one row represents | Write it down: “one row per invoice.” | Stops the double counting in Report B. | Read Part 2
3 Define | Give each KPI one approved definition | Record the formula, dates, and owner. | Every tool gives the same answer. | Read Part 3
4 Protect | Limit access, then test as a reader | Grant access by group and test each one. | People see only what they should. | Read Part 4
5 Release | Check results against known answers | Compare with totals you already trust. | You find errors before readers do. | Read Part 7

Takeaway bar: Next slide: which parts to read for your role.
~~~

Then add the notes:

~~~text
Add these speaker notes to the "Five rules to follow from request to release" slide, word for word.

Read this slide from left to right as the path of one piece of work. When a request comes in, check for approved data first. When you design the model, agree what one row represents. In our example, skipping this step counted invoices twice and dropped the collection rate from 71.11% to 40.00%. Then define the KPI once, protect the data, and check the results before release. Each card shows which part of the guide to read. The next slide shows which parts to read for your role.
~~~

## Update: add the reading guide with the BI and Genie colours

Goes right after the five rules slide. Send the five rules prompt first.

~~~text
Add a new slide right after "Five rules to follow from request to release". Match the frame, fonts and colours of the other slides.
Section label: How to use this guide
Audience tag: For everyone
Title: Read the parts that match your role
Subtitle: The colour tag at the top right of each slide shows who it is for.

Use the exact Green, Blue and Purple of the existing "For everyone", "For BI teams" and "For Genie authors" tags.

Layout: three panels, each with a solid colour header (0.55 in high, white text, name 18 pt bold, parts 15 pt) and a pale tint of the same colour below.
- Left panel, Green (x 0.6, y 2.05, 6.4 x 4.2)
- Top right panel, Blue (x 7.25, y 2.05, 5.48 x 2.0)
- Bottom right panel, Purple (x 7.25, y 4.25, 5.48 x 2.0)
Each row has a 0.46 in rounded square in the panel colour with a white bold number, then the part name 17 pt bold, with 15 pt Grey text below it.

Left header: Everyone | Parts 1 to 4, and Part 7
1 | Understand | Who owns each rule
2 | Model | Reuse, row meaning, and joins
3 | Define | One contract and one measure per KPI
4 | Publish and protect | Stages, stored copies, and access
7 | Release and run | Tests, fixes, and the checklist

Top right header: BI teams | Add Part 5
5 | Use it in BI | Connect dashboards and Power BI to the approved KPI, and check whose access applies.

Bottom right header: Genie authors | Add Part 6
6 | Use it in Genie | Give Genie business context, teach it to ask when unclear, and check access.

Takeaway bar: Not using Genie? Skip Part 6. Nothing else in the guide depends on it.

Speaker notes: Everyone starts with the green parts. BI teams add Part 5 and Genie authors add Part 6, because both tools read the same model. The same colours appear on the tag of every slide.
~~~

## Update: match the request and build process

For teams that request access to curated views, then build in their own catalog. In prompts 1 and 2, fill in the two names in [brackets] first.

### 1. Five rules and ownership slides

~~~text
Edit two slides. Keep the layout, colours, fonts and sizes. Change only the text below.
In my text, replace SOURCE with "[name of your source zone]" and TEAM CATALOG with "[name of your team's catalog]".

Slide "Five rules to follow from request to release":
Card 1, What you do: Request access to approved SOURCE views.
Card 4, What you do: Set group access on what you publish.
Card 4, Why it matters: Source approval covers you, not your readers.

Slide "Put each rule in the layer that owns it", table column "Where it belongs":
Row "Source codes and quality": SOURCE data team
Row "Joins and reusable fields": TEAM CATALOG
~~~

### 2. Process slide

~~~text
Edit the slide "Move work through clear stages before people rely on it". Keep the layout, colours, fonts and sizes. Change only the text below.
In my text, replace SOURCE with "[name of your source zone]" and TEAM CATALOG with "[name of your team's catalog]".

Title: How data moves from request to report
Subtitle: Reports, dashboards, and Genie should read only what is published in the last step.

Top boxes (name | who does it, replacing the schema name | text):
1 Curate | Data team | Cleans the data and registers approved SOURCE views in Unity Catalog.
2 Request | Your team and governance | Ask for the views you need. Governance approves access.
3 Build | Your team | Join views in TEAM CATALOG. Create a table only if a view is not enough.
4 Publish | Your team | Release reviewed objects that BI reports and Genie can read.
Show the "who does it" line in the normal deck font, not Courier New. Keep the lower half as it is.

Takeaway bar: Access to a source view does not approve a new join, a stored copy, or new readers.

Speaker notes: The data team curates the data and registers views in Unity Catalog. Your team requests access and governance approves it. You then build in your own catalog, for a BI report or a Genie Agent. Start with a view. Create a table only when you need a snapshot or a measured speed gain, and confirm that storing a copy is allowed. Only reviewed objects are published for reports and Genie.
~~~

### 3. Stored copy slide

~~~text
Edit the slide "Treat every stored copy as a new asset". Keep the layout, colours, fonts and sizes. Change only the text below.

Subtitle: Joining source views into your own table creates a new asset. Answer four questions first.
Card 1 text: Access to read a view may not include storing a copy. Confirm what, where, and how long.

Add to the start of the speaker notes: A view in your catalog reads the source each time it is queried. A table is a copy that your team now owns, including its refresh, its access, and its corrections.
~~~

### 4. Access slide

~~~text
Edit the slide "Protect data in the catalog, at three levels". Keep the layout, colours, fonts and sizes. Change only the text below.

Subtitle: Source access is approved through governance. You control access to what you build from it.
Object card text: Grant each published object to approved groups. Source approval covers your team, not your readers.

Replace the table with:
Access control | Use it when
Group grants (RBAC) | Everyone in a role needs the same published table, view, or metric view.
Row filter or column mask | A role should see only part of a table you own. Not available on views.
Dynamic view | You publish a view and the result depends on the reader's group.

Takeaway bar: Your access was approved for your team. Set access again for the people who read what you build.

Speaker notes: Governance already controls who can read the source views. This slide is about what your team publishes. On most compute, readers of your view need access to the view, not to the source behind it, so your grants decide who sees the data. Row filters and column masks work on tables, not views. If you publish a view and groups should see different rows or values, use a dynamic view. If you create a table, set its access from the start. Test as each reader group before release.
~~~

## Setup

~~~text
SETUP. Apply these rules to every slide. If I send slides one at a time, wait for slide 1 before you create anything.

Size: 16:9 widescreen, 13.33 x 7.5 in. White background. Font: Arial only. Flat design: no photos, icons, stock art, gradients, shadows or animations.

Colours:
Deep green #123D2A, Green #1F7A3D, Light green #EEF4EE, Blue #1B6C8C, Purple #6A3D9A, Red #B3372B, Grey #55635B, Ink #1B2420

Frame on every slide except the cover:
- Part label: top left (x 0.6, y 0.36), 13 pt bold Grey
- Audience tag: top right (x 10.83, y 0.35, 1.9 x 0.32), rounded pill, 12 pt bold white text. Fill: Green "For everyone", Blue "For BI teams", Purple "For Genie authors", Grey "Reference"
- Title: x 0.6, y 0.72, 29 pt bold Deep green, one line
- Subtitle: x 0.6, y 1.38, 16 pt Grey, one line
- Content: from y 2.05, side margins 0.6 in
- Takeaway bar when given: y 6.5, 12.13 x 0.42 in, Light green rounded bar, 15 pt bold Deep green text (Blue in Part 5, Purple in Part 6)
- Footer: "Semantic layer best practices" left and slide number right, 10 pt Grey

Tables: real editable tables. Header Deep green with bold white text, rows alternate white and Light green, thin #D5DFD7 borders, first column bold, 15 pt Ink.
Cards: rounded rectangles, no outline. A "tint" is that colour at 8% strength.
Number circles: 0.42 in circle, white bold number.
Code panels: Deep green rounded panel, white Courier New, SQL keywords bold.

Use my text word for word. Do not add, shorten or invent anything. Keep all text inside its shape. Add the speaker notes I give you.
~~~

## Slide 1: Cover

~~~text
Create slide 1. Use the Setup rules.

Layout and content:
Full Deep green background. No frame, tag or footer.
Left side: title, 48 pt bold white, two lines: "Semantic layer best practices". Under it, 19 pt white: "One definition behind every report, dashboard, query, and AI agent. For data engineers, analysts, BI teams, and Genie authors." Bottom left, 14 pt white: "December 2026".
Right side, a hub diagram: one white rounded card (x 7.9, y 2.55, 2.05 x 2.4) with "Net Receipts USD" 14 pt bold Deep green, "$320" 44 pt bold Green, "Defined once and tested" 14 pt Grey, all centred.
Four thin white lines run from the card's right edge to four Green rounded boxes stacked on the far right (x 10.55, 2.1 x 0.7 each). White 15 pt text, amount bold: "Reports $320", "Dashboards $320", "SQL queries $320", "AI agents $320".

Speaker notes: This guide is for anyone who builds or reads reporting data. The first four parts apply whichever tool you use. Part 5 is for BI teams and Part 6 is for Genie authors. All figures in the examples are fictional.
~~~

## Slide 2: The same question can return two different answers

~~~text
Create slide 2. Use the Setup rules.
Part label: The problem
Audience tag: For everyone
Title: The same question can return two different answers
Subtitle: “What share of March invoice value have we collected?” Both queries below run without an error.

Layout and content:
Two equal cards side by side (each 5.93 x 3.55 in, y 2.1).
Left card, Green tint, text in Green: "Report A" 20 pt bold; "Counts each invoice once" 16 pt Ink; "71.11%" 66 pt bold; "collection rate" 15 pt Grey; bottom line 18 pt Ink: "Invoice value $450   Net receipts $320" (amounts bold).
Right card, Red tint, text in Red: "Report B"; "Counts an invoice again for every payment"; "40.00%"; "collection rate"; "Invoice value $800   Net receipts $320". Same sizes as the left card.
Below the cards, full width, 18 pt bold Deep green: "The data is the same. The difference is an unwritten rule about how invoices and payments combine. A semantic layer writes that rule down once, so every tool uses it."

Speaker notes: Start here because this is the problem the whole guide solves. Both reports use the same invoices and payments. Report B joins invoices to payments directly, so an invoice with two payments is counted twice. Collected cash is still right at $320, which makes the error easy to miss. The collection rate falls from about 71% to 40%. Part 2 shows how it happens and how to prevent it.
~~~

## Slide 3: Five rules, then read the parts you need

~~~text
Create slide 3. Use the Setup rules.
Part label: How to use this guide
Audience tag: For everyone
Title: Five rules, then read the parts you need
Subtitle: Parts 1 to 4 and Part 7 apply to every tool. Parts 5 and 6 build on them.

Layout and content:
Two columns.
Left column, heading "The five rules" 20 pt bold Deep green. Five rows with Deep green number circles and 18 pt Ink text:
1 Reuse approved data before you build.
2 Say what one row represents.
3 Give each KPI one approved definition.
4 Protect the data, then test as a reader.
5 Release when known answers match.
Right column (x 7.1), heading "What to read" 20 pt bold Deep green. Seven rows, each a 0.42 in rounded square with a white number, then the part name in bold in the square's colour, then Ink text, 15 pt (use a space, not the hyphen):
1 Green: Understand - What it is and who owns it
2 Green: Model - Grain, joins, and the right object
3 Green: Define - One contract per KPI
4 Green: Publish and protect - Stages, copies, and access
5 Blue: Use it in BI - Dashboards and Power BI
6 Purple: Use it in Genie - Context, questions, and access
7 Green: Release and run - Tests, fixes, and the checklist
Below the right column, a small colour key, 13 pt Grey: Green dot "Everyone", Blue dot "BI teams", Purple dot "Genie authors".

Speaker notes: If you only remember one slide, use the five rules on the left. On the right, Genie authors and BI teams both need Parts 1 to 4 first, because their tools read the same model. If you do not use Genie, skip Part 6 and nothing else in the guide depends on it.
~~~

## Slide 4: A semantic layer gives data a shared business meaning

~~~text
Create slide 4. Use the Setup rules.
Part label: Part 1: Understand
Audience tag: For everyone
Title: A semantic layer gives data a shared business meaning
Subtitle: It sits between source data and every tool that reads it, and it answers four questions once.

Layout and content:
Left-to-right flow diagram with three zones and a Grey block arrow between each.
Left zone, heading "Source data" 18 pt bold. Two Light green cards (2.5 x 1.15): "Invoices" bold with "One row per invoice" in Grey; "Payments" bold with "One row per payment" in Grey.
Centre zone, a large Deep green rounded panel (x 3.9, y 2.1, 5.55 x 4.15), heading "Semantic layer" 20 pt bold white. Inside, a 2 x 2 grid of white cards. Headings 16 pt bold Green, text 15 pt Ink:
- Row meaning: What does one row represent?
- Metrics: How is each number calculated?
- Valid comparisons: Which dates and breakdowns work?
- Access: Who can see which rows and values?
Right zone, heading "Any tool" 18 pt bold. Four stacked Light green boxes, centred bold 15 pt: "Power BI reports", "AI/BI dashboards", "SQL and notebooks", "Genie and agents".

Takeaway bar: Without this layer, every report author and every AI tool has to guess these rules.

Speaker notes: A semantic layer is a shared data model that gives source data business meaning. It is not a product name. In Databricks it is usually made of governed views, tables, and metric views in Unity Catalog. Without it, every report author, analyst, and AI tool has to guess the same rules, and they will not all guess the same way.
~~~

## Slide 5: Put each rule in the layer that owns it

~~~text
Create slide 5. Use the Setup rules.
Part label: Part 1: Understand
Audience tag: For everyone
Title: Put each rule in the layer that owns it
Subtitle: A rule fixed in one report helps one report. The same rule fixed in the right layer helps every tool.

Layout and content:
One full-width table, 16 pt, row height about 0.72 in.

Table (column widths 3.0 / 4.1 / 5.0 in):
Decision | Where it belongs | In our example
Source codes and quality | Source data owner | Report duplicate invoice keys. Do not drop rows in one report.
Joins and reusable fields | Shared model | Combine invoices and payments at one row per invoice.
KPI calculation | Approved measure, agreed with the metric owner | Net Receipts USD is receipts less refunds.
Words people use | Shared metadata first, then the tool | Link “collected amount” to Net Receipts USD.
Formatting and visuals | Report or dashboard | Show a currency symbol without changing the measure.

Takeaway bar: Before you reuse or store source data, confirm the allowed purpose and audience.

Speaker notes: Use this table when someone asks where a fix should go. The common mistake is fixing a source or join problem inside one report. The next report then shows a different number. Confirm the allowed purpose and audience before you reuse or store any source data.
~~~

## Slide 6: Reuse first, then add the simplest object that fits

~~~text
Create slide 6. Use the Setup rules.
Part label: Part 2: Model
Audience tag: For everyone
Title: Reuse first, then add the simplest object that fits
Subtitle: Write down three real questions. Note the audience, detail, metric, date, and freshness each one needs.

Layout and content:
One full-width table, 16 pt, row height about 0.72 in.

Table (column widths 4.5 / 3.1 / 4.5 in):
What you need | Use | Keep in mind
An existing view already answers the question | Approved shared view | Check that your readers have access. Nothing to build.
Joined sources or reusable fields | Logical view | Runs when queried and stores no copy.
The same monthly or regional summary, often | Aggregate view | Runs when queried. A monthly view cannot supply daily detail.
A snapshot, or a measured speed gain | Approved managed table | Stores a copy. Agree on refresh and retention first.
One KPI across many breakdowns | Unity Catalog metric view | Check how your BI tool will read it (Part 5).

Takeaway bar: Stop at the first row that fits. Each step down adds something to own and maintain.

Speaker notes: Work down the table and stop at the first row that answers your questions. An aggregate view and an aggregate table are different things. The view runs its query each time and stores nothing. A table stores a copy, so it needs approval, a refresh, and a retention rule. A monthly summary of either kind cannot answer a daily question. Metric views are covered in Part 3 and the Power BI options in Part 5.
~~~

## Slide 7: Say what one row represents before you build

~~~text
Create slide 7. Use the Setup rules.
Part label: Part 2: Model
Audience tag: For everyone
Title: Say what one row represents before you build
Subtitle: This is called the grain. Write “one row per …” and name the unique key.

Layout and content:
Left half: two small tables, 14 pt, compact rows, amounts right-aligned, each with a 16 pt label above.
Label 1: "Invoices: one row per invoice" ("Invoices:" bold). "Cancelled" is Red.
Label 2: "Payments: one row per payment event" ("Payments:" bold). "-$30" is Red.
Right half (x 7.1), heading "Four kinds of table" 16 pt bold Deep green. Four stacked Light green cards (5.63 x 0.9). Bold Green name on the left, 15 pt Ink text on the right:
- Fact: Stores events at a fixed grain, such as one row per payment.
- Dimension: Describes a customer, region, or date. Needs a stable, unique key.
- Bridge: Connects many-to-many data. Agree how to split amounts first.
- Aggregate: Stores a summary at a stated grain, for repeated use.

Table 1 (column widths 1.4 / 1.4 / 1.4 / 1.7 in):
invoice_id | Region | Amount | Status
A | North | $200 | Complete
B | South | $150 | Complete
C | North | $100 | Complete
D | North | $60 | Cancelled

Table 2 (column widths 1.4 / 1.4 / 1.4 / 1.7 in):
invoice_id | Date | Amount | Type
A | Mar 10 | $120 | Receipt
A | Mar 24 | $80 | Receipt
B | Mar 18 | $150 | Receipt
B | Apr 3 | -$30 | Refund

Speaker notes: These two small tables run through the rest of the guide. All values are fictional. Invoice D is cancelled, so it is not eligible. Notice that the two tables have different grains: one row per invoice, and one row per payment event. One wide view is often enough for a single topic. A star schema helps when several reports share the same dimensions.
~~~

## Slide 8: Joining different grains counts invoices twice

~~~text
Create slide 8. Use the Setup rules.
Part label: Part 2: Model
Audience tag: For everyone
Title: Joining different grains counts invoices twice
Subtitle: Invoices A and B each have two payment events, so a direct join repeats both invoice amounts.

Layout and content:
Two tables side by side with a Grey block arrow between them pointing right. Amounts right-aligned, 16 pt.
Left table: heading "Direct join: five rows" 19 pt bold Red, header row Red. Shade the two repeated rows pale red #F8E3E0, with their invoice letter and amount in bold Red. Total row bold: "$800" 20 pt Red, "$320" 20 pt.
Right table: heading "Payments grouped first: three rows" 19 pt bold Green, header row Green. Total row bold: "$450" 20 pt Green, "$320" 20 pt.
Under the right table, 15 pt Grey: "Invoice C has no payments but stays in the result. Its invoice value still counts toward the collection rate."

Left table (column widths 1.5 / 2.2 / 1.8 in):
Invoice | Invoice amount | Payment
A | $200 | $120
A | $200 again | $80
B | $150 | $150
B | $150 again | -$30
C | $100 | None
Total | $800 | $320

Right table (column widths 1.5 / 2.0 / 2.0 in):
Invoice | Invoice amount | Net receipts
A | $200 | $200
B | $150 | $120
C | $100 | $0
Total | $450 | $320

Takeaway bar: Bring both sides to the same grain before you join them.

Speaker notes: Walk through the left table first. A appears twice because it has two receipts. B appears twice because it has a receipt and a refund. Invoice value becomes $800. Collected cash still adds up to $320, so a quick check of cash alone would not catch the problem. On the right, payments are summed per invoice first, so each invoice appears once. Invoice C has no payments but stays in the result.
~~~

## Slide 9: Group first, join second, then check the result

~~~text
Create slide 9. Use the Setup rules.
Part label: Part 2: Model
Audience tag: For everyone
Title: Group first, join second, then check the result
Subtitle: These two views return one row per eligible invoice. Four checks prove it before anyone uses them.

Layout and content:
Left: a code panel (x 0.6, y 2.05, 6.95 x 4.7), 13 pt, with the SQL below. Comment lines in italics.
Right (x 7.95): four rows with Green number circles, 17 pt bold Deep green headings and 15 pt Ink text:
1 Keys: Look for duplicate and null keys on both sides.
2 Matches: Decide how to treat unmatched rows. Invoice C is $0 as the feed is complete.
3 Control totals: Expect 3 rows, $450 invoiced, and $320 collected.
4 Relationships: Document the join. Test keys before you declare them. They are not enforced.

SQL for the code panel:
-- 1. One row per invoice, through Apr 5 (UTC)
CREATE VIEW analytics.build.payments_by_invoice AS
SELECT invoice_id,
  SUM(CASE WHEN payment_type = 'refund'
           THEN -amount_usd ELSE amount_usd END)
    AS net_receipts_usd
FROM billing.source.payments
WHERE payment_status = 'success'
  AND payment_ts < '2026-04-06'
GROUP BY invoice_id;

-- 2. Keep every eligible invoice
CREATE VIEW analytics.published.invoice_receipts AS
SELECT i.invoice_id, i.invoice_region, i.invoice_month,
  i.invoice_amount_usd,
  COALESCE(p.net_receipts_usd, 0) AS net_receipts_usd
FROM billing.source.invoices i
LEFT JOIN analytics.build.payments_by_invoice p
  ON p.invoice_id = i.invoice_id
WHERE i.invoice_status <> 'cancelled';
~~~

Then add the notes:

~~~text
Add these speaker notes to slide 9, word for word.

The first view brings payments to one row per invoice. The second joins it to invoices with a left join, so invoices with no payments stay in. The cutoff is written as before April 6, which includes all of April 5 in UTC. Replacing a missing payment with zero is only safe when the payment feed is complete. If a check fails, investigate it. Do not hide duplicates with SELECT DISTINCT. Unity Catalog key declarations are informational and do not enforce uniqueness. The example assumes amounts are already in USD.
~~~

## Slide 10: Settle the date rule before anyone builds a report

~~~text
Create slide 10. Use the Setup rules.
Part label: Part 3: Define
Audience tag: For everyone
Title: Settle the date rule before anyone builds a report
Subtitle: “March collections” has two valid readings. They give different numbers.

Layout and content:
Two equal cards side by side (each 5.93 x 4.1 in, y 2.1).
Left card, Green tint: "By invoice month" 20 pt bold Green; "$320" 60 pt bold Green; "How much have we collected so far on invoices issued in March?" 18 pt bold Ink; "The April 3 refund lowers March, because invoice B was issued in March. A late refund can change a past month." 16 pt.
Right card, Blue tint: "By payment month" 20 pt bold Blue; "$350" 60 pt bold Blue; "How much cash came in during March?" 18 pt bold Ink; "The April 3 refund lowers April. March does not change." 16 pt.

Takeaway bar: This guide uses invoice month in UTC. Payment-month cash is a separate KPI with its own name and approval.

Speaker notes: Both numbers are correct for the question they answer. By invoice month, the April refund lowers March because the invoice was issued in March. By payment month, March shows $350 received and the refund belongs to April. This guide uses invoice month. If the business also needs payment-month cash, treat it as a separate KPI with its own name and approval.
~~~

## Slide 11: Write a metric contract for every KPI

~~~text
Create slide 11. Use the Setup rules.
Part label: Part 3: Define
Audience tag: For everyone
Title: Write a metric contract for every KPI
Subtitle: One page records how the number is calculated, where it is valid, and who approves it.

Layout and content:
One full-width table, 16 pt, row height about 0.46 in. No takeaway bar.

Table (column widths 3.1 / 9.0 in):
Field | Example: Net Receipts USD
Business question | How much have we collected on invoices issued in a period?
Source and grain | analytics.published.invoice_receipts, one row per eligible invoice
Calculation | Successful receipts less successful refunds, through the cutoff
Exclusions | Cancelled invoices, and pending or failed payments
Date, unit, breakdowns | Invoice month in UTC. USD only. Break down by invoice region.
Missing data | No payment on a complete feed means $0. An incomplete feed fails the quality check.
Owners | Finance approves the KPI. The data team owns the model.
Version and refresh | Version number, approval date, and refresh target
Not supported | Payment-month cash flow, or a split by product, without a separate approved rule

Speaker notes: You can copy this table as a template. The last row matters as much as the first. Saying what the KPI does not support stops people, and AI tools, from using it for the wrong question. The owners shown are examples.
~~~

## Slide 12: Calculate rates from totals, never from other rates

~~~text
Create slide 12. Use the Setup rules.
Part label: Part 3: Define
Audience tag: For everyone
Title: Calculate rates from totals, never from other rates
Subtitle: North and South have different invoice values, so their rates do not carry equal weight.

Layout and content:
Top: full-width table, 17 pt, numbers right-aligned. The "All regions" row is bold and "71.11%" is Green.
Below: two equal cards (each 5.93 x 1.75 in, y 4.4), formula on the left and a 40 pt bold result on the right.
Left card, Green tint: heading "Correct: divide the totals" 17 pt bold Green; formula "$320 ÷ $450" 18 pt; result "71.11%" Green.
Right card, Red tint: heading "Wrong: average the regional rates" 17 pt bold Red; formula "(66.67% + 80.00%) ÷ 2" 18 pt; result "73.33%" Red.

Table (column widths 2.9 / 2.3 / 2.3 / 2.3 / 2.3 in):
Region | Eligible invoices | Invoice value | Net receipts | Collection rate
North | 2 | $300 | $200 | 66.67%
South | 1 | $150 | $120 | 80.00%
All regions | 3 | $450 | $320 | 71.11%

Takeaway bar: If eligible invoice value is zero, show “Not applicable” instead of a rate.

Speaker notes: The simple average gives 73.33%, which is close enough to look right. That is what makes this error dangerous. Always divide total collected by total invoice value at the level being shown. The same rule applies to any ratio, average, or distinct count.
~~~

## Slide 13: Define the KPI once in a metric view

~~~text
Create slide 13. Use the Setup rules.
Part label: Part 3: Define
Audience tag: For everyone
Title: Define the KPI once in a metric view
Subtitle: A metric view stores the calculation. Each tool chooses the breakdown when it asks.

Layout and content:
Left: a tall code panel (x 0.6, y 2.0, 6.6 x 4.85), 11.5 pt, with code block 1.
Right (x 7.55): four rows, bold Green 15 pt term on the left, 15 pt Ink text on the right:
- Source: The tested view, one row per eligible invoice.
- Fields: The breakdowns and columns people can use.
- Measures: The approved formulas, recalculated for whatever breakdown is asked.
- Synonyms: The words people really say. AI tools use them to find the measure.
Below them, "Ask for it by region" 15 pt bold Deep green, then a small code panel (5.18 x 1.3) with code block 2.

Code block 1:
CREATE OR REPLACE VIEW
  analytics.published.receipt_metrics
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
    expr: SUM(net_receipts_usd)
          / NULLIF(SUM(invoice_amount_usd), 0)
$$;

Code block 2:
SELECT invoice_region,
  MEASURE(total_net_receipts_usd)
FROM analytics.published.receipt_metrics
GROUP BY invoice_region;
~~~

Then add the notes:

~~~text
Add these speaker notes to slide 13, word for word.

A metric view keeps the formula separate from the breakdown. When someone asks by region or by month, the measure is recalculated correctly at that level, including the rate. The two amount columns are listed as fields because Publish to Power BI drops a measure if a column it reads is not declared as a field. Check the runtime needed for each feature in the Databricks documentation.
~~~

## Slide 14: Move work through clear stages before people rely on it

~~~text
Create slide 14. Use the Setup rules.
Part label: Part 4: Publish and protect
Audience tag: For everyone
Title: Move work through clear stages before people rely on it
Subtitle: Reports, dashboards, and agents should only read the last stage.

Layout and content:
Top: four boxes in a row (each 2.8 x 1.95, y 2.1) joined by small Grey arrows. First three Light green, last one solid Green with white text. Heading 18 pt bold, schema name in Courier New 13 pt, text 14 pt:
1 Source | billing.source | Approved source tables and views. Record where each one comes from.
2 Develop | analytics.dev | Experiments. Keep them away from production reports and agents.
3 Build | analytics.build | Restricted build objects, such as payments_by_invoice.
4 Published | analytics.published | Reviewed objects, such as invoice_receipts and receipt_metrics.
Middle: heading "Before anything is published" 19 pt bold Deep green.
Below: four columns under the boxes, each with a Green number circle, a 17 pt bold heading and 15 pt text:
1 Owner: A named owner for each asset, preferably a group.
2 Documentation: Grain, keys, column meanings, and refresh timing.
3 Approval: Joins and totals checked. KPI approved by its owner.
4 Change plan: You know who uses it and how to roll it back.

Takeaway bar: Approval of a source view does not cover a new join or a new stored copy.

Speaker notes: The catalog and schema names are examples. Use your own. Split access groups where audiences differ. Certify eligible assets after review. Mark outdated assets and link to their replacements. Add your own naming rules here.
~~~

## Slide 15: Treat every stored copy as a new asset

~~~text
Create slide 15. Use the Setup rules.
Part label: Part 4: Publish and protect
Audience tag: For everyone
Title: Treat every stored copy as a new asset
Subtitle: A table or imported dataset has its own owner, approvals, and access rules. Answer four questions first.

Layout and content:
A 2 x 2 grid of Light green cards (each 5.93 x 1.4 in), Green number circles, 18 pt bold Deep green headings, 15 pt text:
1 Are we allowed to store it? Agree what can be stored, where, and for how long.
2 Is the source complete? Wait until every source is complete for the agreed period.
3 What if the data is corrected? Rebuild the affected keys or periods. A rerun must not duplicate amounts.
4 How will readers know it is stale? Show the data cutoff and load time. If a load fails, flag it or suspend access as agreed.
Below: one full-width Green tint panel (12.13 x 1.05, y 5.4). Left, "In our example" 17 pt bold Green. Right, 16 pt Ink: "Invoice B was issued in March and partly refunded on April 3. A stored March total built in March shows $350. It must be rebuilt to show $320."
No takeaway bar.

Speaker notes: Views read the source each time. A stored table does not, so it can go stale or drift. Show both the data cutoff and the load completion time, because a load can finish on time with incomplete data. If a load fails or is incomplete, flag the data as stale or suspend access, as agreed with the owner.
~~~

## Slide 16: Protect data in the catalog, at three levels

~~~text
Create slide 16. Use the Setup rules.
Part label: Part 4: Publish and protect
Audience tag: For everyone
Title: Protect data in the catalog, at three levels
Subtitle: Assign people to groups, grant access by role, then test what each group really sees.

Layout and content:
Top: three equal Light green cards (each 3.85 x 2.05, y 2.05). Name 18 pt bold Green, question 16 pt bold Ink, text 15 pt:
- Object | Who can open it? | Grant access to role groups, not to individuals. Separate source readers, model builders, and report readers.
- Row | Which records can they see? | A North-only reader sees North invoices only. Keep region in any restricted summary.
- Column | Which values can they see? | Leave out customer email when people only need totals. If it is needed, restrict or mask it.
Below: one full-width table, 15 pt (y 4.35).

Table (column widths 3.6 / 8.5 in):
Access control | Use it when
Group grants (RBAC) | Everyone in a role needs the same tables, views, or metric views.
Row filter or column mask | A role may open a table but should see only some rows or values.
Dynamic view | You already combine or reshape data and the result depends on the reader's group.

Takeaway bar: RBAC decides who can open an object. Row and column rules decide what they see inside it.

Speaker notes: This guide uses role-based access control. People get access through groups, not one by one. Group grants control who can open an object. Row filters, column masks, and dynamic views then check the reader's group to limit rows or values. Apply row and column rules to the source tables, not the metric view, and test as each group. Review group membership and inherited grants regularly.
~~~

**Already built slide 16 with the old ABAC version?** Send this instead:

~~~text
Edit slide 16 only. Keep the layout, colours, fonts and sizes. Change only the text below.

Subtitle: Assign people to groups, grant access by role, then test what each group really sees.

Object card text: Grant access to role groups, not to individuals. Separate source readers, model builders, and report readers.

Replace the table with:
Access control | Use it when
Group grants (RBAC) | Everyone in a role needs the same tables, views, or metric views.
Row filter or column mask | A role may open a table but should see only some rows or values.
Dynamic view | You already combine or reshape data and the result depends on the reader's group.

Takeaway bar: RBAC decides who can open an object. Row and column rules decide what they see inside it.

Speaker notes: This guide uses role-based access control. People get access through groups, not one by one. Group grants control who can open an object. Row filters, column masks, and dynamic views then check the reader's group to limit rows or values. Apply row and column rules to the source tables, not the metric view, and test as each group. Review group membership and inherited grants regularly.

Then, on slide 26, delete the link "Tag-based policy limits".
~~~

## Slide 17: Connect BI tools to the approved definition

~~~text
Create slide 17. Use the Setup rules.
Part label: Part 5: Use it in BI
Audience tag: For BI teams
Title: Connect BI tools to the approved definition
Subtitle: Pick the first route your tool and platform support. Then compare the result with the known answer.

Layout and content:
One full-width table, 15 pt, Blue header row.

Table (column widths 4.1 / 3.8 / 4.3 in):
Route | Good for | Check first
AI/BI dashboard on the metric view | Dashboards built in Databricks | Reads the metric view directly.
Publish the metric view to Power BI | Power BI models that need the measures | Announced as a preview, so confirm availability. Look for missing measures.
Native query with MEASURE() | Power BI reports in DirectQuery mode | The query fixes the available breakdowns.
Wrapper view over the metric view | Tools that only read tables and views | Fixed grain. Do not sum or average its rates.
Approved view at a defined grain | When metric views are not an option | Rebuild the measure from the contract and reconcile it.

Takeaway bar: Keep the business name “Net Receipts USD” the same in every report, whichever route you use.

Speaker notes: Databricks announced Publish to Power BI for metric views in November 2026 as a private preview. The current documentation page does not state a release status, so confirm that it is available to you before planning around it. After publishing, compare the measure list with the metric view, because unsupported measures are left out without an error. Publishing is one way: edits made in Power BI do not go back to the metric view. The older BI compatibility mode is no longer available in the Power BI connector. A native query or wrapper view fixes the breakdown, so do not sum or average a rate taken from it.
~~~

## Slide 18: Check whose permissions the report uses

~~~text
Create slide 18. Use the Setup rules.
Part label: Part 5: Use it in BI
Audience tag: For BI teams
Title: Check whose permissions the report uses
Subtitle: The same model can show different data depending on how the report reads it.

Layout and content:
One full-width table, 15 pt, Blue header row, row height about 0.76 in.

Table (column widths 4.5 / 2.4 / 5.2 in):
How the report is delivered | Data is read as | What to do
AI/BI dashboard, individual data permissions | The viewer | Use this when results must vary by viewer.
AI/BI dashboard, shared data permissions | The publisher | Every viewer sees the publisher’s data. Share only with people cleared for all of it.
Power BI DirectQuery with single sign-on | The viewer | Confirm single sign-on is on. Without it, one stored credential reads for everyone.
Power BI Import | The refresh identity | Catalog rules do not follow the copy. Set row-level security in Power BI.
Stored summary table | The refresh identity | Set access on the new table. Keep region so rows can still be filtered.

Takeaway bar: Test the published report as each reader group. The author’s preview does not prove access.

Speaker notes: This is the most common access surprise. If a report reads data as one shared identity, every viewer sees what that identity can see. For Power BI in DirectQuery mode, turn on single sign-on when results must vary by viewer. Import copies the data, so Unity Catalog row filters and masks no longer apply to that copy. Retest downloads, drill-through, and cached results after any access change.
~~~

## Slide 19: Genie relies on the model you have already built

~~~text
Create slide 19. Use the Setup rules.
Part label: Part 6: Use it in Genie
Audience tag: For Genie authors
Title: Genie relies on the model you have already built
Subtitle: Genie answers plain-language questions by writing SQL against the sources you give it.

Layout and content:
Two columns of four stacked cards (each 5.6 x 0.82 in) with a large Purple "+" (40 pt bold) between them. In each card, a 15 pt bold Ink line, then a 15 pt Grey line.
Left column, heading "Already done in Parts 1 to 4" 19 pt bold Green, Green tint cards:
- Tested grain and joins / Genie does not have to work out how tables combine.
- Approved measures / It uses your formula instead of writing its own.
- Clear names and descriptions / It can match a question to the right column.
- Access in Unity Catalog / It can only return what the reader is allowed to see.
Right column, heading "What you add for Genie" 19 pt bold Purple, Purple tint cards:
- One topic and audience / A narrow agent is easier to test and trust.
- Local wording and verified examples / Synonyms, SQL expressions, and example queries.
- Clarifying questions / Genie asks when a question has two meanings.
- Benchmark questions / A fixed set of tests with known answers.

Takeaway bar: Fix a wrong join or KPI in the model. Extra instructions in Genie only hide it.

Speaker notes: If Parts 1 to 4 are done well, most of the work for Genie is finished. Genie reads the same views, measures, and descriptions as every other tool. What you add is the context a new analyst on the team would need: the topic, local wording, proven examples, and when to ask a question back. Instructions cannot repair a weak model.
~~~

## Slide 20: Build a focused Genie Agent, one layer at a time

~~~text
Create slide 20. Use the Setup rules.
Part label: Part 6: Use it in Genie
Audience tag: For Genie authors
Title: Build a focused Genie Agent, one layer at a time
Subtitle: Add context in this order. Move to the next step only when the one before is not enough.

Layout and content:
Left (about 60%): five rows with Purple number circles, 17 pt bold Deep green headings, 15 pt text:
1 Published sources: Start with approved views. Aim for five or fewer.
2 SQL expressions: Define metrics, filters, and terms the sources do not cover.
3 Verified example SQL: Show how to answer complex or misread questions.
4 Trusted functions: Use them for approved logic that takes parameters.
5 Text instructions: Use as a last resort. Keep them short and specific.
Right: one Purple tint panel (x 8.0, y 2.05, 4.73 x 4.15). Heading "Where should the context live?" 18 pt bold Purple. Then two blocks, 16 pt bold heading and 15 pt text:
- Shared metadata in Unity Catalog: Definitions every tool needs, such as “Invoice Month is the UTC month the invoice was issued.”
- Genie Knowledge Store: Rules for this agent only, such as a team’s local terms or a join the sources do not declare.

Takeaway bar: Avoid two sources that hold competing versions of the same measure.

Speaker notes: Databricks recommends five or fewer tables as a starting point and supports up to 50 tables, views, or metric views per agent. SQL expressions come before example queries, and plain text instructions come last because they are the least reliable way to control an answer. Avoid adding two sources that contain competing versions of the same measure. Genie Agents were formerly called Genie spaces.
~~~

## Slide 21: Teach Genie to ask when a question is unclear

~~~text
Create slide 21. Use the Setup rules.
Part label: Part 6: Use it in Genie
Audience tag: For Genie authors
Title: Teach Genie to ask when a question is unclear
Subtitle: The date rule from Part 3 becomes a clarifying question. The conversation is illustrative.

Layout and content:
Left: a chat mock-up on a Light green panel (x 0.6, y 2.05, 6.4 x 4.2). Rounded bubbles, 15 pt. User bubbles are Purple with white text on the right. Genie bubbles are white with Ink text on the left:
User: What were our March collections?
Genie: Do you mean invoices issued in March 2026, or payments received in March 2026?
User: Invoices issued in March.
Genie: Net Receipts USD for March 2026 invoices is $320, with payments through April 5 (UTC). North is $200 and South is $120.
Right (x 7.4): heading "What the instruction should contain" 18 pt bold Purple. Four rows, bold term and 15 pt text:
- Trigger: The user asks about collections for a month.
- Missing detail: Invoice date or payment date, and the year.
- Action: Ask before running a query.
- Exact question: “Do you mean invoices issued in …, or payments received in …?”
Below them, a Purple tint box (5.33 x 0.95): "If they mean payments received, Genie should say this model only answers by invoice month."

Takeaway bar: A good clarifying question is better than a confident wrong answer.

Speaker notes: This conversation reuses the date rule from Part 3. The instruction names the trigger, the missing detail, the action, and the exact question to ask. Databricks suggests placing clarifying instructions at the end of the general instructions. If someone wants payments received in March, this model cannot answer it, so Genie should explain the limit rather than give the invoice-month number.
~~~

## Slide 22: Genie access depends on how people reach the agent

~~~text
Create slide 22. Use the Setup rules.
Part label: Part 6: Use it in Genie
Audience tag: For Genie authors
Title: Genie access depends on how people reach the agent
Subtitle: Check three things for each path: whose permissions apply, whether filters carry over, and what to test.

Layout and content:
One full-width table, 16 pt, Purple header row, row height about 1.1 in. Takeaway bar at y 6.2.

Table (column widths 3.1 / 3.6 / 1.9 / 3.5 in):
How people reach it | Whose permissions apply | Filters | What to do
Standalone Genie Agent | The reader’s own. The author supplies warehouse access. | Not applicable | Split agents when audiences need different sources.
Agent created with a dashboard | Same as the dashboard: viewer or publisher | Carry over | Use individual permissions if results must vary by viewer.
Existing agent linked to a dashboard | Set on the agent, not on the dashboard | Do not carry over | Tell readers that answers may not match the filtered chart.

Takeaway bar: Test the dashboard and Ask Genie separately, as each reader group.

Speaker notes: For a standalone agent, the author’s warehouse access is shared with users, but data access always uses each reader’s own Unity Catalog permissions. A dashboard can also have its own agent. If Databricks creates it automatically, it follows the dashboard’s permission setting. If you link an existing agent, it keeps its own settings and ignores the dashboard filters. That can make Ask Genie disagree with the chart beside it.
~~~

## Slide 23: Test against answers you already know

~~~text
Create slide 23. Use the Setup rules.
Part label: Part 7: Release and run
Audience tag: For everyone
Title: Test against answers you already know
Subtitle: Run every test in the published tool, as a real reader group, with the same cutoff and filters.

Layout and content:
One full-width table, 15 pt. The last two columns are centred. "Yes" is bold, Blue under "Run in BI" and Purple under "Run in Genie". "Not needed" is Grey.

Table (column widths 2.9 / 6.0 / 1.5 / 1.7 in):
Test | Expected result | Run in BI | Run in Genie
Total and regions | $320 in total. North $200 and South $120. | Yes | Yes
Collection rate | 71.11%. Shows “Not applicable” when invoice value is zero. | Yes | Yes
North-only reader | $200 only. No South values and no overall total. | Yes | Yes
Reader without access | Access is denied, or no data is returned. | Yes | Yes
Protected field | No customer email in answers, exports, or drill-through. | Yes | Yes
Unsupported detail | A monthly summary does not return payment times. | Yes | Yes
Unclear date | Asks whether March means invoice date or payment date. | Not needed | Yes
Reworded question | The same answer for paraphrases and follow-ups. | Not needed | Yes

Takeaway bar: Release only when critical answers reconcile and every access test passes.

Speaker notes: The expected values come from the fictional example, as of April 5, 2026 in UTC. Replace them with known answers for your own subject area. For Genie, keep benchmark questions separate from the examples you gave it. Otherwise you are only testing whether it can repeat them. Stop the release if anyone sees restricted data.
~~~

## Slide 24: When numbers disagree, find the layer that caused it

~~~text
Create slide 24. Use the Setup rules.
Part label: Part 7: Release and run
Audience tag: For everyone
Title: When numbers disagree, find the layer that caused it
Subtitle: Fix the cause where it lives. A patch in one tool leaves the others wrong.

Layout and content:
Top: four Light green cards in a row (each 2.8 x 1.5, y 2.05) with Green number circles, 17 pt bold Deep green headings, 14 pt text:
1 Capture: The question, reader, filters, cutoff, and expected result.
2 Compare: Use the same reader, filters, and freshness in each tool.
3 Locate: Use the table below to find the layer.
4 Fix and test: Fix the layer at fault. Add a test for it.
Below: one full-width table, 15 pt (y 3.8). No takeaway bar.

Table (column widths 3.1 / 5.0 / 4.0 in):
What you see | Where to look | Who acts
Only a report is wrong | Report filters, refresh time, and local measures | BI team
Only Genie is wrong | Genie’s SQL, examples, and instructions | Genie author
Every tool is wrong | Published model totals, then the source | Model owner, then data engineers
The definition changed | Lineage, affected reports, and Genie benchmarks | Metric owner, then each team retests

Speaker notes: Capture the details before you change anything. The pattern of failure usually points to the layer. If one tool is wrong, look at that tool. If every tool is wrong, look at the model or the source. For a breaking KPI change, run both versions in parallel and confirm that everyone has moved before you retire the old one.
~~~

## Slide 25: Release checklist

~~~text
Create slide 25. Use the Setup rules.
Part label: Part 7: Release and run
Audience tag: For everyone
Title: Release checklist
Subtitle: Work left to right. Skip the last column if you do not use Genie.

Layout and content:
Five equal columns (each 2.29 in wide, y 2.05 to 6.0). Each has a solid colour header with a name (18 pt bold white) and an owner (13 pt white), then a tint body in the same colour with four items. Each item has an empty checkbox square outlined in that colour and 14 pt Ink text.
1 Green: Model (Data engineers): Existing views reused; Grain and key written down; Joins and totals reconciled; Refresh and cutoff documented
2 Green: KPI (Metric owner): Contract approved; Defined once, in one place; Rates divide totals; Limits stated
3 Green: Access (Governance): Granted to groups; Row and column rules set at source; Tested as each reader; Stored copies approved
4 Blue: BI (BI and reporting): Uses approved measure; Correct permission mode; Matches known answers; Exports and drill-through tested
5 Purple: Genie (Genie authors): One topic, few sources; Verified examples added; Asks when unclear; Benchmarks pass
Bottom: a full-width Light green panel (y 6.2, 0.68 high), 15 pt: "Keep the evidence: version, cutoff, expected and actual results, readers tested, approver, and rollback owner." ("Keep the evidence:" in bold).

Speaker notes: This is the slide to keep open during a release. Save enough evidence for someone else to repeat the checks. Include the support contact. Do not record passwords or secrets in it. Retest after any change to the source, KPI, access, refresh, or agent. Add your own responsibility matrix after this slide.
~~~

## Slide 26: References

~~~text
Create slide 26. Use the Setup rules.
Part label: Appendix
Audience tag: Reference
Title: References
Subtitle: Confirm feature availability on your platform before you plan around it.

Layout and content:
Three equal cards (each 3.85 x 3.3 in, y 2.1), tinted Green, Blue and Purple. Heading 18 pt bold in the card's colour, then 15 pt underlined Green links:
Metric views and access:
- Star schema guidance for Power BI: https://learn.microsoft.com/power-bi/guidance/star-schema
- Unity Catalog metric views: https://docs.databricks.com/aws/en/uc-semantics/metric-views/
- Create a metric view: https://docs.databricks.com/aws/en/uc-semantics/metric-views/create
- Row filters and column masks: https://docs.databricks.com/aws/en/data-governance/unity-catalog/filters-and-masks/
BI tools:
- Metric views in external BI tools: https://docs.databricks.com/aws/en/uc-semantics/metric-views/bi-tools
- Connect metric views to Power BI: https://docs.databricks.com/aws/en/partners/bi/power-bi/publish-metric-views
- Publish to Power BI announcement: https://www.databricks.com/blog/unity-catalog-metric-views-now-power-bi-one-unified-governed-semantic-layer-all-your-reporting
- Dashboard and Genie access: https://docs.databricks.com/aws/en/dashboards/admin/
Genie:
- Set up a Genie Agent: https://docs.databricks.com/aws/en/genie-agents/set-up
- Curate an effective Genie Agent: https://docs.databricks.com/aws/en/genie-agents/best-practices
- Tune Genie Agent quality: https://docs.databricks.com/aws/en/genie-agents/tune-quality
- Test and monitor a Genie Agent: https://docs.databricks.com/aws/en/genie-agents/monitor
- Genie Agents with dashboards: https://docs.databricks.com/aws/en/dashboards/genie-spaces

Takeaway bar: Product details checked December 29, 2026. All data in this guide is fictional.
~~~

Then add the notes:

~~~text
Add these speaker notes to slide 26, word for word.

Product details were checked against the public documentation on December 29, 2026. Databricks publishes separate documentation for AWS, Azure, and Google Cloud, so use the version for your platform. Feature availability and limits change often. Recheck Publish to Power BI and the Genie limits before each new release.
~~~

## Final check

~~~text
Check the whole deck against the Setup rules.
1. There are 26 slides in the order I gave them.
2. Every title is in the same place, 29 pt bold Deep green, on one line. The cover is the only exception.
3. No text is cut off, overlapping or outside its shape.
4. Every number, table cell and SQL line matches what I gave you. Check these: 71.11%, 40.00%, $450, $800, $320, $350, 66.67%, 80.00%, 73.33%.
5. Every slide has its speaker notes.
Fix what is wrong, then list what you changed and anything you could not do.
~~~

Prefer to read it as a document? See [the guide text](guide-text.md).
