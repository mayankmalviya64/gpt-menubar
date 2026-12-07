# GPT Menubar

A small macOS menu bar app that keeps ChatGPT one shortcut away and can bring in what you're
reading or listening to. (Formerly called "ChatGPT Bar"; settings carry over automatically.)

- **⌥Space** (or the menu bar icon) shows / hides a ChatGPT window, bottom-right by default.
- **Menu bar icon**: a Messages-style speech-bubble icon, outlined square with a small solid speech bubble, coloured like the other menu bar icons. Click it (or press ⌥Space) to open the chat;
  right-click it for the menu.
- The chat always pops out of the **bottom-right corner** (like the Ask AI chat on the company overview pages)
  and sinks back into it when closed. Your window size is remembered.
- **Messages look**: the ChatGPT page is restyled like Apple Messages: blue bubbles for you, grey for ChatGPT,
  a one-row "iMessage" box, no greeting / disclaimer text, and a clean header with the ChatGPT logo.
  Header icons: ‹ your chats (Messages-style list with search), ✎ new chat, 📄 add the page (filled = added;
  hover it for the page status), Ⓐ Auto, pin, slider = ChatGPT's own controls (model picker, sidebar, share),
  bigger/smaller, reload. It is still the real chatgpt.com underneath, on your own account. Switch back to the
  normal look from the right-click menu → *Messages Look*. The restyle lives in `messages-look.js`.
- Resizable; reopens exactly where you left it, at the same size.
- Log in once to your own ChatGPT account; uploads, voice, downloads all work.
- **Page context**: reads
  - the page open in **Safari**, **Chrome** or **Microsoft Edge** (your selected text if any, otherwise the main text),
  - a PDF in **Preview**,
  - the song playing in **Spotify** (track, artist, album, position, link),
  - the song playing on **YouTube Music** (music.youtube.com in Safari, Chrome or Edge: track, artist / album,
    position, and the lyrics if the Lyrics tab has them),
  - the note selected in **Notes** (title + text),
  - your **Calendar** events for today + the next 7 days,
  - your open **Reminders**, overdue or due in the next 7 days (just the list selected in the sidebar,
    including undated ones, when one of your own lists is selected; otherwise all lists),
  - the conversation open in the **ChatGPT** or **Claude** desktop app (the visible chat, without the sidebar),

  and puts it into the message box.
  - **📄 page icon** (header): filled when the current page / song has been read into the
    message box. Click it to add the page.
  - **Ⓐ Auto**: adds the page each time you open the window on a new page or song.
  - **Ask about a selection**: select text in Safari, Chrome, Edge, Preview, Notes, or the ChatGPT / Claude app → right-click → **Ask ChatGPT**
    (under Services if macOS groups it there). The selection is sent with the whole page/PDF as
    background, and the cursor waits for your question. ⌥Space with text selected in a browser, Notes or a chat app does the same.
  - Turn all reading off, or untick single apps, from the menu bar icon's right-click menu
    (*Read Pages from Apps*).

## Privacy

- **Private windows are never read.** Chrome Incognito and Edge InPrivate are detected directly. Safari Private is
  detected through macOS Accessibility (grant it once); without that permission Safari is simply not read (fail-safe).
  In a private window, right-click → Ask ChatGPT sends **only the text you selected**, never the page, title or link.
- **Blocked sites** (email, banks, payments, password managers, health, sign-in pages…) are treated the same way.
  Edit the list from the menu bar icon's right-click menu → *Edit Blocked Sites…*
- **Temporary Chat by default**: every new chat (app start and New Chat ⌘N) opens as a ChatGPT Temporary Chat
  (not saved to history or memory), and page context always goes into one. Switch off from the right-click menu →
  *Always Start in Temporary Chat*.
- **Hidden details**: emails, phone numbers, card numbers, 12-digit ID numbers and link tokens (`?…`) are
  masked in page text before it is inserted. Your own selected text is sent as-is.
- **Personal apps** (Notes, Calendar, Reminders, ChatGPT, Claude) are only read when their window is on screen or
  you used them last, never just because they're running. The same right-click menu ticks switch each one off.
- Spotify only shares the song details (no private-session detection is possible through Spotify's AppleScript).
- All of these can be switched in the right-click menu.

## Build

No Xcode project and no paid Apple developer account needed, just the Command Line Tools.

```sh
./build.sh
```

This builds the app and installs it as **/Applications/GPT Menubar.app** (or ~/Applications if /Applications
isn't writable). To open it:

- **Spotlight**: ⌘Space → type `GPT Menubar` or `ChatGPT menu bar` → Return
- **Finder**: Applications → GPT Menubar
- **Terminal**: `open "/Applications/GPT Menubar.app"`

It has no Dock icon; look for the speech-bubble icon in the menu bar (top-right), or press **⌥Space**.

## One-time setup

- Click **Allow** when macOS asks whether GPT Menubar may control Safari / Chrome / Edge / Preview / Spotify / Notes
  (or System Settings → Privacy & Security → Automation).
- Calendar / Reminders: click **Allow** on the macOS prompt the first time (or Privacy & Security → Calendars / Reminders).
- ChatGPT / Claude apps: need the **Accessibility** permission (Privacy & Security → Accessibility). Their text
  appears a moment after you switch to them; if the first try is empty, click into the window and try again.
- For web page **text** (not just title + link), including YouTube Music:
  - Safari: Settings → Advanced → "Show features for web developers", then Develop → "Allow JavaScript from Apple Events".
  - Chrome / Edge: View → Developer → "Allow JavaScript from Apple Events".
- The official ChatGPT app also uses ⌥Space; please change its shortcut if you use both.

The first `./build.sh` creates a free local signing certificate ("GPT Menubar Local Signing") in your login
keychain and signs every build with it. Because the signature stays the same between builds, macOS remembers the
Accessibility and Automation permissions instead of asking again after each rebuild.
