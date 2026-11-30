
A plugin is a small Python program that adds a tool to the keyboard. It draws
a panel, reacts when the user presses things, and can type into the app the
user is writing in. With the user's say-so, it can also reach a website or
the user's AI model.

```python title="main.py"
from wm import plugin, ui

state = plugin.state(count=0)


def add():
    state.count += 1


def render():
    with ui.column():
        ui.title(f"Pressed {state.count} times")
        ui.button("Press me", on_click=add, primary=True)
```

That is a whole plugin, apart from a short `plugin.json`. You can write one on
the phone or in the browser, with a live preview beside the code:

**Tools / Plugins / Write a plugin**

## Getting started

- [**Quickstart**](/wasi-master/wmkeyboard/wiki/Quickstart)
  A working plugin in five minutes, then every line explained.
- [**Tutorial**](/wasi-master/wmkeyboard/wiki/Tutorial-a-dictionary-tool)
  Build a dictionary tool step by step: the internet, errors, saved history, a keyword and a setting.
- [**Examples**](/wasi-master/wmkeyboard/wiki/Examples)
  Ten small plugins to copy: a stopwatch, a converter, notes, an AI helper, a game.
- [**Web editor**](/wasi-master/wmkeyboard/wiki/addons/new?type=plugin)
  Write and run a plugin in your browser. Nothing to install.

## Guides

One topic a page, in plain words, with code you can run:

- [Drawing the panel](/wasi-master/wmkeyboard/wiki/Drawing-the-panel): layout, text, inputs, lists, pictures, colours.
- [State and events](/wasi-master/wmkeyboard/wiki/State-and-events): callbacks, `plugin.state`, saving values.
- [Pages, timers and places](/wasi-master/wmkeyboard/wiki/Pages,-timers-and-places): open and close, several pages, timers, tiles and keywords.
- [The internet and AI](/wasi-master/wmkeyboard/wiki/The-internet-and-AI): `http`, API keys, the user's own server, `ai`.
- [Working with text](/wasi-master/wmkeyboard/wiki/Working-with-text): the field, the clipboard, buttons over selected text.
- [Showing files](/wasi-master/wmkeyboard/wiki/Showing-files): previews, thumbnails and syntax colours for the file manager.
- [Saving data and settings](/wasi-master/wmkeyboard/wiki/Saving-data-and-settings): `storage`, `secrets`, a settings page, reminders.
- [Phone features](/wasi-master/wmkeyboard/wiki/Phone-features): vibrate, speak, share, scan, sensors, location, files.
- [Translating your plugin](/wasi-master/wmkeyboard/wiki/Translating-your-plugin): `_()` and a file per language.
- [Testing and debugging](/wasi-master/wmkeyboard/wiki/Testing-and-debugging): the web editor's tabs, the phone, automatic tests.
- [Sharing your plugin](/wasi-master/wmkeyboard/wiki/Sharing-your-plugin): the `.wmplugin` file, updates, addon repositories.

## Reference

- [**API reference**](/wasi-master/wmkeyboard/wiki/API-reference)
  Every module and function in the wm package, with arguments, results and errors.
- [**Permissions**](/wasi-master/wmkeyboard/wiki/Plugins-‐-Permissions)
  What a plugin can ask for, and which permissions stay off until the user allows them.
- [**Security**](/wasi-master/wmkeyboard/wiki/The-plugin-sandbox)
  What the sandbox enforces, how, and where its limits are.
- [**Help and questions**](/wasi-master/wmkeyboard/wiki/Help-and-questions)
  Common questions, every error message, and where to ask.

Plugins written for API 4 keep working. Their pages are the
[classic tutorial](/wasi-master/wmkeyboard/wiki/Classic-tutorial-(API-4)) and the
[classic API reference](/wasi-master/wmkeyboard/wiki/Classic-API-reference-(API-1-to-4)).

## What a plugin can do

- Draw its own panel from the keyboard's widgets, in the user's theme.
- Put text into the app: through an **Insert** button the user presses, or by
  typing with the `field.write` permission.
- Add buttons to the bar over selected text, which turn the selection into
  something else.
- Open from the Plugins tool, its own tool in the toolbox or on the toolbar, a key, the floating box, or a
  keyword like `@define rain`.
- Keep data on the phone, run timers while it is open, and have a settings
  page the app draws.
- Show file types in the keyboard's file manager, draw their pictures in the
  grid, and colour the text of code and config files.
- With the user's permission: reach the websites it lists, ask the user's AI
  model, read the text being written when the user presses something in its
  panel, or read the clipboard.

