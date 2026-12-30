# Self-publishing guide for Power BI: Copilot prompts

Builds a 23-slide deck that takes a report from desktop to production in eight steps, with a colour for each role.

These prompts create a brand new PowerPoint. You do not need the old deck open.

## Faster: all slides from one prompt

1. Copy this whole page into a blank Word document and save it to OneDrive.
2. Open a blank PowerPoint and Copilot. Type / and pick that Word file.
3. Send this prompt with it:

~~~text
Create a brand new presentation in this blank file from the attached document. Do not use or edit any other presentation.
Build all 23 slides, one for each "Slide" section, in the same order. Do not merge, skip, add or summarise slides.
Follow "Setup, part 1" on every slide and "Setup, part 2" on slides 8 to 20. Ignore the lines in the document that tell you to wait or to add one slide at a time.
Use the text word for word and include the speaker notes. Do not put the instructions themselves on the slides.
~~~

4. Compare the result with the preview. Fix a slide by opening it and sending: "Rebuild this slide only, using this:" followed by its block from this page. Leave out the first line of the block.

If most slides come out wrong, start again in a new blank file and send the blocks one at a time.

## One slide at a time

1. In PowerPoint, select File, New, Blank Presentation. Save it with a new name.
2. Open Copilot in that blank file and start a new chat.
3. Send Setup part 1, then Setup part 2.
4. Send the slide blocks in order, one at a time, in the same chat. Each one adds one new slide at the end.

Each block has a copy button in its top right corner.

**Get slide 8 right first.** Slides 8 to 20 all copy its layout. Fix it before you send slide 9. If Copilot changes the layout later, right-click slide 8, choose Duplicate Slide, and ask Copilot to replace the text with the next block.

Words in [brackets] are yours to fill in. The reports and names in the examples are made up.

## Setup, part 1

Send both setup parts before slide 1.

~~~text
SETUP, PART 1. We are building a brand new presentation from scratch, in this blank file. Do not use, open or edit any other presentation. I will send one slide at a time.
Apply these rules to every slide. Do not create anything yet. Wait for my next message.

Size: 16:9 widescreen, 13.33 x 7.5 in. White background. Font: Arial only. Flat design: no photos, icons, stock art, gradients, shadows or animations.

Colours:
Deep green #123D2A, Green #1F7A3D, Light green #EEF4EE, Blue #1B6C8C, Purple #6A3D9A, Amber #8A5A00, Grey #55635B, Ink #1B2420

Role colours, used the same way on every slide:
Report developer = Blue, Report publisher = Green, Business user = Purple, Report consumer = Amber, For everyone = Grey

Frame on every slide except the cover:
- Section label: top left (x 0.6, y 0.36), 13 pt bold Grey
- Role tag: top right (x 10.83, y 0.35, 1.9 x 0.32), rounded pill in the role colour, 12 pt bold white text
- Title: x 0.6, y 0.72, 29 pt bold Deep green, one line. It must not cover the role tag.
- Subtitle: x 0.6, y 1.36, 16 pt Grey, one line
- Content: from y 2.05, side margins 0.6 in
- Takeaway bar: x 0.6, y 6.5, 12.13 x 0.42 in, Light green rounded bar, 15 pt bold Deep green text
- Footer: "Publish your own Power BI reports" left and slide number right, 10 pt Grey

Cards: Light green rounded rectangles, no outline. Text in Ink.
Tables: real editable tables. Header Deep green with bold white text, rows alternate white and Light green, thin #D5DFD7 borders, first column bold.

Use my text word for word. Do not add, shorten or invent anything. Keep all text inside its shape. Keep words in [brackets] as they are. Add the speaker notes I give you.
~~~

## Setup, part 2

~~~text
SETUP, PART 2. Slides 8 to 20 all use this "Step layout". Do not create anything yet. Wait for my next message.

Everything marked "role colour" uses the colour of the role tag on that slide.

1. Progress bar at y 1.92: eight rounded boxes in one row, x 0.6 to 12.73, each 1.43 x 0.34 in, 12 pt centred text:
1 Build | 2 Upload | 3 Download | 4 Staging | 5 Test | 6 Approve | 7 Production | 8 View
The current step has the role colour with bold white text. The others are Light green with Grey text.

2. Left side, "Clicks" (x 0.6 to 6.75, y 2.5 to 5.45): numbered steps, one under the other, evenly spaced. Each has a 0.4 in circle in the role colour with a white bold number, then 16 pt text. Words between ** ** are bold. Do not show the ** signs.

