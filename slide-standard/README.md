# Slide standard for Copilot in PowerPoint

Version 1.0, December 2026

One setup prompt and 12 fill-in slide types, so every deck has the same fonts, colours and layouts whoever makes it. **Setup stays the same for everyone. Authors change only the text in [brackets].**

## How to use it

1. Open your company template, or a blank widescreen deck, and open Copilot.
2. Send the **Setup** prompt once. Fill in the deck, team and audience names first.
3. Not sure of the structure? Send the **Plan** prompt and agree the slide list.
4. For each slide, copy the matching **slide type**, fill in the brackets and send it in the same chat.
5. Send the **Final check** prompt before you share the deck.

If Copilot starts to drift in a long deck, or you open a new chat, send Setup again.

## Setup

Do not edit the rules below. Only fill in the deck, team, label and audience tags.

~~~text
SETUP. Slide standard v1.0. Apply these rules to every slide in this deck. Do not create a slide until I send its content.

Deck: [deck title]. Team: [team name]. Label: [classification, such as Internal].
Audience tags: Green "[Everyone]", Blue "[group 2]", Purple "[group 3]", Grey "Reference".

Size 13.33 x 7.5 in, white background, Arial only. Flat design: no photos, icons, gradients, shadows or animations. If a company template is open, keep its logo and master, and put the audience tag left of the logo.

Colours: Deep green #123D2A, Green #1F7A3D, Light green #EEF4EE, Blue #1B6C8C, Purple #6A3D9A, Red #B3372B, Grey #55635B, Ink #1B2420. Red means wrong or at risk only. Tint = 8% strength.

Frame on every slide except covers and dividers (x, y in inches):
- Section label: 0.6, 0.36, 13 pt bold Grey
- Audience tag: 10.83, 0.35, size 1.9 x 0.32, rounded pill, 12 pt bold white
- Title: 0.6, 0.72, 29 pt bold Deep green, one line
- Subtitle: 0.6, 1.38, 16 pt Grey, one line
- Content: y 2.05 to 6.3, side margins 0.6
- Takeaway bar: 0.6, 6.5, size 12.13 x 0.42, Light green, 15 pt bold in the audience colour
- Footer: label and team left, slide number right, 10 pt Grey

Tables: editable, Deep green header, bold white text, rows alternate white and Light green, first column bold.
Cards: rounded, no outline. Number circles: 0.42 in, white bold number.
Code: Deep green panel, white Courier New.
Body text 15 pt Ink, never below 14 pt.

Use my words exactly. Do not add, cut or invent anything. If [brackets] are left in my text, ask me first. If text will not fit, tell me which line to shorten. Add my speaker notes.
~~~

## Plan

Optional. Turns rough notes into a slide list using the types below.

~~~text
Plan a PowerPoint deck. Do not create any slides yet.

Topic: [topic]
Audience: [who will read or hear it]
Goal: [what they should know, decide or do afterwards]
Length: [number] slides
My notes: [paste notes, or reference a file with /]

Use only these slide types: Cover, Section divider, Numbered points, Comparison, Table, Four cards, Three columns, Flow diagram, Process, Chart, Code, Checklist.

Reply with a table: slide number, slide type, title, main point, and what information you still need from me.
Rules: one message per slide. Start with the problem or the answer, not background. Titles state the point, max 50 characters. Do not use the same slide type more than twice in a row. Use only facts from my notes, and list anything missing instead of guessing.
~~~

## Pick a slide type

