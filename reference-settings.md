# Settings A–Z

WM Keyboard's settings app opens on a Home screen: fifteen rows, sorted into six groups. Tap a row to open its screen. Tap the magnifier at the top to search across almost everything in one field.

  ![The Home screen: Typing, Keyboard, Features, Accessibility, Data and About, each its own card.](@assets/screens/reference/settings/home-screen.webp)

## Browsing the six groups

Home has no toggles of its own. It's pure navigation, plus the [setup card](/wasi-master/wmkeyboard/wiki/start-setup) above the groups, which stays there until the keyboard is enabled and active and then goes away. Each row below opens one screen, and each screen has its own page in this section:

**Typing**
- [Typing](/wasi-master/wmkeyboard/wiki/reference-settings-typing): autocorrect, suggestions, gestures
  - [Dictionaries & words](/wasi-master/wmkeyboard/wiki/reference-settings-dictionaries): personal dictionary, custom word lists, the blacklist, emoji keywords. A sub-screen reached from both Typing and Emoji, not a Home row of its own
- [Key press](/wasi-master/wmkeyboard/wiki/reference-settings-keypress): haptics, key popup, long-press shortcuts
- [Languages](/wasi-master/wmkeyboard/wiki/reference-settings-languages): installed languages and layouts

**Keyboard**
- [Appearance](/wasi-master/wmkeyboard/wiki/reference-settings-appearance): themes, fonts, toolbar style
  - [Keyboard themes](/wasi-master/wmkeyboard/wiki/reference-settings-themes): theme list and editor
  - [Keyboard font](/wasi-master/wmkeyboard/wiki/reference-settings-fonts): Google Fonts, imported fonts
  - [Icons](/wasi-master/wmkeyboard/wiki/reference-settings-icons): icon packs and per-slot overrides
- [Layout & size](/wasi-master/wmkeyboard/wiki/reference-settings-layout): key size, number row, one-handed, split & floating
- [Key layouts](/wasi-master/wmkeyboard/wiki/reference-settings-keymaps): design your own key grid, or start from a built-in one
- [Rows & bars](/wasi-master/wmkeyboard/wiki/reference-settings-rows): symbol row, emoji row, row order & symbol sets
- [Keyboard modes](/wasi-master/wmkeyboard/wiki/reference-settings-modes): per-app setups for email, browser, coding and passwords

**Features**
- [Emoji](/wasi-master/wmkeyboard/wiki/reference-settings-emoji): suggestions, emoji row, emoji style, favourites
- [Tools](/wasi-master/wmkeyboard/wiki/reference-settings-tools): the master tool list. Each tool's own screen is documented on its guide page, not here
  - [Phone number formats](/wasi-master/wmkeyboard/wiki/reference-settings-phone-formats): the clipboard's phone-number masks, reached from Tools → Clipboard. It's the one per-tool sub-screen with a page here, because the mask syntax needs the room
- [Addons](/wasi-master/wmkeyboard/wiki/reference-settings-addons): repositories, installed addons, sticker packs, and the plugin manager. The sticker-pack and plugin managers are also addon-install destinations, so they're covered here rather than under Tools

**Accessibility**
- [Accessibility](/wasi-master/wmkeyboard/wiki/reference-settings-accessibility): contrast, colour vision, TalkBack, reduced motion

**Data**
- [Privacy](/wasi-master/wmkeyboard/wiki/reference-settings-privacy): on-device learning, incognito
  - [Permissions](/wasi-master/wmkeyboard/wiki/reference-settings-permissions): everything the keyboard can reach and what it holds right now. A sub-screen off the top row of Privacy, not a Home row of its own
- [Data saver](/wasi-master/wmkeyboard/wiki/reference-settings-data-saver): what the keyboard may fetch while the connection is metered, feature by feature
- [Backup & restore](/wasi-master/wmkeyboard/wiki/reference-settings-backup): export your settings to a file, restore one, or set up the automatic backup that does it on a timer

**About**
- [About & diagnostics](/wasi-master/wmkeyboard/wiki/reference-settings-about): version, licence, open-source notices, updates, storage, diagnostics
  - [Statistics](/wasi-master/wmkeyboard/wiki/reference-settings-statistics): how much you type, and the switch that stops the counting

That's 23 screens in total: the 16 Home rows, plus seven sub-screens (Dictionaries, Themes, Fonts, Icons, Permissions, Statistics, Phone number formats) that earned their own page instead of folding into a parent's.