3. Right side, "Screen" (x 7.05, y 2.5, 5.68 x 2.95 in): a simple drawing of an app window, made of editable shapes. White rounded box with a thin #B9C7BD outline. A Deep green header bar 0.46 in high with the screen name, 14 pt bold white, and three small light dots at its right end. Below it, one row per line I give you:
- A row is a white box with a thin outline: bold text on the left, normal text in the middle, 14 pt.
- "highlight" row: Light green fill, 2 pt outline in the role colour.
- "greyed" row: Grey text, not bold.
- "button" row: a button in the role colour, 2.15 in wide, right-aligned, bold white text.
- "circle 2" means: put a small 0.34 in number circle with a 2 at the right end of the row, or just left of a button.

4. Two Light green cards at y 5.62, 0.7 in high: "Where" (x 0.6, 4.5 wide) and "It worked when" (x 5.3, 7.43 wide). Heading 13 pt bold in the role colour, text 14 pt below it.

5. Takeaway bar as in part 1.
~~~

## Slide 1: Cover

~~~text
Create slide 1, the cover, on the blank first slide of this new deck. Use the Setup rules.
Full Deep green background. No frame, tag or footer.

Left side: title at x 0.8, 46 pt bold white, two lines: "Publish your own Power BI reports". Under it, 19 pt white: "A step-by-step guide from your desktop to production". Bottom left, 14 pt white: "Power BI Center of Excellence".

Right side: four white rounded cards stacked from top to bottom (x 7.6, 4.93 x 1.14 in, first at y 1.0, then every 1.42 in), with a small white down arrow between them. Each card has a 0.74 in Green circle on the left with bold white text, then a 20 pt bold Deep green heading and 14 pt Grey text below it:
1 | Build | Create the report in the VDI
2–3 | Store | Keep the template in GitHub
4–6 | Check | Publish, test, and approve in staging
7–8 | Go live | Deploy to production and view

Speaker notes: This guide shows how a team publishes its own Power BI reports. It follows one report from the developer’s desktop to production, in eight steps. Each step says who does it, where, what to click, and how to know it worked.
~~~

## Slide 2: One path from your desktop to production

~~~text
Add a new slide at the end of this deck. It is slide 2. Do not change the other slides. Use the Setup rules.
Section label: Start here
Role tag: For everyone (Grey)
Title: One path from your desktop to production
Subtitle: Every report follows the same eight steps, so each one is stored, tested, and approved.

Layout: four Light green cards in a row (y 2.05, 2.68 x 2.75 in) with Grey arrows between them. Each has a Green header bar 0.55 in high, 18 pt bold white centred. Below: the place, 16 pt bold Deep green; the steps, 14 pt bold Green; the text, 15 pt.
Header | Place | Steps | Text
Build | VDI | Step 1 | The developer builds the report and saves a template.
Store | GitHub | Steps 2 and 3 | The developer uploads the template. The publisher downloads it.
Check | Staging | Steps 4 to 6 | The publisher publishes. The developer tests. The business approves.
Go live | Production | Steps 7 and 8 | The publisher deploys the approved report. Readers open it.

Under them at y 5.02, heading "What this gives you", 18 pt bold Deep green. At y 5.45, three white cards with a thin outline (3.91 x 0.82 in), bold heading and one line, 15 pt:
History | Every version is kept in GitHub.
Quality | No untested report reaches readers.
Ownership | Each step has one clear owner.

Takeaway bar: Nothing goes to production without a test and a business approval.

Speaker notes: Every report follows the same path. The developer builds it in the VDI and stores a template in GitHub. The publisher takes the template from GitHub and publishes it to staging, where the developer tests it and the business user approves it. Only then does the publisher deploy it to production. You can use the same process in your own team.
~~~

## Slide 3: Find your role, then follow your steps

~~~text
Add a new slide at the end of this deck. It is slide 3. Do not change the other slides. Use the Setup rules.
Section label: Start here
Role tag: For everyone (Grey)
Title: Find your role, then follow your steps
Subtitle: You only need the steps marked with your colour.

Layout: four Light green cards in a row (y 2.05, 2.88 x 4.2 in). Each has a header bar 0.62 in high in its role colour, role name 18 pt bold white centred. Below, three small headings, 14 pt bold in the role colour, lined up across all cards: "Your job" with 15 pt text, "Your steps" with 0.52 in number circles in the role colour, "Go to slides" with 15 pt text.
Role | Your job | Your steps | Go to slides
Report developer | Build the report, upload the template, and test the report in staging. | 1, 2, 5 | 8, 9, and 15
Report publisher | Take the template from GitHub, publish it to staging, and deploy it to production. | 3, 4, 7 | 10 to 14, and 17 to 19
Business user | Check that the report meets the need, and approve it for production. | 6 | 16
Report consumer | Open and use the report in production. | 8 | 20

Takeaway bar: The colour tag at the top right of every slide shows whose step it is.

