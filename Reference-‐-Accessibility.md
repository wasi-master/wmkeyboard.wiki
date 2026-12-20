
The Accessibility screen collects every vision, motion, screen-reader, and touch accommodation WM Keyboard offers in one place, grouped exactly as they appear on screen. This page is the field reference. For the reasoning behind each option, read [Accessibility overview](/wasi-master/wmkeyboard/wiki/Accessibility-‐-Accessibility) instead.



## Options

**Accessibility**

### Vision

**Accessibility / Vision**

| Setting | Control | Options / range | Default |
|---|---|---|---|
| Colour vision | Choice | Off / Deutan / Protan / Tritan / Grey | Off |
| High contrast keys | Toggle | On / Off | Off |
| Key outlines | Toggle | On / Off | Off |
| Bold key labels | Toggle | On / Off | Off |
| Readable font | Toggle | On / Off | Off |
| Text size | Opens **Appearance**, showing the current value | n/a | n/a |
| Keyboard font | Opens **Keyboard font** | n/a | n/a |

**Colour vision** applies a real-time correction for red-green (Deutan, Protan) and blue-yellow (Tritan) colour blindness, or strips colour entirely (Grey). It corrects the keyboard's own palette rather than simulating what a colour-blind person sees.

**High contrast keys** flattens the active theme to a plain black-or-white board with maximum-contrast labels, but keeps the theme's accent colour, so Shift and an active toolbar tool still stand out.

**Readable font** is a derived toggle rather than its own stored setting. It reads as on only when the keyboard's font is already Atkinson Hyperlegible. Switching it writes straight to the same font setting **Keyboard font** below uses, and that [Fonts](/wasi-master/wmkeyboard/wiki/Keyboard-fonts) under Appearance uses. There's no separate default to track. It starts off because the keyboard's font starts at its system default.

**Text size** shows the key label size and opens Appearance, where the slider lives (70% up to 200% of normal). To change the size of the keys themselves, use [Size, position & one-handed use](/wasi-master/wmkeyboard/wiki/Size,-position-&-one‐handed-use). The two are easy to confuse, and they live on different screens.



### Motion

**Accessibility / Motion**

| Setting | Control | Options / range | Default |
|---|---|---|---|
| Reduce motion | Toggle | On / Off | Off |
| Theme effects with Reduce motion | Toggle | On / Off | Off |
| Classic press-and-hold popup | Toggle | On / Off | Off |
| Animate panels | Toggle | On / Off | On |
| Animate text selection | Toggle | On / Off | On |
| Animate language switch | Toggle | On / Off | Off |
| Animate grammar and translate results | Toggle | On / Off | Off |
| Animations | Page | n/a | n/a |

**Reduce motion** turns off non-essential animation across the toolbar, animated theme backgrounds, and this settings app's own transitions. Feedback that tells you something stays: the key-preview bubble, the pressed-key colour, the glide-typing trail. Removing those would make typing harder rather than easier.

**Theme effects with Reduce motion** lets your theme's own moving looks keep playing while Reduce motion is on: the moving background with **Reacts to typing** and press splashes, key lighting, and touch bloom. Reduce motion still stops the keyboard's transitions, the blinking cursors and everything else it covers. It applies the same way when the phone is set to remove animations. Power saving's **Moving themes** drop still holds the theme still.

**Classic press-and-hold popup** puts the long-press popup back the way it was before the first alternate moved over the key: no growing alternate, no sliding highlight, no centring on the key, and the highlight on whatever is under the finger rather than a row above it.

**Animate panels** makes a panel (clipboard, emoji, any tool) grow out of the toolbar button or the tool name you tapped to open it, and fold back into it when it closes. It is quick, under a fifth of a second. Off, panels appear and disappear at once.

**Animate text selection** slides the selection highlight to its new range and brings the selection bar's buttons in one after another. Off, both change at once.

**Animate language switch** (off by default) flips each key whose letter changes when you switch language, while keys that stay the same hold still. Only a language switch animates; changing to symbols or numbers never does.

**Animate grammar and translate results** (off by default) plays out a grammar fix on its card, the old words dimming under their strike and the new ones sliding in, before the list closes up around it. In the translate tool, the part of the translation that changed fades in while the words that stayed hold still, and the swap button turns.

