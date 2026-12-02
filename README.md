# Wedding Invitation

Customize the invitation and download it as a PNG:

https://zeeyasmin.github.io/wedding-invitation-tool/

Share a compressed settings link, or create a short link with is.gd. Creating a
short link sends the compressed invitation URL to is.gd.

## Guest invite

`invite.html` presents the tuned card for guests. The envelope waits for a tap:
if the link has a guest name it shows the front with that name, flips over to
the wax seal, opens, and the card slides out folded in thirds and unfolds. An
RSVP button links to the Minted RSVP page and copies the RSVP password, which
is also shown under the buttons when the link carries one. Add to
calendar offers Apple / Outlook (`wedding.ics` / `boda.ics`) or Google Calendar.

In the editor's **Invite** section:

- **RSVP password** is kept in this browser's local storage only. It is added
  to invite links (scrambled, as `k`) so it never lives in the repo or on the
  public page; links without it hide the password line.
- **Guest name** is used by **Preview invite** and **Copy invite link**.
- **Guest list** takes one name per line (add a tab and `es` for a Spanish
  invite, which is what pasting two spreadsheet columns does). **Copy all guest
  links** copies `Name / Language / Link` rows ready to paste into a spreadsheet.

Invite link parameters: `s` (card settings), `lang=es`, `to` (guest name), and
`k` (scrambled RSVP password).
The invite loads the live card from `index.html?embed=1` (one copy per folded
third), so any change to the card in the editor appears in the invite.

## Link preview image

Links to `invite.html` show `assets/og-image.png` when shared. After changing
the default card design, regenerate it from a local server:

```sh
python3 -m http.server 8765
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new \
  --hide-scrollbars --window-size=1200,630 --virtual-time-budget=15000 \
  --screenshot=assets/og-image.png "http://127.0.0.1:8765/invite.html?poster=1"
```