Speaker notes: Find your role on this slide, then go to the slides listed at the bottom of your card. The colour of your card is also the colour of the tag at the top right of each of your slides. One person can hold more than one role, but it is good practice that the person who approves a report is not the person who built it.
~~~

## Slide 4: The whole process on one page

~~~text
Add a new slide at the end of this deck. It is slide 4. Do not change the other slides. Use the Setup rules.
Section label: Start here
Role tag: For everyone (Grey)
Title: The whole process on one page
Subtitle: Read from left to right. Each row is a role, and each column shows where the work happens.

Layout: a swimlane diagram made of editable shapes.
Four rows from y 2.5, each a Light green band 12.13 x 0.91 in, 0.04 in apart. At the left of each row, a box 1.78 in wide in the role colour, role name 15 pt bold white: Report developer, Report publisher, Business user, Report consumer.

To the right of the names, eight equal columns, one for each step (x 2.55 to 12.73). Above them at y 2.0, four Deep green header boxes 0.38 in high, 14 pt bold white: "VDI" over columns 1 and 2, "Desktop" over column 3, "Staging workspace" over columns 4 to 6, "Production workspace" over columns 7 and 8.

One white box per step, outlined in the colour of its row, 1.03 x 0.75 in, centred text: the number 15 pt bold in the role colour, then the name 12 pt.
Column | Row | Name
1 | Report developer | Build report
2 | Report developer | Upload template
3 | Report publisher | Download template
4 | Report publisher | Publish to staging
5 | Report developer | Test report
6 | Business user | Approve report
7 | Report publisher | Deploy to production
8 | Report consumer | View report

Join the steps from 1 to 8 with Grey elbow connectors that end in an arrow. No line may cross a box.

Takeaway bar: Problem found in step 5 or 6? Go back to step 1 and follow the same path again.
~~~

Then add the notes:

~~~text
Add these speaker notes to slide 4, word for word.

This is the whole process. The developer owns steps 1, 2, and 5. The publisher owns steps 3, 4, and 7. The business user owns step 6, the approval. Consumers only see step 8. If a test or a review finds a problem, the work goes back to step 1 and follows the same path again.
~~~

## Slide 5: Have these five things ready first

~~~text
Add a new slide at the end of this deck. It is slide 5. Do not change the other slides. Use the Setup rules.
Section label: Before you start
Role tag: For everyone (Grey)
Title: Have these five things ready first
Subtitle: Set them up once per team. After that, every report can use them.

Layout: five Light green rows (12.13 x 0.76 in, first at y 2.05, then every 0.86 in). In each row, from left to right: a 0.46 in Green number circle, the name 17 pt bold Deep green (x 1.45), the text 15 pt (x 4.25), and the link name 14 pt bold Green (x 10.2).
1 | Software | Power BI Desktop and Git, in the VDI and on desktops | Software request
2 | Data connections | Connectivity pre-work done, with one gateway connection for staging and one for production | Connectivity steps
3 | GitHub repository | One place where the team keeps its report templates | Repository guidelines
4 | Workspaces and pipeline | Staging and production workspaces on Premium capacity, joined by a deployment pipeline | Workspace request
5 | Access groups | Groups created for each role, with the right people added | Access group request

Takeaway bar: Something missing? Use the links on the Resources slide before you start step 1.

Speaker notes: Get these five things in place before the first report. The links are on the Resources slide. The deployment pipeline is easy to forget: the publisher needs access to the pipeline itself, as well as to both workspaces.
~~~

## Slide 6: Each role gets only the access it needs

Put your real group names in place of the words in [brackets] before you send this one.

~~~text
Add a new slide at the end of this deck. It is slide 6. Do not change the other slides. Use the Setup rules.
Section label: Before you start
Role tag: For everyone (Grey)
Title: Each role gets only the access it needs
Subtitle: Add people to the group for their role. Do not give access person by person.

Layout: an editable table at y 2.05, 15 pt, columns 2.53 / 3.2 / 3.2 / 3.2 in, rows 0.72 in high. The first column is filled with the role colour, bold white text. In the other cells, the access level is bold and the group name in brackets sits on a second line, 12 pt Grey.
Role | GitHub | Staging workspace | Production workspace
Report developer | Write [GitHub write team] | Viewer [Staging QA group] | Viewer, if needed [Production viewer group]
Report publisher | Read [GitHub read team] | Contributor [Contributor group] | Contributor [Contributor group]
Business user | None | Viewer [Staging QA group] | Viewer [Production viewer group]
Report consumer | None | None | Viewer [Production viewer group]

