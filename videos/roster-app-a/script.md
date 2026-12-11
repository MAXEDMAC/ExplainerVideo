<!-- Generated from storyboard.json. Edit the storyboard, not this file. -->

## Scene 1
<!-- beat: hook -->
I'm Corey McMillian. For our project, we replaced US Endo's three separate asset records with one live app where a help-desk technician finds any asset's owner, warranty, and lifecycle dates in one search, and its expired-warranty alert matched a hand count of the live data exactly.

## Scene 2
<!-- beat: body -->
Before this, technicians pieced answers together from remote-monitoring software, a Word printer tracker, and an Excel server file, while forty-six of one hundred fifty users were on computers at least five years old.

## Scene 3
<!-- beat: body -->
The asset detail brings the assignee, location, warranty end date, and operating-system end-of-life date together, which means a technician can check who has a machine and whether it's due for replacement in one place.

## Scene 4
<!-- beat: body -->
From our public page, a technician can sign in and go straight to the inventory. If I try to open the dashboard while signed out, the app sends me to sign-in.

## Scene 5
<!-- beat: payoff -->
I'll search for a fictional asset by hostname, open its detail, and check it out. At midpoint, checkout left assets marked unassigned. Our Phase Seven retest confirmed that checkout set both the status and the assignee. The app stops me if I leave the date or location blank. Once I provide both, the assignment shows who received the asset, which means the help desk can see who took the equipment and follow up.

## Scene 6
<!-- beat: section -->
One deployment decision was when to load the sample records. We could have loaded them on every deploy. We chose a one-time manual load because the batch only needs to run once, and rerunning it during an update could fail or duplicate records. The tradeoff is one extra setup step on a fresh server, and we paid for it: during the outside review the records weren't loaded yet, so two tasks were blocked.

## Scene 7
<!-- beat: body -->
A question about Kristal's work is how I know the expired count is accurate. She counted the asset list by hand and got thirty-seven, and opening the count shows the matching records, so a technician can trace the total back to each asset.

## Scene 8
<!-- beat: rehook -->
Kristal, what needs attention, and what happens when a technician updates a warranty date?
