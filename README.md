# App Support Site

This repository is the GitHub Pages site that hosts support and privacy pages for my iOS apps. Each app has its own folder:

- `sahih/` - Sahih
- `scanfree/` - ScanFree
- `cheapestfirst/` - Cheapest First
- `streambox/` - StreamBox

The support page below is for the Black Friday 2026 app.

## Finding a support page

Open the folder named for the app. Each folder holds that app's support and privacy pages, so a link that starts with the app name is the right place to look for contact details and privacy information for that app.

## What a support page should hold

Each app folder should hold a support page with a contact email and answers to common questions, and a privacy page that says what data the app collects and what any ad or analytics services collect. If a new app folder is added, add both pages and list the app in the overview at the top of this file, so the folder and the list stay in step.

## Checking a page after publishing

After a support or privacy page changes, open the live page once instead of trusting the file alone. Check that the page loads, the contact email link opens a mail draft to the right address, and any link to the privacy page lands on the page for the same app. A folder can be correct in the repo and still be linked from the wrong place on the live site.

## When an app name or folder changes

If an app is renamed or its folder moves, update the overview list at the top of this file and any link inside the app pages that points at the old folder name. Then open the live site and follow the link from the overview, because the old address will stop working as soon as the folder name changes. Check any place outside this repo that used the old address, such as the app listing, and update it to the new one.

## Adding a page for a new app

Create a folder named for the app, add its support and privacy pages inside it, and add the app to the overview list at the top of this file in the same change. Then open the live folder address once to confirm the pages load under the new name before linking to them from the app listing.


## Keeping support pages short and clear

Write each support page for a person who just hit a problem in the app. Keep answers short, put the contact email near the top, and remove questions about features the app no longer has. A long page that mentions removed features sends readers to the wrong fix and makes the real answer harder to find.

## Checking links from the app listing

After a support or privacy URL is added to an app listing, open it from the listing itself, not from a bookmark. Check that it lands on the folder for that app and that the page shown is the support or privacy page the listing named. A link typed from memory can point at an older app folder and still load without error.

## If the contact email changes

Update the address in every app folder, not just the newest one, and in the contact section below. Then open one live page from each folder and use its email link once, so an old address does not stay live in a folder nobody has opened in a while.

## Checking a page on a phone

Open each new or changed page on a phone once, not only on a desktop browser. Check that the text fits the screen, the contact email link can be tapped, and any link to the privacy page opens without scrolling sideways. Most readers reach these pages from the app on a phone, so a page that only works on a wide screen will fail the people who need it.

## Before removing a page for an old app

If an app is removed from sale, check before deleting its folder. The app listing and old update notes may still point at the support page, and users who already have the app may still need the privacy page. Keep the pages in place while the app can still be in use, and remove a folder only after the listing no longer links to it and a search of this repo shows no other page linking to it either.

## Keeping the privacy page in step with the app

When an app update adds a new ad, analytics, or crash reporting service, update that app's privacy page in the same release. Check that the page still names what data the service collects and why, and open the live page once after publishing so the listing and the page do not drift apart.

## Keeping a record of page changes

When a support or privacy page changes, note the date, the app folder, and what was changed in the commit message. Then open the live page once to confirm the change is the one showing. A short record like that makes it clear which version of a page a reader saw, and stops the same fix being made twice in different folders.

## When a user reports a broken page

If a user writes in about a support or privacy link that does not work, ask which app they were using and which link they tapped, then open that exact link yourself instead of the folder you expect it to be. Check whether the page loads, whether it is the page for that app, and whether the contact email on it works. Fix the link or the folder name that caused it, then open the fixed link once more before replying, so the answer points at a page that has been checked.

## Replying to a support email

When a user writes in, reply with the fix and a link to the support page for their app, not a general link to the site. Ask for the app name and version if the first message does not have them, and keep the reply short. If the answer already lives on a support page, link to that page instead of pasting the whole answer into the email, so the page stays the one place the answer is kept.

## If a live page still shows the old version

After a change is pushed, wait for the GitHub Pages build to finish and reload the live page once before checking it again. If the old text is still showing, open the page in a private window to rule out a cached copy. Do not push the same fix a second time until the build has had time to update, or the repo ends up with duplicate commits for one change.

## Checking support pages before a release

Before an app update is submitted, open the support and privacy URLs saved in the listing and check they land on that app's folder, not an older app's page. Read the privacy page once against the build being submitted, so a service added in the update is named there before review, not after. Fix any mismatch in the repo first, then open the live page once more to confirm the new copy is showing.

## Updating the FAQ when the app changes