Under the table at y 5.55, a white card with a thin Green outline (12.13 x 0.72 in), 15 pt. First sentence bold Green: "Publishers also need the pipeline." Then: "Ask the pipeline owner to add you. Workspace access alone is not enough to deploy."

Takeaway bar: The person who builds a report is not the person who publishes it.
~~~

Then add the notes:

~~~text
Add these speaker notes to slide 6, word for word.

This table shows the access for each role. Developers can write to the repository but only view the workspaces, so they cannot publish by themselves. Publishers can read the repository and are contributors in both workspaces. Business users view staging to test the report, and production to use it. Consumers only see production. Replace the names in brackets with your group names.
~~~

## Slide 7: Know which file to use, and where

~~~text
Add a new slide at the end of this deck. It is slide 7. Do not change the other slides. Use the Setup rules.
Section label: Before you start
Role tag: For everyone (Grey)
Title: Know which file to use, and where
Subtitle: The same report is saved in two file types. Each one has its own job.

Top: two Light green cards side by side (y 2.05, 5.94 x 1.75 in). Each has a coloured square on the left (1.4 x 1.25 in) with the file type, 24 pt bold white, then a heading 18 pt bold Deep green and two lines of 15 pt text.
Green .pbit | The template | Holds the design, not the imported data | Use it to share the report through GitHub
Blue .pbix | The report file | Can hold real data as well as the design | Use it to build and publish the report

At y 4.0, heading "How the file changes along the way", 18 pt bold Deep green.
At y 4.5, five coloured boxes in a row (2.04 x 0.62 in, 18 pt bold white) with Grey arrows between them. Under each box, centred: a bold 15 pt line, then a 14 pt Grey line.
Blue .pbix | Build in the VDI | Step 1
Green .pbit | Save as a template | Step 1
Green .pbit | Store in GitHub | Steps 2 and 3
Blue .pbix | Save on desktop | Step 4
Grey Live report | Publish and deploy | Steps 4 to 8

Takeaway bar: Share the .pbit through GitHub. Keep every .pbix on your own machine.
~~~

Then add the notes:

~~~text
Add these speaker notes to slide 7, word for word.

Two file types appear in this guide. The .pbit is the template. It keeps the queries, model, and visuals without the imported data, so it is the one that goes to GitHub. The .pbix is the full report file. It can hold data, so it stays on your own machine. Power BI publishes the .pbix, not the .pbit, so the publisher opens the template and saves it as a .pbix before publishing.
~~~

## Slide 8: Build the report and save a template

~~~text
Add a new slide at the end of this deck. It is slide 8. Do not change the other slides. Use the Setup rules and the Step layout.
Section label: Step 1 of 8
Role tag and role colour: Report developer (Blue)
Title: Build the report and save a template
Subtitle: The template is the file you share. It holds the design, without the imported data.
Progress bar, current step: 1 Build

Clicks:
1. Build the report in **Power BI Desktop** in the VDI.
2. Save it as a **.pbix** file. This is your working copy.
3. Select **File**, then **Save as**.
4. Set the file type to **Power BI template (.pbit)**.
5. Save it in the VDI.

Screen name: Save as
Rows (left text | middle text | style):
File name | Sales report | normal
Power BI file | .pbix | normal, circle 2
Power BI template file | .pbit | highlight, circle 4
Save | button, circle 5

Where: Power BI Desktop, in the VDI
It worked when: You have two files: the .pbix you work in and the .pbit you share.
Takeaway bar: Never share the .pbix. It can hold real data.

Speaker notes: The developer builds the report in Power BI Desktop inside the VDI and saves it as a .pbix file. That file is only for development. Then the developer saves the same report as a .pbit template, which keeps the queries, model, and visuals without the imported data. Only the template goes to GitHub.
~~~

## Slide 9: Upload the template to GitHub

~~~text
Add a new slide at the end of this deck. It is slide 9. Do not change the other slides. Use the Setup rules and the Step layout, the same as slide 8.
Section label: Step 2 of 8
Role tag and role colour: Report developer (Blue)
Title: Upload the template to GitHub
Subtitle: GitHub keeps every version, so the team always knows which template is the latest.
Progress bar, current step: 2 Upload

Clicks:
1. Open your team’s **GitHub repository** in the VDI.
2. Select **Add file**, then **Upload files**.
3. Find the **.pbit** file in the VDI and select **Open**.
4. Write a short note about what changed.
5. Select **Commit changes**.

Screen name: GitHub: [team repository]
Rows (left text | middle text | style):
Add file | Upload files | highlight, circle 2
Sales report.pbit | Ready to upload | normal, circle 3
Commit message | Add sales report | normal, circle 4
Commit changes | button, circle 5

Where: GitHub, from the VDI
It worked when: The .pbit file appears in the repository with your note next to it.
Takeaway bar: Upload the .pbit only. A .pbix does not belong in the repository.

