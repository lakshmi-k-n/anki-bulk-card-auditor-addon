# Bulk Card Auditor

An Anki add-on for auditing note collections where the content can go stale.

## Why use it?

Some subjects change over time. Your cards can quietly become outdated without you noticing. Bulk Card Auditor gives you a fast slideshow to review, edit, and triage those cards.

## Features

- Filter notes by deck, card status (New, Learning, Review, Relearning, Suspended), date added, or date last edited.
- Add any custom Anki search on top of the filters.
- Review selected notes one by one in a dedicated slideshow editor.
- Approve a card to save your edits and automatically unsuspend it.
- Reject a card to suspend it without saving changes.
- See status, date added, and last edited info for each card at a glance.
- Unsaved change warning when closing the audit window.

Note: Review limit is 500. The slideshow opens a **standard Anki editor** in a separate dialog. If you have installed add-ons that modify the standard editor behavior, their changes may not appear here.
<video autoplay loop muted playsinline><source src="https://github.com/user-attachments/assets/9e98e7e9-f453-4d23-ac02-fb683d1cd682" type="video/webm"></video>


## Great for

- Refreshing factual cards in fast moving subjects.
- Cleaning up imported decks.
- Triaging large note collections before studying.

## Platform support

Tested on Linux (Ubuntu) with Anki 26.09.3. The code is pure Python and Qt and should work on Windows and macOS, but those platforms have not been tested. Please report any platform-specific issues by creating an issue.

## Installation

1. Open Anki.
2. Go to **Tools > Add-ons > Get Add-ons**.
3. Paste the add-on code and click OK.
4. Restart Anki.
5. Open **Tools > Bulk Card Auditor** from the menu bar.

## Usage

1. Open **Tools > Bulk Card Auditor**.
2. Pick a deck, or leave it on "(All decks)".
3. Optionally enable **Filter by date** and choose added or edited.
4. Optionally choose a **Status** filter.
5. Add any extra search terms if you want.
6. Click **Search**.
7. Check the notes you want to audit.
8. Click **Start Review**.
9. In the slideshow, use **Approve** to save and unsuspend, or **Reject** to suspend without saving.
10. Use **Previous** and **Next** to move through the cards.

## Roadmap

- Configurable result limit (the current cap is 500).
- Full pagination and lazy loading for very large result sets.
- Saving an audit session so you can pause and resume later.

## Requirements

- Anki 26.09.3 or later.

## Support

If you find a bug, have a feature request, or want to share feedback, create an issue with the appropriate label.

## Changelog

### 1.0.0

- Initial release.
- Deck and status filtering.
- Date added and date edited filtering.
- Custom Anki search support.
- Slideshow with standard editor with approve (save and unsuspend) and reject (suspend).