| Slide type | Use it for |
| --- | --- |
| [Cover](#cover) | The first slide |
| [Section divider](#section-divider) | The start of each part in a long deck |
| [Numbered points](#numbered-points) | Agenda, rules, steps, or next actions |
| [Comparison](#comparison) | Two options, right and wrong, or before and after |
| [Table](#table) | Facts to look up or compare on the same points |
| [Four cards](#four-cards) | Three or four ideas of equal weight |
| [Three columns](#three-columns) | Three parts of one topic, or grouped links |
| [Flow diagram](#flow-diagram) | How something connects inputs to outputs |
| [Process](#process) | Stages in order, with what happens or who owns each |
| [Chart](#chart) | Trends, sizes, or shares, using real numbers |
| [Code](#code) | SQL, DAX, or settings with an explanation |
| [Checklist](#checklist) | Checks before a release, grouped by owner |

The character limits are there so the text fits. Delete rows you do not need, and add rows up to the limit shown.

### Cover

The first slide.

~~~text
Create slide 1. Slide type: Cover. Full Deep green background, white text, left aligned. No frame, tag or footer.
Title (x 0.8, y 1.75, 48 pt bold, up to two lines): [deck title, max 60 characters]
Subtitle (x 0.8, y 3.65, 19 pt, 9 in wide): [what the deck covers and who it is for, max 140 characters]
Bottom left (x 0.8, y 6.3, 14 pt): [team name], [month year]
Speaker notes: [2 to 5 sentences to say out loud]
~~~

### Section divider

The start of each part in a long deck.

~~~text
Create slide [number]. Slide type: Section divider. Full Light green background. No section label, tag or takeaway bar. Keep the footer.
Number (x 0.8, y 2.2, 66 pt bold Green): [section number]
Section title (x 0.8, y 3.4, 36 pt bold Deep green, one line): [section name, max 38 characters]
Line under it (x 0.8, y 4.3, 19 pt Grey): [the question this section answers, max 90 characters]
Speaker notes: [1 or 2 sentences to introduce the section]
~~~

### Numbered points

Agenda, rules, steps, or next actions.

~~~text
Create slide [number]. Use the Setup rules. Slide type: Numbered points.
Section label: [section name]
Audience tag: [Everyone, or another group from Setup]
Title: [the main point as a sentence, max 50 characters]
Subtitle: [one line of context, max 95 characters]

Layout: up to 6 rows from y 2.05, 0.7 in apart. Each row: Green number circle (x 0.6), heading 18 pt bold Deep green (x 1.2, 3.7 in wide), text 15 pt (x 5.1, 7.6 in wide).
Content (heading max 28 characters, text max 130):
1 [heading]: [text]
2 [heading]: [text]
3 [heading]: [text]
4 [heading]: [text]

Takeaway bar: [the one thing to remember, max 90 characters, or "none"]
Speaker notes: [2 to 5 sentences to say out loud]
~~~

### Comparison

Two options, right and wrong, or before and after.

~~~text
Create slide [number]. Use the Setup rules. Slide type: Comparison.
Section label: [section name]
Audience tag: [Everyone, or another group from Setup]
Title: [the main point as a sentence, max 50 characters]
Subtitle: [one line of context, max 95 characters]

Layout: two equal cards, each 5.93 x 4.1 in, at y 2.1, x 0.6 and x 6.8. Tint each card in its colour. Inside each: heading 20 pt bold in the card colour, big number 60 pt bold in the card colour, key sentence 18 pt bold Ink, detail 16 pt Ink. Leave out the number if I do not give one.
Left card, colour [Green, Blue, Purple or Red]:
Heading: [max 35 characters]
Number: [max 7 characters, or "none"]
Key sentence: [max 75 characters]
Detail: [max 150 characters]
Right card, colour [Green, Blue, Purple or Red]:
Heading: [max 35 characters]
Number: [max 7 characters, or "none"]
Key sentence: [max 75 characters]
Detail: [max 150 characters]

Takeaway bar: [the one thing to remember, max 90 characters, or "none"]
Speaker notes: [2 to 5 sentences to say out loud]
~~~

### Table

Facts to look up or compare on the same points.

~~~text
Create slide [number]. Use the Setup rules. Slide type: Table.
Section label: [section name]
Audience tag: [Everyone, or another group from Setup]
Title: [the main point as a sentence, max 50 characters]
Subtitle: [one line of context, max 95 characters]

Layout: one full-width table, 12.13 in wide, at y 2.05. 15 pt text. Up to 4 columns and 6 rows. Right-align number columns. Make the first column about a quarter of the width.
Content (max 45 characters in each cell, columns separated by |):
[column 1] | [column 2] | [column 3]
[row 1] | [text] | [text]
[row 2] | [text] | [text]
[row 3] | [text] | [text]

Takeaway bar: [the one thing to remember, max 90 characters, or "none"]
Speaker notes: [2 to 5 sentences to say out loud]
~~~

### Four cards

Three or four ideas of equal weight.

~~~text
Create slide [number]. Use the Setup rules. Slide type: Four cards.
Section label: [section name]
Audience tag: [Everyone, or another group from Setup]
Title: [the main point as a sentence, max 50 characters]
Subtitle: [one line of context, max 95 characters]

Layout: a 2 x 2 grid of Light green cards, each 5.93 x 1.95 in, at x 0.6 and 6.8, y 2.1 and 4.25. Each card: Green number circle, heading 18 pt bold Deep green beside it, text 15 pt below the heading.
Content (heading max 35 characters, text max 150):
1 [heading]: [text]
2 [heading]: [text]
3 [heading]: [text]
4 [heading]: [text]

Takeaway bar: [the one thing to remember, max 90 characters, or "none"]
Speaker notes: [2 to 5 sentences to say out loud]
~~~

### Three columns

Three parts of one topic, or grouped links.

~~~text
Create slide [number]. Use the Setup rules. Slide type: Three columns.
Section label: [section name]
Audience tag: [Everyone, or another group from Setup]
Title: [the main point as a sentence, max 50 characters]
Subtitle: [one line of context, max 95 characters]

Layout: three equal Light green cards, each 3.85 x 4.1 in, at y 2.1, x 0.6, 4.74 and 8.88. Each card: name 18 pt bold Green, question or key line 16 pt bold Ink, text 15 pt Ink.
Content (name max 20 characters, key line max 45, text max 200):
1 [name] | [key line] | [text]
2 [name] | [key line] | [text]
3 [name] | [key line] | [text]

Takeaway bar: [the one thing to remember, max 90 characters, or "none"]
Speaker notes: [2 to 5 sentences to say out loud]
~~~

### Flow diagram

How something connects inputs to outputs.

~~~text
Create slide [number]. Use the Setup rules. Slide type: Flow diagram.
Section label: [section name]
Audience tag: [Everyone, or another group from Setup]
Title: [the main point as a sentence, max 50 characters]
Subtitle: [one line of context, max 95 characters]

Layout: left to right, three zones with a Grey block arrow between them. Use shapes, not an image.
Left zone (x 0.6, 2.5 in wide): heading 18 pt bold, then up to 3 stacked Light green cards with a bold name and a Grey line.
Centre zone (x 3.9, y 2.1, 5.55 x 4.15): Deep green panel, heading 20 pt bold white, 2 x 2 grid of white cards with a 16 pt bold Green name and 15 pt text.
Right zone (x 10.23, 2.5 in wide): heading 18 pt bold, then up to 4 stacked Light green boxes with 15 pt bold centred text.
Content (card names max 18 characters, card text max 45, right boxes max 20):
Left heading: [name]
Left cards: [name]: [text]; [name]: [text]
Centre heading: [name]
Centre cards: [name]: [text]; [name]: [text]; [name]: [text]; [name]: [text]
Right heading: [name]
Right boxes: [name]; [name]; [name]; [name]

Takeaway bar: [the one thing to remember, max 90 characters, or "none"]
Speaker notes: [2 to 5 sentences to say out loud]
~~~

### Process

Stages in order, with what happens or who owns each.

~~~text
Create slide [number]. Use the Setup rules. Slide type: Process.
Section label: [section name]
Audience tag: [Everyone, or another group from Setup]
Title: [the main point as a sentence, max 50 characters]
Subtitle: [one line of context, max 95 characters]

Layout: four boxes in a row, each 2.8 x 1.95 in, at y 2.1, joined by small Grey arrows. Boxes are Light green. The final stage is solid Green with white text. Stage name 18 pt bold, text 14 pt. Below the row: heading 19 pt bold Deep green at y 4.35, then four columns under the boxes, each with a Green number circle, a 17 pt bold heading and 15 pt text.
Stages (name max 18 characters, text max 80):
1 [name]: [text]
2 [name]: [text]
3 [name]: [text]
4 [name]: [text]
Lower heading: [max 50 characters]
Lower columns (heading max 15 characters, text max 65):
1 [heading]: [text]
2 [heading]: [text]
3 [heading]: [text]
4 [heading]: [text]

Takeaway bar: [the one thing to remember, max 90 characters, or "none"]
Speaker notes: [2 to 5 sentences to say out loud]
~~~

### Chart

Trends, sizes, or shares, using real numbers.

~~~text
Create slide [number]. Use the Setup rules. Slide type: Chart.
Section label: [section name]
Audience tag: [Everyone, or another group from Setup]
Title: [the main point as a sentence, max 50 characters]
Subtitle: [one line of context, max 95 characters]

Layout: an editable PowerPoint chart on the left (x 0.6, y 2.05, 7.6 x 4.0). On the right a tint panel in the audience colour (x 8.5, y 2.05, 4.23 x 4.0) with a heading 18 pt bold and up to 3 points at 15 pt. Source line under the chart at y 6.1, 12 pt Grey.
Chart rules: [bar, column or line] chart. Highlight the main series in Green and the rest in Grey. Bars start at zero. Label values directly, with light gridlines and no 3D. Use a legend only for two or more series.
Data (use these numbers only):
[category] | [series 1] | [series 2]
[row] | [number] | [number]
[row] | [number] | [number]
Unit: [$, %, count]
Panel heading: [what the chart shows, max 50 characters]
Points: [max 80 characters]; [max 80 characters]; [max 80 characters]
Source: [system or report, and date]

Takeaway bar: [the one thing to remember, max 90 characters, or "none"]
Speaker notes: [2 to 5 sentences to say out loud]
~~~

### Code

SQL, DAX, or settings with an explanation.

~~~text
Create slide [number]. Use the Setup rules. Slide type: Code.
Section label: [section name]
Audience tag: [Everyone, or another group from Setup]
Title: [the main point as a sentence, max 50 characters]
Subtitle: [one line of context, max 95 characters]

Layout: code panel on the left (x 0.6, y 2.05, 6.95 x 4.25), 13 pt, up to 18 lines, keywords bold, comments in italics. On the right (x 7.95) up to 4 rows, each with a Green number circle, a 17 pt bold Deep green heading and 15 pt text.
Keep every character, line break and indent of the code. Code lines max 60 characters.
Code:
[paste code here]
Notes on the right (heading max 25 characters, text max 95):
1 [heading]: [text]
2 [heading]: [text]
3 [heading]: [text]

Takeaway bar: [the one thing to remember, max 90 characters, or "none"]
Speaker notes: [2 to 5 sentences to say out loud]
~~~

### Checklist

Checks before a release, grouped by owner.

~~~text
Create slide [number]. Use the Setup rules. Slide type: Checklist.
Section label: [section name]
Audience tag: [Everyone, or another group from Setup]
Title: [the main point as a sentence, max 50 characters]
Subtitle: [one line of context, max 95 characters]

Layout: up to 5 equal columns from y 2.05 to 6.0, each 2.29 in wide, 0.17 in apart. Each column: solid colour header with a name 18 pt bold white and an owner 13 pt white, then a tint body in the same colour. Each item has an empty checkbox square and 14 pt text.
Content (name max 12 characters, owner max 20, item max 35, up to 4 items):
1 [colour] | [name] | [owner] | [item]; [item]; [item]; [item]
2 [colour] | [name] | [owner] | [item]; [item]; [item]; [item]
3 [colour] | [name] | [owner] | [item]; [item]; [item]; [item]

Takeaway bar: [the one thing to remember, max 90 characters, or "none"]
Speaker notes: [2 to 5 sentences to say out loud]
~~~

## Final check

~~~text
Check every slide in this deck against the Setup rules and fix what is wrong.

1. Titles: same position, 29 pt bold Deep green, one line, stating a point.
2. Section label, audience tag, footer and slide number are on every slide except covers. Dividers need only the footer.
3. Fonts are Arial, or Courier New for code. No text is below 14 pt except tags, labels, sources, owner lines and footers.
4. Colours come only from the Setup list. Red is used only for wrong or at risk.
5. Nothing is cut off, overlapping or outside its shape.
6. Tables and charts are editable, not pictures.
7. No [brackets] or sample text are left.
8. Every slide has speaker notes.

Do not change any wording or numbers. Then list what you fixed, what you could not fix, and any slide with more than one main message.
~~~

## Restyle an existing deck

Send Setup first, then this. Work in batches of about 10 slides.

~~~text
Restyle this deck to match the Setup rules. Work on slides [first] to [last] only.

Keep every word, number, table, link and speaker note. Change only layout, fonts, colours, sizes and positions.
For each slide, choose the closest slide type: Cover, Section divider, Numbered points, Comparison, Table, Four cards, Three columns, Flow diagram, Process, Chart, Code or Checklist.
Replace pictures of tables or charts with editable ones only if you can read every value. Otherwise leave them and tell me.
If a slide has too much text for its type, do not cut it. Suggest how to split it and wait for my answer.

When you finish, list each slide, the type you used, and anything you could not do.
~~~

## Make it permanent with a team template

Prompts get close, but a template keeps every deck the same. Do this once:

1. **Build a sample deck.** Send Setup, then create one slide of each type with realistic sample text. Microsoft says Copilot relies most on a template's sample slides.
2. **Fix it by hand** until the team approves every slide. Use real text placeholders instead of loose text boxes, and set the fonts and colours in the Slide Master.
3. **Add the rules to the notes** with the prompt below. With a Brand Kit template, Copilot reads each slide's notes when it builds a deck.
4. **Save it** as a PowerPoint template (.potx) in your shared team folder.
5. **Ask your Brand Kit owner to add it.** Authors can then choose it in Copilot under **+**, then **Select brand**. The owner can also turn on strict brand adherence.

Without a Brand Kit, the template is still worth having. Open it first, then use the prompts on this page.

~~~text
Add these instructions to the speaker notes of each sample slide, replacing what is there.

Every slide: Do not change the logo, colours, fonts or positions on this slide. Use the presenter's words exactly. If text will not fit, ask which line to shorten.

Then add one more line by type:
Cover: Always use this as the first slide.
Section divider: Use only at the start of a section.
Numbered points: Use for agendas, rules, steps and next actions. Max 6 rows.
Comparison: Use for exactly two options. Red only for wrong or at risk.
Table: Use for facts people look up. Max 4 columns and 6 rows.
Four cards: Use for three or four ideas of equal weight.
Three columns: Use for three parts of one topic, or grouped links.
Flow diagram: Use to show how inputs become outputs.
Process: Use for four stages in order.
Chart: Use an editable chart with real numbers. Bars start at zero. No pie or 3D charts.
Code: Keep every character and line break.
Checklist: Use near the end, grouped by owner.
~~~

Microsoft guidance: [Keep your presentation on-brand with Copilot](https://support.microsoft.com/en-US/PowerPoint/copilot/keep-your-presentation-on-brand-with-copilot) and [Manage template settings in your Brand Kit](https://support.microsoft.com/en-gb/powerpoint/copilot/manage-brand-kit-template-settings-in-powerpoint).

## Keep it consistent

- **One owner** approves changes to Setup. Everyone else uses it as it is.
- **One copy.** Link to this page instead of saving your own version.
- **Raise the version number** when a rule changes, and note what changed here.
- **Using official brand colours?** Replace the colour codes in Setup once, for everyone.
- **Before you paste content into Copilot,** follow your organisation's rules for the data in it.

| Version | Date | Change |
| --- | --- | --- |
| 1.0 | December 2026 | First version |