Speaker notes: Open the repository from the VDI, choose Add file and Upload files, pick the template, and commit it. Teams can set up separate repositories for each need, such as development, test, and production. Once the template is in, let the publisher know it is ready.
~~~

## Slide 10: Download the template from GitHub

~~~text
Add a new slide at the end of this deck. It is slide 10. Do not change the other slides. Use the Setup rules and the Step layout, the same as slide 8.
Section label: Step 3 of 8
Role tag and role colour: Report publisher (Green)
Title: Download the template from GitHub
Subtitle: From here the publisher takes over, working on their own desktop instead of the VDI.
Progress bar, current step: 3 Download

Clicks:
1. Open the **GitHub repository** on your desktop.
2. Go to the folder and select the **.pbit** file.
3. Select the **Download** button.
4. Find the file in your **Downloads** folder.

Screen name: GitHub: [team repository]
Rows (left text | middle text | style):
Finance report.pbit | Last month | greyed
Sales report.pbit | Today | highlight, circle 2
Download | button, circle 3

Where: GitHub, from your desktop
It worked when: The .pbit file is in your Downloads folder.
Takeaway bar: Always download the latest version. Do not reuse an old copy.

Speaker notes: The publisher opens the same repository on the local desktop, selects the template, and downloads it. Check the date and the commit note so that you publish the latest version.
~~~

## Slide 11: Open the template and save it as a .pbix

~~~text
Add a new slide at the end of this deck. It is slide 11. Do not change the other slides. Use the Setup rules and the Step layout, the same as slide 8.
Section label: Step 4 of 8, part 1 of 4
Role tag and role colour: Report publisher (Green)
Title: Open the template and save it as a .pbix
Subtitle: Power BI does not accept a .pbit for publishing, so turn it into a .pbix first.
Progress bar, current step: 4 Staging

Clicks:
1. In Power BI Desktop, select **Open**, then **Browse this device**. Choose the **.pbit**.
2. Sign in to the data source if asked. Wait for the data to load.
3. Select **File**, then **Save as**.
4. Set the file type to **Power BI file (.pbix)**.
5. Keep the same name and select **Save**.

Screen name: Save as
Rows (left text | middle text | style):
File name | Sales report | normal, circle 5
Power BI file | .pbix | highlight, circle 4
Power BI template file | .pbit cannot be published | greyed
Save | button, circle 5

Where: Power BI Desktop, on your desktop
It worked when: The title bar shows your report name, not “Untitled”.
Takeaway bar: Keep this .pbix on your desktop. It may now hold data, so do not share it.

Speaker notes: A template opens as a new, untitled report. Power BI does not accept the .pbit file for publishing, so save it as a .pbix on your desktop first. Use the same name as the template. The .pbix may now contain data, so do not send it to anyone or upload it to GitHub.
~~~

## Slide 12: Turn off data export before you publish

~~~text
Add a new slide at the end of this deck. It is slide 12. Do not change the other slides. Use the Setup rules and the Step layout, the same as slide 8.
Section label: Step 4 of 8, part 2 of 4
Role tag and role colour: Report publisher (Green)
Title: Turn off data export before you publish
Subtitle: This stops readers from exporting data out of the published report.
Progress bar, current step: 4 Staging

Clicks:
1. Select **File**, **Options and settings**, then **Options**.
2. Under Current file, select **Report settings**.
3. Under Export data, choose **Don’t allow end users to export any data**.
4. Select **OK**.
5. Save the .pbix again.

Screen name: Options: Report settings
Rows (left text | middle text | style):
Allow summarized data only | greyed
Allow summarized and underlying data | greyed
Don’t allow end users to export any data | highlight, circle 3
OK | button, circle 4

Where: Power BI Desktop, on your desktop
It worked when: You reopen Report settings and the option is still selected.
Takeaway bar: Do this for every report, before you publish it.

Speaker notes: The full name of the option is: Don’t allow end users to export any data from the service or Report Server. The setting belongs to this report file, so check it for each report and save the file afterwards.
~~~

## Slide 13: Publish the report to staging

~~~text
Add a new slide at the end of this deck. It is slide 13. Do not change the other slides. Use the Setup rules and the Step layout, the same as slide 8.
Section label: Step 4 of 8, part 3 of 4
Role tag and role colour: Report publisher (Green)
Title: Publish the report to staging
Subtitle: Staging is where the report is tested. Readers cannot see it yet.
Progress bar, current step: 4 Staging

Clicks:
1. On the **Home** tab, select **Publish**.
2. Select **Save** if Power BI asks you to.
3. Choose your **staging workspace**.
4. Click **Select** and wait for the success message.