If the Pro price, the deal dates, or what the free version includes changes, update the FAQ at the bottom of this file in the same change. A price or date that is out of date in the FAQ sends readers to a deal that no longer exists, so check the FAQ against the app listing each time the app changes, and open the live page once to confirm the new wording is showing.

## Updating the FAQ after the season ends

The FAQ says deals run through Boxing Day (Dec 26). Once that date has passed, update the FAQ in the same change so it no longer promises deals that are over: say the season has ended and what the app shows now. Check the app listing too, so the page and the listing agree, and open the live page once to confirm the new wording is showing.

## If the site does not update after a push

If a live page still shows the old copy after the build should have finished, check the Pages build itself before pushing again. Open the Actions tab in this repo and look at the latest pages build run: a failed run names the file or step that broke it, and the fix goes in that file, not in a second copy of the same change. Only after the build run shows green and a reload still shows old text should the page be checked in a private window for a cached copy.

## Reading a page as a new user

Before a new or changed support page is treated as done, read it once as if you had never seen the app. Check that the first line names the app, the contact email is visible without scrolling, and the answers match what the app does now, not what it did in an older version. A page that only makes sense to someone who already knows the app will not help the person who just hit a problem in it.

## Checking a page on a slow connection

Open a new or changed support page once on a slow connection and check that the text and the contact email link still work before anything else on the page loads. A reader who just hit a problem in the app may be on weak signal, and the contact email is the part of the page they need most, so it should not depend on images or other files loading first.
## Checking the privacy page against the App Store label

The privacy page and the App Store privacy label should say the same thing. Before a release, read the privacy page next to the label the store shows for the app: if the page names a service the label does not, or the label names data the page leaves out, fix the page first. A reader who finds a mismatch will trust neither one, so check both in the same sitting and open the live page once after the fix.
## Naming pages the same way in every folder

Use the same page names in every app folder, such as one name for the support page and one for the privacy page. Consistent names make links easy to check and copy between folders, and a link built from the folder name plus the usual page name lands where a reader expects. When a folder uses a different name, note it in the overview list at the top of this file so the exception is visible instead of surprising the next person who edits the site.


## Turning a repeated question into an FAQ entry

When the same support question arrives more than once, add the answer to that app's support page instead of answering it only by email each time. Write the question the way a user would ask it, keep the answer to the steps that fix it, and open the live page once to confirm the new entry shows. The next person with the same problem then finds the fix without waiting for a reply.

## Checking the page title

Open each support and privacy page and read the title shown in the browser tab. It should name the app and say whether the page is the support page or the privacy page, so a user with several tabs open can tell them apart and a search result does not show a title from another app. Fix a wrong title in that app folder, then open the live page again to confirm the tab shows the new title.

---

## Contact Us

For any questions, feedback, or support requests, reach out at:

**Email:** [reskinmania@gmail.com](mailto:reskinmania@gmail.com)

We usually respond within 24-48 hours.

## Frequently Asked Questions

**Q: Is the app free?**
A: Yes, the app is free to download and use. An optional one-time Pro unlock ($4.99, no subscription) removes ads, unlocks an unlimited watchlist, and gives you early alerts.

**Q: How often are deals updated?**
A: Deals are curated and updated through the season, from Black Friday (Nov 27) to Cyber Monday (Nov 30) and Boxing Day (Dec 26), so you never miss the latest offers.

**Q: Why does the app show ads?**
A: Ads keep the app free for everyone. If you prefer no ads, the one-time Pro unlock removes them. Thank you for your support!

## Privacy

We take your privacy seriously. The app does not collect or store any personal
information beyond what is described in the App Store privacy label. Ads are
served by Google AdMob, which uses your device identifier and usage data for
third-party advertising.

## About

- **App name:** Black Friday 2026
- **Contact:** [reskinmania@gmail.com](mailto:reskinmania@gmail.com)

## Checking the page description

If a support or privacy page carries a short description for search results, read it after each edit. It should name the app and say plainly whether the page is for support or privacy. A description left over from another app folder can send a reader to the right page with the wrong expectation, and it is easy to miss because it does not show in the page body.

## Checking the heading order on a page

After editing a support or privacy page, read its headings in order. The page should open with one main heading that names the app, then smaller headings for each section, with no level skipped. A reader scanning on a phone, or using a screen reader, follows those headings to find the contact address or the privacy answer, so a heading used only to make text bigger can send them to the wrong place. Fix the order in that app folder and confirm it on the live page.

## Checking image descriptions on a page

If a support page uses a screenshot or icon to show a step, give the image a short description that says what the reader should see or tap. A screen reader reads that text in place of the image, and the same text shows if the image fails to load. Do not leave a copied file name as the description, because it tells the reader nothing about the step. Open the live page after the change and check the description still matches the image beside it.
