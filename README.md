# Bulk Card Auditor

An Anki add-on for auditing note collections where the content can go stale.

## Why use it?

Some subjects change over time. Your cards can quietly become outdated without you noticing. Bulk Card Auditor gives you a fast slideshow to review, edit, and triage those cards.
---> [View Bulk Card Auditor in action](https://github.com/user-attachments/assets/610fd56d-ca48-4167-adf3-3146c3ee4fe0) <---
## Features

- **Filter** by deck, status, date added, date edited, or custom search.
- **Audit** one card at a time in a slideshow with the standard Anki editor.
- **Suspend or unsuspend** the current card with one button whose label matches the card's state.
- **Remove from queue** when you are done with a card. It leaves the slideshow and the collection is not changed.
- **Navigate** with Previous and Next to move through the queue.
- **See status and dates** for each card before you decide.

Note: Review limit is 500. The slideshow opens a **standard Anki editor** in a separate dialog. If you have installed add-ons that modify the standard editor behavior, their changes may not appear here.

## How saving works

The slideshow uses Anki's standard editor. The editor saves the current note whenever the note is switched. That means:

- Clicking **Previous** or **Next** saves any edits on the card you are leaving.
- Clicking **Remove from queue** saves any edits on the current card before moving to the next one.
- Closing the window saves any pending edits on the current card.

There is no separate save button. If you edit a field, the edit is committed by the editor when you move away from the card or close the window.

## Great for

- Refreshing factual cards in fast moving subjects.
- Cleaning up imported decks.
- Triaging large note collections before studying.

## Platform support

Tested on Linux (Ubuntu) with Anki 26.09.3. The code is pure Python and Qt and should work on Windows and macOS, but those platforms have not been tested. Please report any platform-specific issues.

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
9. In the slideshow:
   - Use **Previous** and **Next** to move between cards.
   - Use **Suspend / Unsuspend** to change the card's suspend state. The label reflects the current state.
   - Use **Remove from queue** to take the card out of the slideshow. It does not suspend, unsuspend, or otherwise change the card.
10. When the queue is empty, the slideshow closes.

## Roadmap

- Configurable result limit (the current cap is 500).
- Reset a card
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
- Slideshow with standard editor.
- Suspend / Unsuspend toggle that reflects the current card state.
- Remove from queue without changing the collection.
- Previous and Next navigation.