Screen name: Publish to Power BI
Rows (left text | middle text | style):
My workspace | Do not use | greyed
[Team] Staging | Use this one | highlight, circle 3
[Team] Production | Do not use | greyed
Select | button, circle 4

Where: Power BI Desktop, on your desktop
It worked when: Power BI Desktop shows a success message.
Takeaway bar: Always publish to staging. Reports reach production through the pipeline.

Speaker notes: Before publishing, check two things: the file is saved as a .pbix and data export is turned off. Publish only to the staging workspace. Do not publish straight to production.
~~~

## Slide 14: Connect the staging report to its data

~~~text
Add a new slide at the end of this deck. It is slide 14. Do not change the other slides. Use the Setup rules and the Step layout, the same as slide 8.
Section label: Step 4 of 8, part 4 of 4
Role tag and role colour: Report publisher (Green)
Title: Connect the staging report to its data
Subtitle: The gateway connection tells the published report where to read its data from.
Progress bar, current step: 4 Staging

Clicks:
1. Go to **app.powerbi.com** and open the staging workspace.
2. On the **semantic model** row, select the three dots, then **Settings**.
3. Expand **Gateway and cloud connections**.
4. Choose the **staging** connection, check the database, and select **Apply**.
5. Open the report.

Screen name: [Team] Staging
Rows (left text | middle text | style):
Sales report | Report | normal, circle 5
Sales report | Semantic model  ⋯ | highlight, circle 2
Gateway connection | [staging connection] | normal, circle 4
Apply | button, circle 4

Where: app.powerbi.com, staging workspace
It worked when: The report opens and shows data without an error.
Takeaway bar: The report and its semantic model share a name. Pick the semantic model row.

Speaker notes: In the workspace, the report and the semantic model usually have the same name. Settings for the connection are on the semantic model. Choose the staging gateway connection, make sure it maps to the correct database, and apply it. Then open the report and make sure it loads.
~~~

## Slide 15: Test the report in staging

~~~text
Add a new slide at the end of this deck. It is slide 15. Do not change the other slides. Use the Setup rules and the Step layout, the same as slide 8.
Section label: Step 5 of 8
Role tag and role colour: Report developer (Blue)
Title: Test the report in staging
Subtitle: Check how the report works and how it looks before the business sees it.
Progress bar, current step: 5 Test

Clicks:
1. Go to **app.powerbi.com** and select **Workspaces**.
2. Open the **staging workspace**.
3. Select the **report** and check every page.
4. If something is wrong, fix it in the VDI and start again from **step 1**.

Screen name: What to check
Rows (left text | middle text | style):
Numbers | Match a source you trust | normal
Filters and buttons | Work on every page | normal
Look and feel | Clear and easy to read | normal
Requirements | All covered | normal

Where: app.powerbi.com, staging workspace
It worked when: Every check passes and the report is ready for the business user.
Takeaway bar: Fix problems in the VDI, not in staging. Then republish.

Speaker notes: The developer tests both the functionality and the look and feel. If changes are needed, make them in the VDI file, save a new template, upload it, and ask the publisher to republish it to staging.
~~~

## Slide 16: Review the report and approve it

Put where your team records approvals in place of [approval channel].

~~~text
Add a new slide at the end of this deck. It is slide 16. Do not change the other slides. Use the Setup rules and the Step layout, the same as slide 8.
Section label: Step 6 of 8
Role tag and role colour: Business user (Purple)
Title: Review the report and approve it
Subtitle: You know what the report should show. Your approval is what lets it go live.
Progress bar, current step: 6 Approve

Clicks:
1. Go to **app.powerbi.com** and select **Workspaces**.
2. Open the **staging workspace**.
3. Select the **report** and use it as you would in your work.
4. Record your decision in **[approval channel]**.

Screen name: Your decision
Rows (left text | middle text | style):
It meets my needs | Approve for production | highlight
Something is missing | Tell the developer | normal
A number looks wrong | Send a screenshot | normal

Where: app.powerbi.com, staging workspace
It worked when: The developer and publisher both have your answer.
Takeaway bar: No approval, no production. The publisher waits for your answer.

Speaker notes: The business user checks the functionality and the look and feel, makes sure the report meets the requirements, and approves it for production. If something needs to change, say what and on which page. The developer fixes it and the report comes back to staging for another review.
~~~

## Slide 17: Deploy the approved report to production

~~~text
Add a new slide at the end of this deck. It is slide 17. Do not change the other slides. Use the Setup rules and the Step layout, the same as slide 8.
Section label: Step 7 of 8, part 1 of 3
Role tag and role colour: Report publisher (Green)
Title: Deploy the approved report to production
Subtitle: The deployment pipeline copies the report from staging to production.
Progress bar, current step: 7 Production

