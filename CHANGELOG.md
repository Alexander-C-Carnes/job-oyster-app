# Changelog

What changed in the app, newest first. Each release's notes on GitHub list what it added.

## 2026-12-09

### Tracker
- Sync no longer fails when Notion's Status has no option for a stage such as Ghosted: the job keeps its stage here and its earlier status in Notion

## 2026-11-18

### Résumés
- Make résumé no longer stops at the merge step when Claude Code takes longer than 10 minutes on one call; a timed-out or overloaded call is tried once more
- Adding missing keywords to Core skills updates the ATS score at the top of the job as well as in the version card

## 2026-11-17

### App
- When the app opens after an update, a card shows each new thing worth trying, with a button that takes you there and the rest of the changes folded underneath
- Settings › About › What's new shows the month's cards again
### Job details
- Marking a role Interviewing makes an interview prep kit: likely questions, stories from your record, questions to ask, and a debrief that can add lines to your impact record
- Company research for a role, when you ask for it
### Settings
- Settings has its own tab beside Profile and Impact record, under the person button
- It holds how the app looks, résumé format and PDF names, tracker rules, the menu bar, the AI, the signal score, API keys, and About
- About shows the folders the app uses and opens them in Finder
- Guided Setup ends with the look's celebration
### Finding jobs
- HiringCafe jobs read the employer's posting first, and listings the bot check stopped are read on the next run
- A posting read from a careers page leaves out the site's menus, and a page with no posting on it gives no text

## 2026-11-12

### Finding jobs
- Startups hiring on Gem boards show their open roles
- Gem job links read in like any other posting
### Job details
- Posting & score is the first tab, and Open it on a job you already have opens there

### Tracker
- A Has pay filter shows only roles that state a salary

## 2026-11-04

### Mac app
- Updates install in one click

### Tracker
- Ready to send opens the role and says what's really ready
- A status change during a Notion sync is kept

## 2026-11-01

### Looks
- Sorbet's filters all look alike

### Tracker
- Closed postings come off the tracker

### Résumés
- A slow chat reply can't be cut off
- Add missing keywords to the résumé in a click
- Confirm a missing keyword in one line, then add it to the résumé
- Make résumé leaves you where you are
- The Résumé tab says whether your résumé passes the screen

## 2026-10-31

### Résumés
- Update a résumé from a confirmed fact without remaking it @ronnie

### Tracker
- Ready to send, above the list @ronnie

### Mac app
- A notification when a résumé finishes @ronnie

### Finding jobs
- Dismiss jobs that score too low, as soon as they're scored @ronnie
- Dismiss or restore the checked roles in one go @ronnie
- Delete a dismissed job you never tracked @ronnie
- HiringCafe jobs come with their whole posting @ronnie

### Job details
- The fetch-posting box sits in the Posting tab, and a closed posting says so @ronnie
- HiringCafe's listing and the original posting have their own links @ronnie

### Mac app
- A menu-bar item while the app is open @ronnie

### Setup
- No more MIT license

## 2026-10-29

### Profile
- The AI card shows whether Claude is ready, and the app finds Claude Code again when it moves

## 2026-10-28

### Finding jobs
- Filters for the companies you want, and the ones you don't

## 2026-10-26

### Finding jobs
- Comeet and Workable postings are read, and a closed posting says so @ronnie

## 2026-10-24

### Dashboard
- Application flow, and a card to share your search

### Profile
- A setup wizard for your first run
- See and edit the pinned résumé section

### Tracker
- An Open in Notion link beside Sync

### App
- The top tabs in a clearer order

### Startups
- Startup roles get their posting text from its link

## 2026-10-19

### Résumés
- A pinned section in every résumé

## 2026-10-17

### Finding jobs
- HiringCafe searches, checked on every run

### Adding a job
- Links the app can't read say why

### App
- About Job Oyster, with the version, the guides and GitHub

### Running from code
- `oyster start` runs the app in the background
- The app can keep itself up to date

## 2026-10-16

### Project
- The project is now at github.com/Alexander-C-Carnes/job-oyster-app

### Résumés
- PDF file names can use the date and the version
- Clearer note when the evidence models aren't used

## 2026-10-14

### Résumé
- Uploads get scored

### Name
- A new icon
- Job Search is now Job Oyster

### Tracker
- A Ghosted status, set on its own after 60 days

### Mac app
- Each release says what's new
- The release signer runs outside Documents
- New releases get signed on their own
