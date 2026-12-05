# Changelog

What changed in each release of Glea.

## 0.24.0 Beta — 2026-12-05

- Web pages run on Chromium 158 (up from 156), with its security fixes.

## 0.23.1 Beta — 2026-11-01

- The journal goes on as you scroll: earlier days load on their own as you
  near the end. Show earlier days is still there, and now leaves the page
  where it was, so you can scroll on into the days it adds.
- In a page you peek at, the Open as Tab icon lines up with the buttons
  next to it.

## 0.23.0 Beta — 2026-10-31

- All Notes has a sort menu, between search and +: sort your notes by date
  edited, date created, title or length, either way round, and your groups
  by name, last edit or number of notes.
- Show Journal Notes, in the sort menu, lists your journal days in All
  Notes too. Drag one into a group or onto a note and it becomes a note.
- A blue dot marks the notes that changed while they weren't open, by
  another app or something you collected, until you open them.
- A group's name stays at the top of All Notes while you scroll through
  its notes. Click it to fold the group.
- Drag a note onto one that's in a group and hold a moment to make a new
  group with the two. Dragging near the top or bottom of the list scrolls
  it.
- A group's chevron folds it too, like its name.
- Note previews in All Notes no longer show image sizes like |380.
- In a note, the chevrons that fold headings sit a little further from
  their text, and light up as you point at them.
- Glea is quicker to use right after you open it: your tabs load in the
  background one at a time, rather than all at once.

## 0.22.4 Beta — 2026-10-31

- Google Meet no longer makes Glea quit unexpectedly as you allow it to
  use your camera and microphone.

## 0.22.3 Beta — 2026-10-26

- Web pages run on Chromium 156 (up from 154), with its security fixes.
  Videos and sound still play as before, decoded by macOS.

## 0.22.2 Beta — 2026-10-21

- Zen mode: switching between the web and the notes no longer shows the
  tabs for a moment as the toolbar comes back, or resizes the page, with
  horizontal or vertical tabs.
- Zen mode: nothing of the hidden tabs and toolbar shows around the page
  until you bring them back at the window's edge, even as a page loads.
- Zen mode: the outline around the page follows the window as you resize
  it.
- With vertical tabs, a loading page's progress bar no longer streaks
  across the window as you switch to the web.

## 0.22.1 Beta — 2026-10-20

- Web pages embedded in notes show you signed in wherever you are in
  Glea (Instagram, say), and still stay out of your web history.
- PDFs and web pages in notes scroll as soon as you scroll over them, no
  click first. A scroll already moving the note keeps moving it as they
  slide under the pointer.
- Point and shoot works in web pages embedded in notes: hold <kbd>⌥</kbd>
  over one, and what you collect offers its note first.