## Searching instead of browsing

Tap the magnifier on Home. A full-screen search field opens and takes focus, so you can type straight away. Before you type, the field shows a hint: search every setting by name (like "haptic", "number row" or "incognito"), or by the tool it belongs to.

  ![Typing a query in Settings search. Each result carries a breadcrumb to the screen it lives on.](@assets/screens/reference/settings/search-results.webp)

Rows that carry every word of your query win outright. When nothing carries all of them, the rows carrying the most words answer instead, as long as that's at least half the query, so "emoji row" still finds the emoji rows rather than emptying the screen. Results rank exact and prefix title matches above description-only matches, and each result carries a breadcrumb under its title (like "Tools › Camera") so you know where a row lives before you tap it.

Tap a result and the owning screen opens, scrolled to that row, with a brief highlight on it. You never have to hunt for the setting you searched for. Toolbar tools are searchable too: every tool this build ships gets an entry automatically, whether or not you've turned it on, so a newly shipped tool is findable straight away, with no docs or search-index update behind it.

## Putting one setting back

Almost any row you've moved off its shipped value grows a small restore button next to its control. Tap it and that one setting goes back to the default, without touching anything else on the screen.

The button only appears on rows you've actually changed, so it doubles as a map of what you've customised. Scroll a screen, and the rows carrying a restore button are the ones that no longer match the app's own defaults.

A few rows work differently, because "the default" means something else there:

- A handful of hand-built controls carry no restore button at all: the Haptic style chips, the Sound style chips, the Popup shape picker and the Currency keys field on [Key press](/wasi-master/wmkeyboard/wiki/reference-settings-keypress), and the Characters that go back field on [Layout & size](/wasi-master/wmkeyboard/wiki/reference-settings-layout). Clearing one of those two text fields back to blank is what restores its built-in list.
- Per-screen sizes (landscape, unfolded, tablet) don't reset one slider at a time. The whole override goes back with **Follow portrait again** at the bottom of that screen's editor, since the default for those screens is "whatever portrait does".
- Keyboard modes, AI actions and custom layouts are things you made, not settings the app shipped. A mode's inherited values come back by switching its own override toggles off, and a custom layout or action is reverted by deleting it.
- Lists you built (pinned tools, enabled languages, sticker packs) have their own reset actions where one exists, like **Reset pinned tools** on the Tools screen.
- The whole app goes back at once from [Backup & restore](/wasi-master/wmkeyboard/wiki/reference-settings-backup).

## Getting there directly

Two related topics live on their own pages rather than here:

- The setup card that gets WM Keyboard enabled and active, and the first-run onboarding wizard. See [Enable the keyboard](/wasi-master/wmkeyboard/wiki/start-setup).
- Opening a settings screen from a launcher shortcut or a `wmkeyboard://settings/` link. See [Deep links & launcher shortcuts](/wasi-master/wmkeyboard/wiki/reference-deep-links). Only seven routes are linkable this way: Typing, Appearance, Themes, Languages, Tools, Search, and AI chat.

## Details & edge cases

- Per-tool settings live on each tool's own guide page under [Tools](/wasi-master/wmkeyboard/wiki/tools-overview), cross-linked from [the Tools screen page](/wasi-master/wmkeyboard/wiki/reference-settings-tools). Three screens are exceptions. The sticker-pack manager and plugin manager both open from a tool's detail screen *and* from Addons, since installing a sticker pack or a plugin addon lands you in the same manager, so they're covered under [Addons](/wasi-master/wmkeyboard/wiki/reference-settings-addons) instead. The clipboard's [Phone number formats](/wasi-master/wmkeyboard/wiki/reference-settings-phone-formats) gets a page of its own because its mask syntax is reference material rather than a guide.
- Screen transitions are a 340&nbsp;ms horizontal push: the arriving screen slides the whole way in from the right while the one behind it drifts a third of the way left. Both surfaces are opaque, so nothing cross-fades. Turn on reduced motion under [Accessibility](/wasi-master/wmkeyboard/wiki/reference-settings-accessibility) and that collapses to an instant cut with no animation at all.
- Every screen in this section is reachable from Home in three taps at most, and most of them in one or two. [Phone number formats](/wasi-master/wmkeyboard/wiki/reference-settings-phone-formats) is the deepest, at Home → Tools → Clipboard → Phone number formats. Nothing here needs a hidden gesture or a developer option.