Clicks:
1. In app.powerbi.com, select **Workspaces**, then **Deployment pipelines**.
2. Open **your team’s pipeline** and go to the staging stage.
3. Select only the **approved report**, then **Select related** to add its semantic model.
4. Select **Deploy** and confirm.

Screen name: [Team pipeline]: staging
Rows (left text | middle text | style):
Sales report | Approved | highlight, circle 3
Its semantic model | Select related | highlight, circle 3
Finance report | Still in testing | greyed
Deploy | button, circle 4

Where: app.powerbi.com, deployment pipeline
It worked when: The report and its semantic model appear in the production workspace.
Takeaway bar: Select the report first. Deploy with nothing selected sends everything in staging.

Speaker notes: Log in, open Workspaces, and choose Deployment pipelines at the bottom of the list. In the staging stage, which may be labelled Test, use Show more to see the items. Select the approved report and use Select related so its semantic model goes with it. If nothing is selected, Deploy copies everything in the stage, including reports that are still being tested. You need access to the pipeline as well as Contributor access to both workspaces.
~~~

## Slide 18: Connect and refresh in production

~~~text
Add a new slide at the end of this deck. It is slide 18. Do not change the other slides. Use the Setup rules and the Step layout, the same as slide 8.
Section label: Step 7 of 8, part 2 of 3
Role tag and role colour: Report publisher (Green)
Title: Connect and refresh in production
Subtitle: The pipeline does not copy data. Connect the report, then load its data once by hand.
Progress bar, current step: 7 Production

Clicks:
1. Open the **production workspace**.
2. On the **semantic model** row, select the three dots, then **Settings**.
3. Under **Gateway and cloud connections**, apply the **production** connection.
4. Back in the workspace, select **Refresh now**.
5. Open the report.

Screen name: [Team] Production
Rows (left text | middle text | style):
Sales report | Report | normal, circle 5
Sales report | Semantic model  ⋯ | highlight, circle 2
Gateway connection | [production connection] | normal, circle 3
Refresh now | button, circle 4

Where: app.powerbi.com, production workspace
It worked when: The refresh succeeds and the report shows production data.
Takeaway bar: Check the connection and its database. Production must not read staging data.

Speaker notes: These are the same clicks as in staging, with two differences: use the production workspace and the production connection. The gateway connection is needed the first time a report is deployed. Later deployments keep it, but check it anyway. Refresh once by hand so that readers do not open an empty report.
~~~

## Slide 19: Set the refresh schedule

~~~text
Add a new slide at the end of this deck. It is slide 19. Do not change the other slides. Use the Setup rules and the Step layout, the same as slide 8.
Section label: Step 7 of 8, part 3 of 3
Role tag and role colour: Report publisher (Green)
Title: Set the refresh schedule
Subtitle: Match how often, and at what time, the source data is updated.
Progress bar, current step: 7 Production

Clicks:
1. On the **semantic model** row, select the three dots, then **Settings**.
2. Expand **Refresh** and turn the schedule **On**.
3. Choose the frequency, time zone, and times.
4. Tick **Semantic model owner** to get failure emails.
5. Select **Apply**.

Screen name: Settings: Refresh
Rows (left text | middle text | style):
Refresh schedule | On | highlight, circle 2
Frequency | Daily | normal, circle 3
Time zone and time | Eastern Time, 9:00 AM | normal, circle 3
Apply | button, circle 5

Where: app.powerbi.com, production workspace
It worked when: The schedule is on, and the first scheduled refresh succeeds.
Takeaway bar: Refresh after the source is updated, or readers will see old data.

Speaker notes: Open the settings of the semantic model in production, expand Refresh, turn the schedule on, and pick the frequency, time zone, and time. The schedule should reflect when the original data source is updated, in both frequency and time. For example, if the source is updated by 8:30 AM each day, refresh at 9:00 AM. This applies to models that import data.
~~~

## Slide 20: Open the report in production

~~~text
Add a new slide at the end of this deck. It is slide 20. Do not change the other slides. Use the Setup rules and the Step layout, the same as slide 8.
Section label: Step 8 of 8
Role tag and role colour: Report consumer (Amber)
Title: Open the report in production
Subtitle: The report is live. You only need a browser and viewer access.
Progress bar, current step: 8 View

Clicks:
1. Go to **app.powerbi.com**.
2. Select **Workspaces**, then the **production workspace**.
3. Select the **report** you want to open.

Screen name: [Team] Production
Rows (left text | middle text | style):
Sales report | Report | highlight, circle 3
Sales report | Semantic model | greyed
Finance report | Report | normal
Finance report | Semantic model | greyed