**Animations** opens [Appearance / Animations](/wasi-master/wmkeyboard/wiki/Appearance#animations), where you can add animations to the suggestions, the keys, the key popup and the keyboard opening, and pick another way for panels to open.

All of these follow **Reduce motion**: with it on, none of them animates, whatever each switch says.

[Power saving mode](/wasi-master/wmkeyboard/wiki/Power-saving) can flip this same behaviour on as a side effect of its own "Animations" toggle, without touching this switch. Check there too if animation is off and you didn't turn it off here.

### Settings app

**Accessibility / Settings app**

| Setting | Control | Options / range | Default |
|---|---|---|---|
| Icons in settings | Toggle | On / Off | On |
| Screen transitions | Toggle | On / Off | On |
| Keyboard test button | Toggle | On / Off | On |
| Favourites button | Toggle | On / Off | On |
| Pick pictures with other apps | Toggle | On / Off | Off |
| Sections open at once | Choice | No limit / 1 / 2 / 3 | No limit |

**Icons in settings** draws the coloured icon beside every setting, including the theme editor's colours and sliders and the layout editor's rows, on the home list, beside search results and in each screen's heading. Lists of your own languages, layouts, words and packs have no icons. Turn it off for plain rows with words only, the way the settings looked in earlier versions. The icons on the screen you are on shrink away as the words slide over; with **Reduce motion** on they go at once.

It affects this settings app only. The keyboard and its toolbar keep their icons, and so do lists whose icon *is* the content: the Tools list, a tool's own page heading, addons and modes.

**Screen transitions** moves a row's icon and name into the heading of the screen it opens. Turn it off if settings screens stutter on your phone: the screens then open with the plain sideways slide and skip a second layout pass, because the layer that runs those transitions lays everything out twice even when nothing is moving. Reduce motion turns these transitions off too, and so does the two-pane layout on a wide screen.

**Keyboard test button** puts a small keyboard button in the bottom corner of every settings screen. Tap it and a text field opens above the real keyboard, so you can try a change right where you made it. See [Trying a change](/wasi-master/wmkeyboard/wiki/Settings-AZ#trying-a-change). Turn it off if you don't want the button on your screens.

**Favourites button** puts a button at the top of every settings screen that opens your [favourite settings](/wasi-master/wmkeyboard/wiki/Settings-AZ#favourite-settings) and pins the screen you are on. Turn it off and the button and the **Add to favourites** entry on a setting's touch and hold are gone. Your favourites are kept for when you turn it back on.

**Pick pictures with other apps** is for picking pictures by their file names, which Android's photo picker doesn't show (since 0.6.8). With it on, picking a picture in this app first asks which app to use. It lists every app on the phone that can supply a picture, such as a file manager, a gallery or Android's own file picker, with the one you used last first. Back out of that app and you can choose another. This applies to theme backgrounds, key textures, decorations and effects, copying a theme from a screenshot, stickers, the photo collection, the privacy shade, notes and the AI chat. The app can read only the pictures you pick, the same as with the photo picker, so it needs no storage permission. Pictures picked from the keyboard itself still open its [file manager](/wasi-master/wmkeyboard/wiki/File-manager), or Android's photo picker in the Play Store build.

**Sections open at once** is for screens whose sections open and close with a press on their heading, which the theme editor has a dozen of. Pick a number and a screen keeps at most that many open. Opening one more closes the section you went longest without opening or touching, so the one you just opened stays, and so does the one you were last changing something in. Sections left open on an earlier visit count as the oldest. A group's "N more settings" row is part of its group and is never closed by this. When the section that closes sits above the one you opened, the page scrolls with it, so the heading you pressed stays where your finger is and its rows open under it rather than the page jumping down past them. With **No limit**, the default, a section stays open until you close it.

### Screen reader

**Accessibility / Screen reader**



| Setting | Control | Options / range | Default |
|---|---|---|---|
| TalkBack support | Choice | Off / Labels / Explore / Gestures | Explore |
| Keyboard gestures service *(shown only when TalkBack support is Gestures)* | Opens system Accessibility settings | n/a | n/a |

<details>
<summary><b>Not off by default</b></summary>

**TalkBack support** defaults to **Explore**, not Off. A fresh install already behaves the way a screen-reader user expects an IME to behave: drag to hear a key, lift to type it, with every key's name including punctuation. None of it changes anything until a screen reader is running.

</details>

Setting TalkBack support to **Gestures** reveals the **Keyboard gestures service** row. Its title and subtitle change with the system service's grant state, re-checked automatically when you return to this screen from Android's own Accessibility settings:

| Grant state | Title | Subtitle |
|---|---|---|
| Not granted | "Keyboard gestures service required" | `Turn on "WM Keyboard gestures" in Settings › Accessibility` |
| Granted | "Keyboard gestures service" | "On. The keys get your touches. TalkBack keeps the rest of the screen" |

Tap the row and a disclosure appears first, explaining what the service reads (nothing) and what it does. Continue from there and the app opens Android's Accessibility settings. Without the service granted, Gestures mode falls back to behaving like Explore.

### Touch

**Accessibility / Touch**

| Setting | Control | Options / range | Default |
|---|---|---|---|
| Ignore repeated presses | Slider | 0–500 ms | Off (0 ms) |
| Press and hold delay | Opens **Key press**, showing the current value | n/a | n/a |
| Key size & spacing | Opens **Layout & size** | n/a | n/a |
| Haptics & sound | Opens **Key press** | n/a | n/a |

**Ignore repeated presses** is the on-screen name for what the [overview guide](/wasi-master/wmkeyboard/wiki/Accessibility-‐-Accessibility) calls debouncing. The word "debounce" itself never appears in the app. It discards a second press of the *same* key that lands within the chosen window after the first. Two different keys pressed close together are never affected.

**Key size & spacing** and **Haptics & sound** are plain navigation rows, not settings stored on this screen. They open [Layout & size](/wasi-master/wmkeyboard/wiki/Layout-&-size) and [Key press](/wasi-master/wmkeyboard/wiki/Key-press) respectively.



## Details & edge cases

- **Screen reader default is Explore, not Off.** See the note above. This is the one default on this screen most likely to surprise you.
- **Readable font has no independent default value.** It mirrors whichever font `keyFontId` currently points to, so there's nothing to reset separately from the font itself.
- **The on-screen label for the greyscale colour-vision filter reads "Grey."** The setting's internal name is `GRAYSCALE`, but nothing you see in the app spells it that way.
- **Text size here and the key-preview popup's font scale are two different settings.** Both scale text, but changing one doesn't change the other.
- **Ignore repeated presses only filters a repeat of the same key.** It cannot slow down typing in general by blocking different keys pressed close together.
- **The gesture pass-through service needs Android 11 (API 30).** WM Keyboard's minimum supported version is Android 7.0 (API 24). Anywhere from Android 7 through Android 10 you can still grant the "WM Keyboard gestures" service, but the system call it depends on is unavailable, so the service does nothing. Gestures mode quietly behaves like Explore even with the service on.
- **Icons in settings, Screen transitions, Keyboard test button, Favourites button, Pick pictures with other apps and Sections open at once are settings-app preferences, not keyboard ones.** Nothing you see while typing changes with them.
- **No build differences.** Every setting on this screen, and the pass-through service behind it, works the same in every build.
- **Not in the Play Store build: Gestures.** That build carries no accessibility service, so TalkBack support offers Off, Labels and Explore, and there is no service row. A Gestures choice brought over in a backup shows, and behaves, as Explore. GitHub and F-Droid builds have all four modes.

## Related pages

- [Accessibility overview](/wasi-master/wmkeyboard/wiki/Accessibility-‐-Accessibility): the why behind every option here, plus one-handed and floating-keyboard accommodations that live on the [Layout & size](/wasi-master/wmkeyboard/wiki/Layout-&-size) screen instead.
- [Fonts](/wasi-master/wmkeyboard/wiki/Keyboard-fonts): the full font browser the **Keyboard font** row opens into. **Readable font** is a toggle, not a navigation row, and it writes the same setting without opening anything.
- [Size, position & one-handed use](/wasi-master/wmkeyboard/wiki/Size,-position-&-one‐handed-use): for making the keys themselves bigger, not only their labels.
- [Sound & vibration](/wasi-master/wmkeyboard/wiki/Sound-&-vibration): the destination of the **Haptics & sound** row.
- [Power saving mode](/wasi-master/wmkeyboard/wiki/Power-saving): another path to reduced motion, independent of the toggle on this screen.