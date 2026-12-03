# Weak-factor authentication: interactive demo

A concept demo of a numbered list of **sign-in words** that works as a tripwire on
password logins. You type the word in use in front of your password, in the same
field. The login says which part was wrong, so anyone who gets the word right sets
off the alarm with their first wrong password, before your password is at risk.

**It's an extra layer on top of 2FA, not a replacement for it:** you still sign in with your password
and your one-time code. The word goes in front of the password and adds the alarm.

**Concept demo, not a real product.** All names, places and addresses are made up
(203.0.113.x and 198.51.100.x are documentation addresses).

**Made for a computer screen** (1024 pixels wide or more). There is no phone layout: a phone
shows the same desktop page, zoomed out, and a window narrower than 1024 pixels gets a
short note and scrolls sideways.

## Languages

The demo comes in English, Italian, Spanish, French, German and Brazilian Portuguese.
It opens in the first of your browser's languages that it has (a Portuguese browser
from Portugal gets the Brazilian version), and in English otherwise. The language menu
at the end of the row under the title switches it. A switch starts the demo over, like
"Start over".

To link to one language, add `#lang=` and its code to the address: `en`, `it`, `es`,
`fr`, `de` or `pt` (for example `index.html#lang=de`). The choice lives only in the
address: nothing is stored.

The translations were written and then checked by AI models, each with a review
focused on that language. They have not yet been checked by native speakers:
corrections are welcome. Product names, the example email and the example passwords
stay as they are in every language. The short message shown when JavaScript is off is
in English only.

## What you can try

The page has a guided tour, plus free play:

1. Sign in as yourself (word + password + one-time code).
2. A leaked password list: stopped at the word; the password is never checked.
3. Someone saw your word: the right word plus a wrong password uses that word up,
   moves you to the next one, and warns you.
4. The same new device comes back with the next word: two words from one list, each
   right while it was in use, mean the list is stolen. The list stays as it is (using
   up the rest wouldn't stop someone who holds it all); instead, new devices share one
   password try every 15 minutes until you make a new list. If the password was right
   too, password sign-in is paused on new devices. Your own devices and your passkey
   still work. A word from the wrong row of the list doesn't count: anyone holding the
   list sees "Use word N", so it's more likely you misreading it. The email starts
   with what to do, as three numbered steps, and says that a new phone of yours counts
   as a new device too. A device that has to wait is told why, until when (and in how
   many minutes), that trying earlier changes nothing, and (on a new device) that the
   passkey or a device you've signed in from before isn't held up by the wait, with a
   hint for telling whether this device has your passkey (a stranger only sees "Too many tries", with no hint that the list
   was flagged). Messages about a right word with a wrong password don't say "someone":
   the service can't tell your typo from a stranger, so they say what happened and what
   to do if it was you.
5. Fix it with your passkey, or from a device you've signed in from before: a new
   password and a new list (the known device still needs the one-time code). The page
   says to save the new list in your password manager (Password Book or WordWheel on the
   phone) in place of the old one. The new password comes pre-filled with a suggestion that
   you can keep or replace with your own (at least 8 characters, not the old one), and once
   you've typed word 1 of the new list to show you saved it, the page says "Saved". Lost your
   phone as well? A passkey copied to the new phone, or a restored authenticator app,
   still gets you in; with neither, it's the service's usual account recovery, as with
   any 2FA today ("Words used here" says so).
6. Running low (5 or fewer words): the next sign-in makes a new list first.
7. The last word: it's never used up, so you can't be locked out. New devices share
   one password try every 15 minutes.

The intro and "How it works" also say the worst case plainly: even with the password
and the whole list, the one-time code still stops a stranger, and you're told. A line
under "Sign in with a passkey" says what a passkey is.

The demo controls sit in one slim row under the title: a demo clock (+1 / +10 / +15 min)
to see the 10-minute and 15-minute rules work, shortcuts to the last words, and
"Start over". "How it works" and "Words used here" open as small pop-overs.

**The short intro** opens over the page on arrival: an extra layer on top of 2FA, not a
replacement for it. Press OK to see the demo; the "Intro" button shows it again.

Next to the tour button, one line sums up the rule (wrong word: nothing lost; right word
but wrong password: alarm, and that word is used up), with "Lost your list?" under it.

**The guided tour** (one button, about 4 minutes) plays the demo for you. A group chat
on the left explains each step as it happens: each speaker (Sam, the guide and each
attacker) has a round picture and a name, and the chat header shows who is at the
keyboard. The whole conversation stays and scrolls: it follows new messages, and if you
scroll up to reread, a "New message" button takes you back down. It can be paused,
moved on with Next, or ended at any time. "Read aloud" in the chat header turns on a
narrator that reads each message and waits for it before moving on; Pause stops the
voice and Resume starts that message again, and hiding the tab pauses it. It's off until
pressed, and it uses only a voice your browser reports as built into your device: if
there isn't one, the button says "No voice" (its tooltip says why, and pressing it
during the tour explains it in the chat). When the tour starts, the button glows for a
few seconds so it gets noticed. If the browser won't let it speak, it turns itself off
and the tour goes on as before. It has four parts:

1. Creating an account: Sam picks a password, saves the list of sign-in words in a
   password manager, and sets up the usual 2FA (the square code is a made-up pattern).
2. Signing in: the next day with word 1, a typo in the word (nothing is lost), and a new
   phone that gets a "Was this you?" message.
3. Attackers try their luck, typing into the sign-in page:
   - a leaked-password bot (Sam's leaked password, guessed words, a new address each try);
   - a random guesser with nothing at all (slowed down to 5 wrong words per computer
     every 15 minutes);
   - an onlooker (saw the word in use, guesses a common password), after which Sam
     signs in with word 2;
   - a fake-website scammer with the password and the whole list (only the one-time
     code is missing).
4. The fix: Sam signs in with a passkey and gets a new password and a new list (the
   laptop could also still use the password, since the pause only stops new devices). The
   scammer's phone then shows that what it stole is useless, and the tour ends back on
   Sam's laptop and phone.

Below 1100 pixels wide the chat becomes a panel along the bottom that scrolls the same way.

"Follow the action" (on by default) scrolls the page to the sign-in when a tour step
starts, and brings back Sam's phone, on its home screen, when a message arrives. In a window
less than 560 pixels tall a short pop-up with a "Show" button appears instead.

**Who's signing in**: six cards, one per character (Sam's laptop, Sam's new phone, the
leaked-password bot, the random guesser, the onlooker and the fake-website scammer).
Each has a screen of its own, drawn as a different computer: a laptop, a phone, a server
rack, a beige office monitor, a white monitor and a slim black one. A title bar on each
screen says whose it is, the device and place (with a made-up documentation address) and
"You" or "Not you". The computer screens are 16:9 and the phone screen is 9:16, like
real ones; on a computer the sign-in page is laid out in two columns, as a website would
be, and on a mid-sized window the screen is drawn a little smaller instead of changing
shape (in browsers that can scale a page).
Like a real screen, each keeps its size: a longer page scrolls inside it, and a new result
scrolls into view by itself. Switching screens slides sideways, and the tour switches with the
speaker. Each attacker has its own quick-fill button that plays it for you.

**The phones** on the right follow the character on screen. Each attacker has a phone
that looks different (a square burner, an older phone with a home button, a white one
and a slim one with a notch) and holds no authenticator and no password manager, only
what that attacker has on Sam: the leaked email and password, nothing but a list of
common passwords, the word seen over Sam's shoulder, or the password and the whole list
from the fake page. Tags show whether each piece still works or has become useless. When
an attacker is on screen, two buttons switch between Sam's phone and theirs, and an
alarm brings back Sam's phone. The heading above the phone has a dot and the colour of
whoever it belongs to, so a switch is easy to spot.

**Sam's phone**: the lock screen with the authenticator
code and the messages, and two password-manager apps in its dock. Tap one to open it
(it zooms out of its icon; no animation if your system asks for reduced motion), and
"Home", the bar at the bottom or Escape to close it. The two apps hold the same login
and look different on purpose: "Password Book", a classic grey app as any password
manager can do it today (the list in the notes), and "WordWheel", a teal concept made
for sign-in words. That one turns the list like a drum, so the word in use sits next
to the password and both fill in one go. Between them is the same dashed line as in the
sign-in box, not a "+", because a word can contain a "+".

**Your security page** (on the service's website) is under the sign-in page: the list,
where each attempt stopped, and the activity log. When a new list is due, "Make a new
list" is the one coloured button there (the buttons keep their order). "Skip to the next
word" (for when someone may have seen the word in use) says what it does under the buttons.
A new message on Sam's phone always shows at the top. Both apps on Sam's phone are named as
password managers.

## How it's built

- One file, `index.html`, with no dependencies and no build step.
- No fonts, scripts or images are loaded from elsewhere. Nothing is stored or sent:
  no cookies, no storage, no server.
- A Content-Security-Policy in the page blocks any outside request.
- The narrator uses the browser's speech feature with voices the browser reports as
  on-device only (`localService`), checked again before each message, so the text
  isn't sent to an online voice service.
- All texts sit in one table per language in the page. A text missing from a language
  falls back to English. Dates and times follow the language's own format.
- "Read aloud" speaks only in the page's language, with an on-device voice for it; a
  device without one shows "No voice".
- Every visitor gets a fresh, random account and list
  (`crypto.getRandomValues`). Reloading, or "Start over", makes a new one.

## Hosting it on GitHub Pages

1. Put `index.html`, `LICENSE`, `.nojekyll` (and this README) at the root of a repository, or in a `docs/`
   folder.
2. In the repository, go to **Settings → Pages → Build and deployment**. Choose
   **Deploy from a branch**, pick the branch and the folder (`/` or `/docs`), then
   **Save**.
3. After a minute the demo is live at `https://<user>.github.io/<repository>/`.

The empty `.nojekyll` file tells GitHub Pages to serve the files as they are.

To try it locally, open `index.html` in a browser. No server is needed.

## Licence

MIT: see [LICENSE](LICENSE).