Where: app.powerbi.com, production workspace
It worked when: The report opens and shows current data.
Takeaway bar: Can’t see the workspace? Ask to be added to the viewer group.

Speaker notes: Readers open the production workspace and select the report. Choose the row with the type Report, not Semantic model. If the workspace is not in the list, the reader is probably not in the viewer group yet.
~~~

## Slide 21: When something goes wrong, start here

~~~text
Add a new slide at the end of this deck. It is slide 21. Do not change the other slides. Use the Setup rules.
Section label: Reference
Role tag: For everyone (Grey)
Title: When something goes wrong, start here
Subtitle: Find what you see, then go to the step that fixes it.

Layout: an editable table at y 2.05, 14 pt, columns 3.2 / 3.75 / 4.18 / 1.0 in, rows 0.6 in high.
What you see | Likely cause | What to do | Step
The report will not publish | The file is still a .pbit | Save it as a .pbix, then publish | 4
GitHub refuses the file | It is over the 25 MB browser limit | Check it is the .pbit. If it is, upload it with Git | 2
The report opens without data | No gateway connection, or no refresh yet | Apply the connection, then refresh the model | 4 or 7
You cannot deploy | No access to the pipeline or to a workspace | Ask the pipeline or workspace owner to add you | 7
Readers see old numbers | The refresh is off, failed, or runs too early | Check the refresh history and the schedule | 7
A reader cannot find the report | They are not in the viewer group | Ask for them to be added | 8

Takeaway bar: To change a live report, start again at step 1. Never edit it in production.

Speaker notes: These are the problems teams are most likely to meet. Most come from three places: the wrong file type, a missing connection, or missing access. To change a report that is already live, do not edit it in production. Start again from step 1.
~~~

## Slide 22: Check these before you call it done

~~~text
Add a new slide at the end of this deck. It is slide 22. Do not change the other slides. Use the Setup rules.
Section label: Reference
Role tag: For everyone (Grey)
Title: Check these before you call it done
Subtitle: Print this slide, or copy it into your ticket.

Layout: three Light green cards in a row (y 2.05, 3.91 x 4.2 in). Each has a coloured header bar 0.78 in high with the role, 17 pt bold white, and the stage below it, 14 pt white. Then five lines, 15 pt, each with an empty square checkbox outlined in the header colour.

Blue card: Report developer, Before you hand over
- The template is saved as a .pbit
- It is uploaded to GitHub
- No .pbix is in the repository
- Numbers match a trusted source
- Every page and filter works

Green card: Report publisher, In staging
- The .pbit is saved as a .pbix
- Data export is turned off
- Published to staging only
- Staging connection is applied
- The report opens with data

Green card: Report publisher, In production
- The business user has approved
- Only the approved report is deployed
- Production connection is applied
- The first refresh worked
- The refresh schedule is on

Takeaway bar: All three lists complete? Tell the readers their report is live.

Speaker notes: Use this as the final check. Each list belongs to one role. The report is done when all three lists are complete.
~~~

## Slide 23: Resources

After this slide is built, replace each [link] with your internal link, and [support channel] with your contact.

~~~text
Add a new slide at the end of this deck. It is slide 23. Do not change the other slides. Use the Setup rules.
Section label: Reference
Role tag: For everyone (Grey)
Title: Resources
Subtitle: Everything you need to set up before step 1.

Layout: six Light green cards in two columns and three rows (5.94 x 1.22 in, from y 2.05, then every 1.4 in). Each has a 0.54 in Green number circle, a heading 18 pt bold Deep green, one line of 15 pt text, and "[link]" on the right, 15 pt bold Green.
1 | Power BI Desktop | Request the software
2 | GitHub | Request the software
3 | GitHub repository | Read the guidelines and create one
4 | Access groups | Create the groups and add people
5 | Premium workspaces | Request staging and production
6 | Data connectivity | Complete the pre-work steps

Takeaway bar: Questions? Contact [support channel].

Speaker notes: Add your internal links on this slide. Check them once a quarter so the guide stays useful.
~~~

## Final check

~~~text
Check the whole deck against the Setup rules.
1. There are 23 slides in the order I gave them.
2. Every title is in the same place, 29 pt bold Deep green, on one line, and does not cover the role tag. The cover is the only exception.
3. Slides 8 to 20 all have the same layout: progress bar, numbered clicks on the left, screen on the right, two cards, takeaway bar.
4. Role colours never change: developer Blue, publisher Green, business user Purple, consumer Amber, everyone Grey.
5. No text is cut off, overlapping or outside its shape. No ** signs are left.
6. On slide 3, the slide numbers match where each role's steps are.
7. Every slide has its speaker notes.
Fix what is wrong, then list what you changed and anything you could not do.
~~~