Each permission is shown before install. The ones that can read the user's
things or send them away are [off until the user turns them on](/wasi-master/wmkeyboard/wiki/Plugins-‐-Permissions#risky-permissions).

## What a plugin cannot do

- **See what you type.** There is no key event API. A plugin cannot observe,
  change or delay a single keystroke going to your app.
- **Read the text you are writing in by itself.** Even with `field.read`
  allowed, a plugin reads the field only while it answers something you did in
  its panel, and never a password field or incognito text.
- **Reach the internet without you.** `network` is off until you allow it, and
  then reaches only the websites the plugin listed. Data saver stops it.
- **Reach Android.** No file paths, no reflection, no other apps. Only the named
  calls in the `wm` package.
- **Run in the background.** A plugin only runs while its panel or floating box
  is open. A reminder is a line of text the app shows; the plugin does not run
  for it.

<details>
<summary><b>These hold for every plugin</b></summary>

No permission gets around them. See [Security](/wasi-master/wmkeyboard/wiki/The-plugin-sandbox) for how they
are enforced, and what the residual risks honestly are.

</details>

Text still gets into a plugin: you type into its box, press the paste button inside it,
or select text and press one of its buttons on the selection bar. Results come
back out when you press **Insert** under a result, or in place of the
selection. Every one of those is a deliberate press, on a control the keyboard
drew.

<details>
<summary><b>Turning plugins on</b></summary>

Plugins are **off until you ask for them**. Turn them on with **Allow
plugins**. The first time, the app fetches the library that runs them, from
Google Play on a Play install and from the project's own data repository
otherwise. Then install one from the Addons screen, or open a `.wmplugin` file:

**Tools / Plugins / Manage plugins**

</details>

## Using your plugins

The **Plugins** tool lists every plugin that has a panel. Tap one to open it.
The tool takes the whole keyboard, the toolbar's rows included, and so does
any plugin whose author made it tall, such as a planner or a form; the back
arrow in the header returns to the keys. A plugin with tabs opens on the tab
you left it on, and an author can give a plugin's icon its own colour.
Each row has more behind it:

- **Hold** a row, or tap its **⋮**, for its options: **Settings and
  permissions**, **Add to toolbar**, **Add to toolbox**, and **Turn off**.
- **Swipe** a row toward the start for the two used most: the toolbar button
  and its settings page.

A plugin's page in settings also lists, under **Files**, the file types it
shows in the [file manager](/wasi-master/wmkeyboard/wiki/File-manager#previews-from-plugins) (and whether
it draws their pictures in the grid) and the ones whose text it colours.

The same list in settings works the same way, except that a hold there
starts picking and the **⋮** holds the options. Its options also include
**Edit the code**, **Delete the stored data** and **Uninstall**, and a swipe
shows the toolbar button, **Turn on** or **Turn off**, and **Uninstall**.
While picking, taps tick plugins, and the bar at the foot exports the ticked
ones into one zip of `.wmplugin` files (their code, assets and translations,
not their stored data) or uninstalls them all. **Install from a file** takes
that zip too: each plugin in it is checked, shows its own permissions and asks
before it goes in.

### A plugin as a tool of its own

Any plugin with a panel can have its own button, like the built-in tools.
Tap the button and the plugin opens at once, without going through the
Plugins list. Pick where it goes on the plugin's page, under **Show as a
tool**: **Panel only**, **Toolbar** or **Toolbox**, and **Second toolbar**
while the [second toolbar](/wasi-master/wmkeyboard/wiki/Appearance#second-toolbar) is
on.

**Tools / Plugins / (a plugin) / Show as a tool**

These buttons are [custom buttons](/wasi-master/wmkeyboard/wiki/Custom-buttons) of the plugin
kind, so you can reorder or remove them there too. Uninstalling a plugin
removes its button.

## Lua plugins were retired

Plugins were written in Lua until version 0.6.6, which replaced Lua with
Python. When you update to 0.6.6, every Lua plugin on the phone is removed,
since nothing is left to run it. The keyboard's plugin list and the Plugins
screen say which ones went.

What each one saved is kept. Install a Python plugin with the same id and its
data comes back as it was. The five demo plugins in the [addon repository](https://github.com/wasi-master/wmkeyboard-addon-repository) (Cipher Tool, UI Kitchen Sink, Todo List, Text Tools and Math Mode) kept their ids in the move, so
installing the Python **Todo List** brings your list back. Only what a plugin
saved with `wm.storage` is kept; its log and any reminders it had set are not.

Data that no plugin has claimed is listed on the Plugins screen, each with a
button to delete it now. Anything still unclaimed 90 days after the update is
deleted on its own.

**Tools / Plugins / Manage plugins**

A Lua plugin file opened after the update is refused with a reason that says it
was written in Lua; [Lua is refused](/wasi-master/wmkeyboard/wiki/Classic-API-reference-(API-1-to-4)#lua-is-refused) has
the exact rule.