- A web page in a note no longer gets stuck, handing every scroll to the
  note, after something in it scrolled sideways (Instagram's stories).
- Point and shoot collects Instagram posts as embeds in its narrow layout
  too, and a video only the page can play (an ad's) as a picture rather
  than an address that never loads.

## 0.22.0 Beta — 2026-10-19

- Zen mode: View › Zen Mode (<kbd>⌃</kbd><kbd>⌘</kbd><kbd>S</kbd>) slides
  the tabs and toolbar out of the way, and the page fills the window as a
  card, with horizontal or vertical tabs. Move the pointer to the window's
  top edge (with vertical tabs, its left edge) and they slide back over the
  page, without resizing it; move away and they go again.
- The search box (<kbd>⌘</kbd><kbd>K</kbd>) runs commands too: type Zen
  Mode (or sidebar, toolbar), New Note, Copy Link, Copy Link as Markdown,
  Note Beside Page or Vertical Tabs, and press Return.

## 0.21.0 Beta — 2026-10-18

- A note beside the page: View › Show Note Beside Page (<kbd>⇧</kbd><kbd>⌘</kbd><kbd>D</kbd>)
  opens a note to the right of the page you're reading, ready to write in.
  The first time on a tab it's the note you last edited that has the page's
  address in it, or today's journal. Each tab keeps its own note, and
  brings it back as it was.
- Click the note's title to switch to another note, or to create one named
  after the page that starts with a link to it.
- Links in the note open in the page beside it; <kbd>⌘</kbd>-click opens
  them in a new tab with the same note beside it. Links to other notes
  open in the note's place.
- Drag the note's left edge to make it wider or narrower.
- Switching between horizontal and vertical tabs no longer sweeps a fade
  across the tabs.

## 0.20.2 Beta — 2026-10-18

- A note scrolled to its end stays there when you tick a checkbox or
  type, instead of jumping up a moment later.

## 0.20.1 Beta — 2026-10-18

- Dragging a tab to the end of the tab bar scrolls the other tabs
  smoothly, instead of their titles and icons flickering away.
- The copy link and close buttons no longer stay highlighted after
  dragging a tab.

## 0.20.0 Beta — 2026-10-18

- Mermaid diagrams: a code block marked `mermaid` shows as its diagram
  (flowcharts, sequence and class diagrams, state and entity diagrams,
  Gantt charts, pies, mind maps and more), in your note's colors in light
  and dark. With the cursor in it, its source shows with the diagram
  under it, following your typing, or what's wrong with it.
- Click a diagram to edit it where you clicked: in a label at that
  letter, on a box where it's named, on an arrow on the line that draws
  it.
- The slash menu has Diagram (`/diagram`).

## 0.19.1 Beta — 2026-10-18

- Smoother scrolling in a journal full of embeds: pictures, videos and
  web pages load as you scroll near them, instead of all at once.
- Quitting closes the windows at once, instead of their web pages going
  blank first.

## 0.19.0 Beta — 2026-10-18

- File › Print… (<kbd>⌘</kbd><kbd>P</kbd>) prints the note you're in, on
  white paper with its pictures, PDFs and embedded notes (videos and web
  embeds print as a still), or the page in front on the web and in a peek.
- Embed any web page in a note with `![[https://…]]`. Links to pictures,
  videos, sounds, PDFs and known services still show as those. Once
  clicked, the page scrolls; at its top or bottom, your next scroll moves
  the note.
- Web embeds resize like pictures, and web pages in height too, with a
  handle below them: the size is written as `|600x400`, or `|x400` at
  full width.
- The same picture or page embedded twice at different sizes now shows
  twice.
- Tweets no longer show white around their card.
- Peek: the address and buttons spring out of the card's corners, and the
  address grows to the page's title when it arrives. The page appears at
  its final size, and fades out with the card when you close it.
- Background tabs keep their size while hidden, so they no longer reflow
  when you switch to them.

## 0.18.0 Beta — 2026-10-17

- Peek: clicking a web link in a note or the journal opens the page in a
  card over your notes, without a tab. Above it, Open as Tab
  (<kbd>⌘</kbd><kbd>↩</kbd>) moves the page to the tab bar as it is;
  Collect Page (<kbd>⌘</kbd><kbd>S</kbd>), Copy Link and Close
  (<kbd>esc</kbd>, or a click outside) are beside it. Point and shoot works
  in it, and what you collect offers the note you came from first.
  <kbd>⌘</kbd>-click still opens a tab.
- Link previews: rest the pointer on a web link in your notes to see the
  page's picture, site, title and description.
- Settings has a Notes pane: turn Peek or link previews off there. The
  option to open your notes' links in another browser moved there too.
- Pages no longer flash white while their window grows.

## 0.17.3 Beta — 2026-10-17

- History › Show Web History (<kbd>⌘Y</kbd>) lists the pages you've visited,
  and View › Browser Settings opens the browser's settings.
- Type "history", "settings", "extensions" or "passwords" in the omnibox
  to go to those pages, and to the Password Manager.

## 0.17.2 Beta — 2026-10-17

- A downloads button: it appears once you download something, and its
  ring fills as files download. Its list shows each download's progress,
  lets you pause, resume or cancel it, and open it or show it in Finder.
  A new download flies to the button, also in the sidebar.
- Resizing a window no longer shows white bands beside the page: the page's
  own color fills the gap until it catches up.
- Chromium's own pages (settings, extensions, history…) say Glea, with
  Glea's icon, and About shows Glea's version.
- Pinned extensions are spaced like the other buttons.

## 0.17.1 Beta — 2026-10-16

- A new journal starts with Glea 101 on the day before today: the few
  shortcuts and tricks to get going, and a link to the User Guide.
- An empty All Notes says so, with a button to write your first note.
- Keys written as `<kbd>⌘K</kbd>` show as keycaps in your notes.
- Inline code has rounded corners.

## 0.17.0 Beta — 2026-10-16

- Find in your notes: <kbd>⌘F</kbd> searches the note you're reading, or
  every day shown in the journal. It ignores case and accents, highlights
  each match, and <kbd>⌘G</kbd> / <kbd>⇧⌘G</kbd> go to the next and
  previous ones. You can keep writing while it's open; closing it puts the
  cursor on the match.
- In All Notes, <kbd>⌘F</kbd> goes to the search, which is just a
  magnifier until you use it. <kbd>Esc</kbd> clears it, then closes it.
- Clicking beside a note in All Notes no longer opens or drags it.
- Find in Page no longer stops you clicking the page while it's open.
- Buttons no longer stay highlighted after the page under them changes.

## 0.16.4 Beta — 2026-10-11

- While an update downloads in the background, Glea ▸ Check for Updates…
  says so, then that it's preparing it, instead of just being greyed out.

## 0.16.3 Beta — 2026-10-11

- Websites you allow to know your location now get it: Glea tells macOS
  why it asks, which macOS needs before it shares your location.

## 0.16.2 Beta — 2026-10-11

- Settings, in Glea ▸ Settings… (<kbd>⌘,</kbd>): its Browser pane has
  vertical tabs, the search engine, and a switch to open the links in your
  notes in another browser, which you pick. Pages you browse in Glea still
  open their links in its tabs.
- Glea is listed among the web browsers in System Settings ▸ Desktop &
  Dock ▸ Default web browser.

## 0.16.1 Beta — 2026-10-11

- Expanding a tab group no longer leaves its tabs looking hovered.

## 0.16.0 Beta — 2026-10-11

- Vertical tabs, in View ▸ Vertical Tabs: browsing gets a sidebar down the
  window's left, with the traffic lights, navigation, the tabs and the
  bar's buttons, the page beside it as a rounded card. Pinned tabs are
  tiles at its top; drag a tab onto them to pin it. Groups, collapsing and
  <kbd>⌥</kbd>-dragging a tab onto another to group them work as in the
  bar. Drag the sidebar's edge to resize it. The notes keep their top bar.
- Dragging a tab group, its line moves with it, and the other tabs keep
  their widths.
- Embeds in notes no longer show in your browsing history.

## 0.15.9 Beta — 2026-10-10

- Folding opens and closes with its height everywhere, where some only
  faded: All Notes' last group, a note's last section, long sections,
  groups and references taller than the window.
- The chevrons on All Notes' groups are the same grey as a note's.

## 0.15.8 Beta — 2026-10-10

- Glea Clipper keeps the popup's Into and Open Glea afterwards as you set
  them, and point and shoot, the context menu and the shortcut follow them:
  a new note is named after the page. (In Safari with this release; in
  Chrome and Firefox with Glea Clipper 1.0.2.)

## 0.15.7 Beta — 2026-10-10

- Glea Clipper no longer says "Collected to Today" after point and shoot:
  it can't know where the capture went. (In Safari with this release; in
  Chrome and Firefox with Glea Clipper 1.0.1.)
- Images linked by their bare name are found in your assets folder, like
  Obsidian's.
- The chevrons on All Notes' groups show in the dark theme.

## 0.15.6 Beta — 2026-10-09

- Point and shoot's spotlight glides from block to block, and a selection
  lights up as one rounded shape.
- Text selected inside a page's web components can be collected too.

## 0.15.5 Beta — 2026-10-08

- Tables too wide for the page scroll sideways (swipe, or Shift and the
  wheel) instead of running off it, the cell you're editing scrolling into
  view.
- While you're in a table, a + on its bottom edge adds a row and one on its
  right edge adds a column.
- Tables in quotes and callouts show as tables, and <kbd>Enter</kbd> and
  <kbd>Tab</kbd> keep new rows in the quote.
- A table's grip lines up with its header, like other blocks'.

## 0.15.4 Beta — 2026-10-08

- Notes stay put as images and embeds load above what you're reading,
  whether you scrolled there or jumped to a section.
- Jumping to a section (a link or the table of contents) lands on its
  heading even while media above it load, and its highlight follows it.
- Opening another note no longer blanks its videos and embeds a moment
  before the new note shows.
- A dropped block glides into its new place without a jump at the end,
  its image source fading in as it lands.
- Links in headings keep the heading's size.

## 0.15.3 Beta — 2026-10-04

- Glea Clipper for Safari comes with Glea: turn it on in Safari ▸ Settings
  ▸ Extensions to point and shoot in Safari, and collect selections,
  articles, images and links into Glea.

## 0.15.2 Beta — 2026-10-04

- Search suggestions come from the search engine you chose (DuckDuckGo,
  Kagi or Bing have their own), so what you type only goes to that engine.

## 0.15.1 Beta — 2026-10-04

- "Collected to" and the capture picker stay on the window when it moves.
- <kbd>⌥↩</kbd> in the capture picker collects, instead of creating a
  note with an empty name.

## 0.15.0 Beta — 2026-10-04

- Automatic updates: Glea checks in the background, downloads new versions
  on its own, and shows a "Relaunch to Update" pill in the top bar when one
  is ready. Glea ▸ Check for Updates… checks now.
- Downloads and source on GitHub: github.com/daformat/glea, and the Glea
  Clipper browser extensions at github.com/daformat/glea-extensions.
- Glea is in beta: its version now says so.

## 0.14.0 — 2026-10-04

- Glea Clipper browser extensions (Chrome, Firefox, Safari) collect
  into Glea through `glea://capture`: point and shoot, selections,
  articles, images and links.
- Point and shoot shows on Reddit and leaves icons out of captures.
- Long notes open faster, styled from the top a part at a time.
- Smooth window resizing: text, media and the gutter follow as you drag.
- Long sections open visibly; images in list items get room below them.
- A styled installer disk image.

## 0.13.0 — 2026-10-04

- PDFs in notes like any other media, in a native viewer that scrolls
  once clicked and hands the scroll back to the note at its ends.
- Resize images, videos and PDFs by dragging a handle; the width is
  saved in the note's Markdown.
- Clickable links and foldable "N more" in linked and unlinked
  references, with properly indented list items.
- Source available under the PolyForm Strict License.

## 0.12.2 — 2026-10-04

- A + button in the top bar makes a new note.
- Link buttons for unlinked references sit on each note's title line and
  show while hovering the whole block; linked references sort A to Z.
- Hover highlights no longer stay stuck when the page scrolls.

## 0.12.1 — 2026-10-03

- The page stays put when a line turns into a heading near its edge.
- The table of contents rubber-bands; All Notes fades under its top edge.

## 0.12.0 — 2026-10-03

- Note groups: drag notes onto each other in All Notes to group them,
  with collapsing, renaming, undo and a table of contents for the groups.
- More blocks in the slash menu: callouts, math, media files, web embeds
  and embedded notes.
- All Notes on <kbd>⇧⌘H</kbd>, and fixes to callouts, the cursor and inline
  code.

## 0.11.1 — 2026-10-02

- Math source is syntax colored while it's being edited.
- The notes list has room at its bottom, and its checkboxes no longer stay
  after scrolling.

## 0.11.0 — 2026-10-02

- Obsidian compatibility: links to headings and blocks, `![[embeds]]` of
  files and notes (rendered in place), frontmatter properties, aliases and
  tags, `#tags`, `==highlights==`, `%%comments%%` and callouts. The link menu
  completes headings and blocks, and `#` completes tags.

## 0.10.1 — 2026-10-01

- Long formulas fit the column: blocks break into lines at their
  operators, inline formulas wrap with the text, and both re-fit as the
  window resizes.

## 0.10.0 — 2026-10-01

- Math in notes: `$…$` and `$$…$$` LaTeX, typeset as you write. Click a
  formula to edit its source where you clicked; `\` offers LaTeX commands,
  <kbd>Tab</kbd> moves between their arguments.

## 0.9.1 — 2026-10-01

- <kbd>⌘↩</kbd> searches the web for the word at the cursor or the
  selection (<kbd>⌥⌘↩</kbd>: the sentence) and links the searched text to
  the search.
- Switching between the web and the notes keeps the cursor where it was.
- Typing is fast again on long notes.
- No white line around web pages in light mode; the active tab stands out
  more.

## 0.9.0 — 2026-10-01

- Folding sections and expanding, collapsing or loading embeds and images
  animate smoothly, however long the note.
- Tables wrap to fit and are edited in place; a toggle on hover switches
  a table to Markdown and back.
- Reference previews render Markdown.
- Embeds near the screen load first and no longer take the focus.
- Selected embeds and images show the selection.
- Yesterday's summary can be closed.
- Faster rendering of long notes, and crash fixes.

## 0.8.0 — 2026-09-30

- Point and shoot collects YouTube videos and X, Bluesky and Instagram
  posts as embeds, on those sites and on pages that embed them. Hold
  <kbd>⌥⌘</kbd> to collect their text instead.
- The Collected toast links to the note, stays longer, and stays while
  hovered.
- Fixes crashes when clicking links in notes.

## 0.7.4 — 2026-09-30

- Daily summary: today's journal recaps what you worked on and read on
  your last active day, and suggests where to pick up.
- Typing `[[` in a note opens a menu of notes to link to, styled like the
  slash menu, with an option to link to a new note.

## 0.7.3 — 2026-09-30

- The journal's table of contents keeps Today on top, with earlier days
  and their headings nested one level below.
- The table of contents' dashes keep their size while a long note
  scrolls.

## 0.7.2 — 2026-09-30

- Unlinked references: under a note's backlinks, the places where its
  name appears as plain text, with Link and Link All buttons.
- Point and shoot targets and hugs page content with new, faster
  heuristics (text runs, media, scroll containers, web components).
- Refreshed tab group colors and top bar grays.
