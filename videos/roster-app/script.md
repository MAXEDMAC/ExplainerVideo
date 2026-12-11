# Phase 8 Final Presentation and Defense

**McMillian & Hartfield | US Endo IT Asset Management**  
**Corey McMillian and Kristal Hartfield | Target runtime 5:00 maximum**

Only the paragraphs under each scene heading are spoken. The italicized lines are screen directions for the video kit.

## Half 1 — Corey McMillian | 0:00–2:30

### 0:00–0:44 | Outcome and one-search lookup

*Start on the branded public page at iscs2.gcsu.edu:7610. Show the product description, intended users, and sign-in link. Show evidence for the lookup when the walkthrough reaches the asset detail.*

We replaced US Endo’s three separate asset records with one live app where a help-desk technician finds any asset’s owner, warranty, and lifecycle dates in one search, and its expired-warranty alert matched a hand count of the live data exactly.

I’m Corey McMillian. Before this, technicians pieced answers together from remote-monitoring software, a Word printer tracker, and an Excel server file, while forty-six of one hundred fifty users were on computers at least five years old.

The asset detail brings the assignee, location, warranty end date, and operating-system end-of-life date together, which means a technician can check who has a machine and whether it’s due for replacement in one place.

### 0:44–1:35 | Login and checkout

*Show the public page’s sign-in link and the logged-out redirect to sign-in. Cut around password entry. After signing in, open Assets, find a fictional record, show the missing-field check, then save a complete checkout. Show the resulting assignment.*

From our public page, a technician can sign in and go straight to the inventory. If I try to open the dashboard while signed out, the app sends me to sign-in.

I’ll search for a fictional asset by hostname, open its detail, and check it out. At midpoint, checkout left assets marked unassigned. Our Phase Seven retest confirmed that checkout set both the status and the assignee. The app stops me if I leave the date or location blank. Once I provide both, the assignment shows who received the asset, which means the help desk can see who took the equipment and follow up.

### 1:35–2:30 | A real alternative, and a question about Kristal’s work

*Hold on the saved assignment, then show the live Summary page at the handoff.*

One deployment decision was when to load the sample records. We could have loaded them on every deploy. We chose a one-time manual load because the batch only needs to run once, and rerunning it during an update could fail or duplicate records. The tradeoff is one extra setup step on a fresh server, and we paid for it: during the outside review the records weren’t loaded yet, so two tasks were blocked.

A question about Kristal’s work is how I know the expired count is accurate. She counted the asset list by hand and got thirty-seven, and opening the count shows the matching records, so a technician can trace the total back to each asset.

Kristal, what needs attention, and what happens when a technician updates a warranty date?

## Half 2 — Kristal Hartfield | 2:30–5:00

### 2:30–3:20 | Dashboard and a live change

*Open on the authenticated Summary page with its charter question visible. Show the warranty count and its list. On a fictional asset, move a warranty date across a reporting boundary, save, then reload Summary and show the affected count. Capture both states from the live app.*

The dashboard tells us which assets need attention because their warranty or operating-system support is ending soon or has already ended. I’m Kristal Hartfield. On December ninth, the live dashboard showed two warranties due within sixty days and thirty-seven already expired. The expired total matched my own hand count, and opening the count showed the records behind it.

I’ll update one fictional warranty date, save it, and return to the dashboard. The total moves when the saved date crosses the reporting cutoff, which means the help desk can see what needs attention without opening every asset record.

### 3:20–4:21 | What we didn't do, weakest part, and what we don't know

*Hold on Summary for what we didn't build (the cards show only the warranty, end-of-life and repair counts). Use captions over the live app to label the outside review and follow-up.*

We didn’t build three dashboard totals our charter promised: available, assigned, and assets by age. In Phase Seven we fixed the empty live database and the login first, and left those totals for this phase. The tradeoff is that a manager still filters the asset list to get those numbers.

Our weakest evidence is the outside usability test. Francis Hampton found her way around, but the live database was empty during her November twentieth review, so she couldn’t complete two of her three tasks. She also found that clicking a dashboard count crashed the page; that’s fixed now.

We still don’t know how long Francis would take to find an asset’s owner and warranty on the populated build. We recorded a baseline of about three hours across the old systems. To find out whether we meet the thirty-second target, I’d ask her to repeat that lookup on the live app, unaided, and record her time and whether both answers were correct.

### 4:21–5:00 | A question about Corey’s build, and close

*Return to the dashboard and close on the project branding.*

A question about Corey’s build is why we used one account type. We considered separate manager and technician views, and our risk plan kept one account type to fit the time we had. When the course required a login, we added sign-in and kept that single account type. The tradeoff is that signed-in users share the same level of access.

Next time, I’d confirm the reviewer’s exact asset and user records exist on the deployed server before the session. A working login alone didn’t tell us that.

We’ve shown what the app does with populated records. The next step is measuring how quickly a technician can use it on their own.

## Before recording

- **Opening sentence:** it now matches the first line of the Project Closeout word for word, as the rubric asks. If you change one, change both.
- **Shortfall:** Kristal's "didn't do" is now the missing dashboard totals (the Closeout's Not met verdict and Phase 7 W1), replacing barcode scanning. Kristal: put the reason in your own words. Barcode scanning can go back in only if Francis really asked for it.
- **Confirm with Corey's notes** that Francis clicked a dashboard count and it crashed. If not, delete that sentence; the Closeout's highlighted line must change too.
- **Dashboard totals:** if you build them before recording, the "didn't do" scene must change.

- Use the exact Phase 2 charter wording displayed on the dashboard for Kristal’s opening answer. The narration currently uses a paraphrase because the exact dashboard wording was unavailable.
- Treat the December ninth figures as dated verification evidence. If the live capture shows different numbers, align the narration with the footage or label the dated evidence clearly. Confirm that the new warranty edit visibly changes the count in the final build.
- Walk the full route twice in a private window. Use the current, branded iscs2 build and fictional data. Keep credentials and browser autofill out of frame. Capture the assignment and the subsequent warranty edit as two distinct actions. Checkout documents who has the asset, while the warranty edit demonstrates a dashboard count changing.
- Kristal and Corey should each revise and approve their own defense wording before voicing it. Confirm the account-access tradeoff against the current build and use the team’s own recollection for the retrospective line.
- Use one live-app image per spoken sentence. Record each half using its speaker’s own ElevenLabs account and voice. Join the halves with the kit, then upload the captioned video as Unlisted on YouTube.
- Run the free preview before recording audio. Fit each half to about two and a half minutes, leave room for the join, and check that the finished video is at most five minutes and captions match the spoken text word for word.

### Source notes for the team

- Phase 3 Requirements Brief and Phase 4 trace table support the three-system baseline, the thirty-second lookup target, and the choice to show all asset details together.
- Phase 4 Design Decision 2 and the Phase 5 plan support the single account type and the separate manager and technician views considered.
- Phase 6 Midpoint Status Report records the checkout status defect. Phase 7 T13 and live check L5 supply distinct evidence for the fix and the recorded checkout walkthrough.
- Phase 7 L4, T12, and the November twentieth outside review support the count comparison, the live-update demonstration, and the usability limitations. The December ninth live recording verifies the warranty totals for that date.
- The nine rubric screenshots and Dr. Marshall’s Phase 8 video transcript establish the two halves, live demo order, five defense questions, and caption checks.
