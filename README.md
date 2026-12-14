# Msource

An independent World Scholar's Cup resource studio and resource partner to the SJIIS WSC Team.

## Website
The site is a single static HTML page. No framework, build step, or Lovable dependency is required.

## Slides currently linked
- What is WSC? / events overview
- Team Debate
- Study techniques and note-taking

These Google Slides links were taken from the Msource planning document. The website links to the original decks; it does not copy or own them.

## How to add or replace slides
1. Open the Google Slides deck.
2. Click **Share**.
3. Give the intended scholars access. If public access is appropriate and permitted by the account, set **General access** to **Anyone with the link** and role **Viewer**.
4. Copy the presentation URL.
5. In `index.html`, find the relevant card's `href="..."` and replace the URL.
6. Commit the change to the `main` branch.

If the slides are restricted to a school Google Workspace, leave them restricted and tell students to sign in with their school account. Do not change school sharing settings without permission.

## Publish with GitHub Pages
1. Open repository **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Choose branch **main** and folder **/(root)**, then save.
4. GitHub will display the published URL in the Pages section.

Msource is a resource partner to the SJIIS WSC Team. The website intentionally contains no SJIIS statistics or results section.
