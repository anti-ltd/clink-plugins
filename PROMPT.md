# Create a Clink plugin

You are contributing one focused plugin for Clink. Read `README.md`, inspect the existing `Plugins/*.py` files, and inspect `tools/build-manifest.py` before editing. Create or update exactly one plugin file in `Plugins/`.

A plugin is a Python file, `Plugins/<id>.py`, whose file name is its stable id. It starts with a header between two `# ---` lines giving the visible `name`, SF Symbol `icon`, concise `summary`, `version` and `author` as `# key: value` lines, exactly like the existing files, plus `network` (comma-separated host names) only for a plugin whose pages fetch. Everything after the header is the source, which is PyMini (a Python subset) and defines one or more of the hooks: `initial()`, `settings(state)`, `on_action(action, value, state)`, `on_open(state)`, `on_close(state)`, `on_key(key, state)`, `on_word(word, state)`, `on_backspace(state)`, `on_suggestion(word, state)`, `on_language(code, state)`, `on_field(kind, state)`, `on_tick(state)`, `on_swipe(direction, state)` (or `on_swipe(key, direction, state)`), `elements(state)`, `draw(id, state)`, `effects(state)`, `key_styles(state)`, `themes(state)`, `popups(state)`, `animations(state)`, `backgrounds(state)`, `trails(state)`, `layouts(state)`, `haptics(state)`, `hitboxes(state)`, `on_touch(key, x, y, state)`, `suggestions(word, state)`, `correct(word, fix, state)`, `bar_items(state)`, `key_hints(state)` (declarative flick annotations; see On-key flick hints below), `key_art(state)` (a dict from key names to lists of `shape(kind, anchor=, x=, y=, size=, fill=, stroke=, shadow=, opacity=, ...)`, drawn on those keys; the script draws everything, see the README's Key art), `on_event(name, info, state)` (one hook for everything that happens: `shift`, `plane`, `open`, `word`, `field`, and on request `key_down`, `key_up`, `key`, `tick`; key art is re-read after each) and `events(state)` (the names it wants). Every hook takes `state` last. The ones that change something return it; the ones that answer a question (the look hooks, `haptics`, `hitboxes`, `suggestions`, `correct`) return their answer and may change `state` in place.

On Android, **Use system haptics** overrides the custom feels returned by `haptics(state)` with the device’s native keyboard tick. The key-haptics switch still applies. Cursor and explicit gesture haptics remain separate.

The look hooks offer things the app lists under From plugins beside its own choices, using the builders in the README's Looks table: `key_style` (which can draw the whole key with `cap`, `cap_layer` and `gradient`, as in the README's Drawn keys section), `theme`, `popup_style`, `entrance`, `press_animation`, `letter_animation`, `transition`, `background` with `particles`, `trail` with `trail_line`, `trail_stamps` and `trail_head`, and `layout` with `layout_key`. A look is data, never code that runs per frame, and picking one copies it into the person's settings. `haptics` and `hitboxes` return tables keyed by key name (`"a"`, `"space"`, `"delete"`, `"return"`, `"letters"`, `"keys"`) of `feel(...)` or style words and `hitbox(scale=, x=, y=)`; both are read about once a second. `on_touch` runs after every tap, so keep it as cheap as `on_key`. `suggestions` runs when the bar settles and returns a list of words. `bar_items` returns `bar_button(id, name, icon=, title=)` and `bar_knob(id, name, icon=, min=, max=, step=, value=, setting=)` entries for Layout > Top bar; a tap or a released knob calls `on_action(id, value, state)`, and a knob with `setting=` turns that number setting itself. Pets can invoke a `bar_button` using the same `on_action(id, None, state)` callback. The person opens Pets or selects their toolbar pet, then selects When tapped → Plugin, then the offered button. Registered controls are `pet.tap_action` (`none`, `tools`, `aiTools`, `clipboard`, `notepad`, `translate`, `emoji`, `gif`, `calculator`, `conversion`, `dictation`, `handwriting`, `layouts`, `profiles`, `themes`, `replacements`, `textfx`, `extensions`, `customPanels`, `plugin`), `pet.plugin_action` (exact `plugin-id/button-id`), and `pet.top_bar` (Boolean placement; placing it in a bar enables the pet and makes the `none` action open Tools; `pet.enabled` controls the corner pet). The `aiTools` pet action opens a dropdown of enabled AI actions, not the full AI panel. Opening it does not run AI and does not require the AI Tools entry to be enabled in the main Tools menu. iOS selections enter the normal action/result flow; Android selections open the supported Nano action in the foreground writing screen without auto-running it. Missing/disabled/unapproved plugin buttons and knobs cannot run as pet actions. Pet taps retain existing plugin permissions and feature gates; there is no background pet execution or new permission grant. `correct` runs when space ends a word and returns a word, `False` to keep the word as typed, or `None` to leave the keyboard's own fix.

Draw the plugin's controls in `settings(state)` with the panel builders (`vstack`, `hstack`, `text`, `toggle`, `slider`, `stepper`, `segmented`, `button`, `row`, `field`). A plugin can also offer a layout element: `elements(state)` returns `element(id, name, icon=, width=, options=)` entries and `draw(id, state)` returns that element's face, using the display nodes plus `sparkline(values, min=, max=, fill=)`. An element is display-only, redrawn about once a second, and must read at key size. Anything that belongs to the placed key rather than to the whole plugin (12- or 24-hour on a clock, say) is an `option(key, label, choices=[...])` picker or an `option(key, label, default=True/False)` switch listed in `options=`; the editor draws them under that element and `draw(id, options, state)` reads what was picked. Wrap the controls that belong on a native screen in `section(anchor, [...], title=...)`, where the anchor is a settings card id such as `keys.spacebar` or `sound.keysounds` (the full list is on the docs page). The commands a plugin has on top of a panel's are `space_text(text)`, `set_setting(name, value)`, `claim(name)`, `release(name)`, `suggest(words)`, `banner(text)` and `press(key)` (`"space"` or `"delete"`, the keyboard's own keys), `pick_suggestion(slot)` (`"left"`, `"center"` or `"right"`, the chip under that part of the bar), `select(start, end)` (two whole numbers counted in characters from where the selection starts, or the caret when nothing is selected: negative reaches back into `context()["before"]` and `len(context()["selected"])` is the selection's end, so `select(-3, 0)` takes the three characters before the caret and equal values just move it), `select_word()`, `select_all()` (everything `context()` can see; iOS selection creation is not reliable, including Notes: without host selection-extension support these calls leave the text, caret and existing selection unchanged. No claim or Full Access enables missing support. On iOS, use text the person manually selected in the receiving app, and never assume select-then-cut/replace created a highlight; Android uses its native editor selection API), `cut()` (copies the selection and deletes it; needs Clipboard access, and does nothing without a selection) and `open_panel(panel)` (a built-in panel by its Tools id, such as `"layouts"`, `"emoji"` or `"calculator"`, or one of the person's own panels as `"custom:<id>"`, using the Plugin ID set in that panel's editor; only from `on_action`, and a panel that is switched off stays shut); the reads are `stats()` (a dict with `wpm`, `peak_wpm`, `keystrokes`, `words`, `streak`) and `setting(name)`. `setting`, `set_setting`, `claim` and `release` take the same control ids, listed at https://clinkkeys.app/docs/plugins/. A plugin that claims a control must release it when its switch is turned off, and a plugin that changes a setting for a while must put the person's own value back afterwards.

A plugin can add full-screen pages to the app (see the README's Pages section): `pages(state)` returns `page(id, title, icon=, summary=, anchor=, listed=)` entries for every page (`listed=False` for one reached only by `navigate`), `page_view(id, params, state)` returns that page's UI, usually rooted in `screen(children, title=, search=, toolbar=, refresh=)` and built with `grid`, `tile`, `image`, `spinner`, `empty` and `loader` as well as the settings builders, and `on_page(id, params, state)` runs when a page opens. `navigate(page, params)`, `back()`, `open_url(url)`, `install_theme(theme(...), apply=)` and `import_theme(url, format="clink"|"nukey"|"keyboard2")` only work from `on_action`. A plugin that needs the internet lists host names in a `# network:` header line and uses `fetch(id, url, ...)`, which returns nothing; the result arrives in `on_response(id, response, state)`. Keep fetched data in state keys starting with `_`, which are never saved.

For graphs drawn on existing keys, use `graph(values, min=, max=, anchor=, unit=, x=, y=, width=, height=, stroke=, fill=, line_width=, opacity=)`. It returns a list of ordinary shapes; concatenate labels or other artwork and pass the list to `art(...)` or return it for any key from `key_art`. Python chooses the metric and destination. See `Plugins/spacebar-graph.py` for a WPM example that draws only on space. Keep sampling in hooks; `graph` only draws the samples supplied to it.

Keep the plugin small, offline (unless it has pages that declare `network` hosts) and deterministic. `on_key` runs on every keystroke, so keep that hook cheap or leave it out, and prefer `on_word` when a word at a time is enough. `on_swipe` gets `"left"`, `"right"`, `"up"`, `"up_left"` or `"up_right"` for a flick on the letters, only while swipe typing is off, so a plugin that relies on it turns `gestures.swipe` off with `set_setting` (and `gestures.predictive_flick` too if it uses upward flicks) and restores the person's values when switched off; it must call nothing when it has nothing to do, because a flick no plugin acts on stays an ordinary keystroke. Declare it as `on_swipe(key, direction, state)` instead to be told which key the flick started on, as a lowercase letter (the spelling `on_touch` and `key_art` use), so one hook can give each letter its own gesture. Inside `on_swipe`, the prospective letter has not been inserted and `context()` sees the original selection; queued commands consume the held tap without replacing that selection, so `copy(context()["selected"])`, `cut()` and `insert(...)` act on what the person had selected; guard each branch on there being something to act on, so a flick with nothing to do stays a keystroke. Ordinary flicks start on letter keys; delete and return retain their native gestures — and there is no downward direction, because a downward drag is the quick accent's. `on_tick` runs once a second with no keystroke behind it; use it only for something that has to change while nobody is typing, and keep it just as cheap. Use no imports beyond `math`, `random`, `time`, `json` and `re`; never `open`, `eval`, `exec`, `compile` or names with double underscores. Treat everything it inserts as user-facing text and preserve Unicode.

Use a unique id and a descriptive kebab-case filename. Check that the header is complete and think through the empty, first-word and long-session cases. Then run:

```sh
python3 tools/build-manifest.py
```

It packs the plugin into `build/` (which is not committed) and stops with the file and line if the header is wrong. Include the regenerated `manifest.json` if changed. Do not alter the release workflow or the source policy. Finish by explaining which hooks the plugin defines, what it puts on the keyboard, and the checks performed.


### On-key flick hints

`key_hints(state)` returns a dictionary of lowercase key names to `key_hint(...)`
or a list of up to five hints. `letters` and `keys` are fallbacks. This is a
pure provider: it declares annotations and never runs the actions to discover them.
A plugin must also define `on_swipe` and have Typing data access; its hints hide
while swipe typing is enabled. Only letter keys show these annotations.

```python
def initial():
    return {"hints": True, "style": "capsule", "position": "top_left"}

def key_hints(state):
    return {"c": key_hint("Copy", direction="left", style=state["style"],
                          position=state["position"], visible=state["hints"])}

def on_swipe(key, direction, state):
    if key == "c" and direction == "left":
        copy(context()["selected"])
    return state
```

`text` defaults to empty (an arrow only); up to 40 characters are fitted to the key.
`direction`: `left`, `right`, `up`, `up_left`, `up_right` (default `up`).
`style`: `plain` (text), `symbol` (arrow and text), `capsule` (arrow and text
inside a capsule, default). `position`: `top_left`, `top`, `top_right` (default),
`bottom_left`, `bottom`, `bottom_right`; these are physical positions, also in RTL.
`visible=False` or an empty list explicitly suppresses a key's fallback. The
highest priority plugin owns a given key's hints. Give different directions
different positions to avoid overlap. Native predictive flick owns the upward
hint when that key has an assigned suggestion.

Expose visibility, style and position in `settings(state)` and update them in
`on_action`; the hints refresh from that state. Hooks/events/ticks refresh them
alongside key artwork. Disabling the plugin clears its hints. Hints never create
hit targets or alter tap/flick behavior.

Predictive flick uses the same styles through
`settings.predictiveFlickHintStyle` (`plain`, `symbol`, `capsule`), retains its word
in every style, and keeps the existing `settings.predictiveFlickSuggestionPosition`
(`off` hides) and `settings.predictiveFlickSuggestionsSeparate` controls.


### Direct native tool functions

These commands execute in the keyboard; app editors only log them.
The existing `on_action`, `on_key`, `on_touch` and `on_swipe` hooks can call
`translate(language)`, `ai_tools(action)`, `clipboard_copy(item)` and
`clipboard_paste(item)`. These are commands returning `None`, never result text.
They install no bindings; add a binding only when requested. Lifecycle, timer,
`on_event`, automation and rendering hooks cannot invoke them.

`translate("en")` takes an enabled Translate target's BCP-47 ID. `ur` selects
Urdu script and `ur-Latn` selects Roman Urdu (Latin letters); both require AI
translation on iOS. Android supports `ur` offline and both scripts through an
downloaded Gemma or an explicitly configured cloud provider with AI translation enabled; `ur-Latn`
requires AI. The selected model must support Urdu. `ai_tools`
takes an enabled built-in ID (`proofread`, `rewrite`, `paraphrase`, `grammar`,
`shorten`, `expand`, `summarize`, `tone_casual`, `tone_professional`,
`tone_friendly`, `tone_confident`, `emojify`, `reply`) or the exact installed
custom action ID, preserving user prompt overrides and provider selection.
`polish` aliases `rewrite`; `fun` is not a built-in ID. Never invent a custom ID.
On Android, writing with Gemini Nano, downloaded Gemma or a configured cloud provider uses the foreground Clink screen and does not implement
`ai_tools(action)` or custom prompts. `open_panel("ai")` opens the enabled launcher;
the person must open Clink, choose an action, then copy or explicitly return the result.
Do not promise automatic AI replacement from an Android plugin.
Both act on the selection, otherwise the visible document. Their native progress
and errors remain visible, but successful transforms replace the captured text
automatically and compose AI actions insert. A changed field/text, dismissed
operation, revoked approval or lost entitlement prevents delayed application.

Clipboard item numbers start at 1 in the full saved history (pinned first), not a
filtered group. Copy copies text/original image data; paste inserts text or copies
an image for manual paste, honoring native delete/close preferences. Missing or
disabled targets do nothing. All functions require Pro, enabled plugins and the
enabled target tool. AI/Translate require Typing data; clipboard functions require
Clipboard access plus Full Access. Clipboard variables in AI prompts need the
Clipboard grant. Native provider setup, Pro and Full Access gates still apply.
Never enable or emulate a locked tool to evade its gate.

## Exported artifact APIs

An installed custom panel, Python action or plugin can publish named functions.
Declare the names in `api_exports` and implement `on_api(name, arguments)`:

```python
api_exports = ["uppercase", "type_uppercase"]

def on_api(name, arguments):
    result = arguments["text"].upper()
    if name == "type_uppercase":
        insert(result)
    return {"text": result}
```

A panel still supplies its normal `view(state)` and an action its `transform(text)`.
A plugin can consist solely of exports. Exports are opt-in: declaring `on_api`
without a valid list does not expose anything, and callers cannot invoke private
hooks. Names are unique ASCII letters, digits, `_` or `-`, do not start with `_`,
and are at most 64 bytes (1–32 exports per artifact).

A calling plugin uses `call_api(target, function, arguments)` from an existing
`on_action`, `on_key`, `on_touch` or `on_swipe` handler. All arguments are positional;
the third argument is an optional dictionary, defaulting to `{}`. The return value
is `{"ok": True, "value": ..., "error": ""}` on success or
`{"ok": False, "value": None, "error": "code"}` on failure. Check `ok` before using
`value`. Returning text does not insert it; an export can return data, queue an
operation, or do both. This API creates no bindings.

Targets are `panel:<handle>` (the panel's Plugin ID), `action:<installed-id>`
(the Python action's ID in its exported `.clinkext` file), or
`plugin:<installed-id>` (the installed plugin ID, which may differ from its
repository package ID). Take the exact ID from the user or configuration; display
names are not IDs. Reimporting an action creates a new installed ID. Missing,
ambiguous, disabled or unapproved targets fail closed. The target's feature must
be enabled, and Clink Pro is checked for each call. App editors return
`unavailable`; they do not execute installed exports.

Every export runs in a fresh isolated module. It receives explicit arguments,
not the target's saved state or the caller's state. It does not run `initial` or
`on_open`; `context`, stats and settings have no live data. Module globals reset
on each invocation. There is no network access or nested API resolver. This keeps
another artifact's retained private data out of a call. Pass required input in
`arguments` and return changed data to the caller.

Values must be JSON data: `None`, booleans, finite numbers, strings, lists and
dictionaries with string keys. Arguments and results are copied, limited to 64 KB,
16 levels and 4096 nodes. Cyclic values are rejected. Each hook can make at most
eight calls; each export's loader and handler have a 20,000-step/20ms budget.

Exports may queue `insert`, `backspace`, `delete_word`, `replace`, `move_cursor`,
`copy` and `haptic`. Plugin exports may also queue the native tool functions
`translate`, `ai_tools`, `clipboard_copy` and `clipboard_paste`. The batch is
limited to 16 effects and 64 KB. Operations retain the caller's and target's grants;
clipboard effects also require iOS Full Access. Native tool availability, provider
setup and Pro checks still apply. Exports cannot change settings, navigate, open
panels, run automations or delegate further API calls.

A failed export, invalid result or denied effect discards that export's entire
batch. Successful operations join the caller's command queue, so a subsequent
caller error discards them too. Swipe effects run after the host consumes the held tap. Never backspace to
remove its landing letter; the original selection remains available. `ok` confirms successful computation and accepted operations;
it does not report completion of asynchronous AI or Translate work.

Failure codes: `unavailable`, `input_required`, `call_limit`, `invalid_arguments`,
`load_failed`, `not_exported`, `execution_failed`, `invalid_result`, `effect_limit`,
`effect_denied`. Invalid `call_api` argument shapes raise a script error.

Vietnamese input controls: `settings.vietnameseQuickWEnabled` is an opt-in boolean for the Telex `w → ư` shortcut (`tw → tư`, `nhw → như`, `ww → w`). It takes priority over initial teencode `w`; leave it false to type `was → wá` with `settings.vietnameseTeencodeEnabled` true. The z/k chat spellings still work with both switches enabled. Composition requires Vietnamese to be the sole active typing language.

Tools menu layout shortcuts: settings.oneHandedInToolsMenu, settings.splitKeyboardInToolsMenu and settings.numberRowInToolsMenu are opt-in booleans that show immediate layout toggles in the Tools menu, independently of layout.one_handed, layout.split and layout.number_row. They do not turn the layout features on. The shortcuts return to the keys after toggling; one-handed retains the selected side. Form hides the one-handed and split shortcuts; non-text layouts hide the number-row shortcut. These shortcuts are not open_panel targets.

Paired theme imports: `import_theme(..., format="clink")` accepts a theme document with `pairedVariants`: exactly two complete, non-nested theme documents, one `isDark: false` and one `isDark: true`. The parent holds the shared design and single library identity. Automatic appearance selects the matching variant. Preserve `pairedOverrides` from exports: its light/dark arrays record customized field paths; when omitted, Clink infers them from variant differences. These are theme document fields, not `theme(...)` builder arguments.

Space-bar gestures: `space_swipes(state)` is a command-free provider returning a list of `left`, `right`, `up`, `up_left`, `up_right`. It requires Typing data access and `on_swipe(key, direction, state)`; only opted-in plugins receive `key="space"`. These flicks also work while searching for emoji; a language switch preserves the query and keeps search open. When any direction is selected, the first 200 ms after touch-down are reserved for a quick flick. Beyond 36 points, the first selected direction reached within that window fires once, including diagonal starts. After 200 ms, an unconsumed touch becomes native cursor control, respecting a longer cursor activation delay. Sustained dragging needs no stationary hold first. An unselected quick flick inserts nothing; continuing the drag after the window moves the cursor. A consumed language flick cannot move the cursor during that touch. With no selected directions, native cursor timing is unchanged. An active cursor drag and iOS Shift selection retain native behavior. Queue nothing to decline. A tap still inserts a space on release, so a space flick has no provisional letter to undo. `setting("settings.keyboardLanguages")` gives enabled language IDs in order. Use `set_setting("language", code)` for an enabled ID and its assigned layout; preserve the person’s Language Mode unless they ask to change it. Force a temporary language badge using `space_language_text(code)` on open and language changes, then clear with `None` on close; this overrides a hidden native badge without changing the saved preference. Never issue commands from `space_swipes`.

For a preferred starting language, call `set_setting("language", code)` from `on_open(state)` only, choosing an enabled ID from `setting("settings.keyboardLanguages")`. The host opens an unchanged runtime once per keyboard appearance, not for ordinary settings or manual-language reloads. Do not force the language in `on_language`, `on_key` or `on_tick`: manual language switching must remain available until the next opening.

Glyph sizing: `keys.glyph_scale` (letters) and `settings.longPressGlyphScale` (long-press hints) accept 0.5–1.4 in steps of 0.05, with a default of 1.0. The letter size is a default: a theme document may override it with `keyGlyphScale` (0.5–1.4); null or omission inherits the keyboard setting. `keyPaint[keyID].keyGlyphScale` and `groupPaint[group].keyGlyphScale` use the same 0.5–1.4 range. A key overrides its group, then the theme and keyboard default; null or omission restores inheritance. This scales the existing label size, including custom-layout and number-row sizing, and transfers with the theme and paired appearances. It is a document field, not a `theme(...)` builder argument. Canvas paint also accepts `fontPostScriptName` for an already installed library font. It takes precedence over `fontDesign`; a built-in `fontDesign` without a name overrides an inherited library font. Omit both to inherit the group/theme. Font files are not embedded, and locally created font names are removed on export. Missing files use a fallback. Hint size stays keyboard-wide. `layout.scrollable_toolbar` is on by default and scrolls overflowing toolbar buttons independently of scrollable suggestions. `keys.flick_uppercase` is opt-in; explicit hold actions and predictive flicks take priority. `keys.height` accepts 16–120 points in steps of 1 (default 45), without requiring membership. `keys.landscape_size` is on by default and enables separate `keys.landscape_height` (16–120, default 28) and `keys.landscape_width` (0.2–1, default 1). Rotation preserves portrait dimensions and the theme. With `keys.landscape_size` off, landscape phones cap key height at 28 points, preserving shorter saved heights; tablets retain portrait sizing. Active automation rules can override the projected dimensions.

Punctuation controls: `text.space_after_punctuation` opts into a space after prose punctuation; `text.punctuation_spacing` removes a preceding space, and `text.double_space_period` controls two Space presses. These are independent Boolean controls. `settings.topBarRowSpacing` accepts 0–20 points, `settings.oneHandedEmojiCount` accepts Auto (0) or an even count from 2–12, and `settings.oneHandedEmojiScale` accepts 0.5–2.0. `layout.one_handed_glyph_scale` accepts 0.5–1.4 (default 0.82); it controls key glyphs independently of `layout.one_handed_width` while Scale spacing and glyphs is on.

Theme document preview placement: `import_theme(..., format="clink")` accepts `longPressPreviewPosition` (`topLeading|top|topTrailing|leading|center|trailing|bottomLeading|bottom|bottomTrailing|custom`) and `longPressPreviewCustomPosition` (`{"x": 0.5, "y": 0.5}`, normalized 0...1). Omit the position to inherit the main long-press preview setting. The same fields inside `keyPaint[keyID]` or `groupPaint[group]` override only that key or group; omit both there to inherit its group or theme placement. They move the small hold hint independently of `glyphPosition` and `glyphCustomPosition`. These fields never enable previews; `keys.long_press_hint` controls visibility. They are document fields, not `theme(...)` builder arguments.

Backspace gestures: `gestures.character_delete` is a Boolean, default `False`; with `gestures.swipe_delete` enabled, it deletes one extended grapheme per drag step instead of a word. Dragging right before release restores removed chunks. `gestures.shift_delete_forward` is a Boolean, default `False`; it makes a physically held Shift plus Backspace delete after the caret, with selected text first. Sticky Shift and Caps Lock do not activate it. On iOS, the host must expose surrounding text and confirm the caret move; otherwise the action leaves the text unchanged. Both controls work in live keyboards and previews. Read with `setting(id)` and write with `set_setting(id, value)`.

Toolbar visibility: `setting("settings.toolsHiddenFromToolbar")` is a list of tool IDs hidden from the resting toolbar (AI uses `ai`). `set_setting("settings.toolsHiddenFromToolbar", ids)` changes only this extra filter; `[]` restores the default. It does not enable tools, change Tools menu visibility, or change when toolbar icons appear.

Lighting paint targets: people can combine Faces, Letters, Glow, Bar and Two-tone in Effects > Paints. Two-tone lights opposite key corners from the selected color source: Spectrum and effect palettes animate both tones half a palette cycle apart, theme colors use opposing hues, and Custom exposes Light color and Secondary color. It works with plugin effects; do not invent target or secondary-color arguments for `light_effect(...)` or `light_layer(...)`.

The `pet.species` control includes `android`, the green Android pet. It renders on Android, in debug builds, or on iOS with verified private-account pairing to an Android device. The `apple` choice is the silver Apple pet: it renders on iOS, or on Android with a verified Apple device paired to the same private account. A website link alone does not qualify. A setting write or imported profile never grants platform pet access: ineligible devices show Blob. Normal Pets feature access still applies.

Plugin suggestions from `suggestions(word, state)` and `suggest(words)` also appear in the Chinese candidate rail. During composition, the leading native conversion stays first. Choosing a plugin completion ends composition and follows the ordinary word-completion behavior; native candidates keep partial-conversion behavior.

Key surfaces: `key_style(..., material="3d", variant="retro", surface="gloss")` combines a key style with a surface. `surface` accepts `normal`, `gloss`, `grain`, or `glass` on every style and finish. It takes precedence over the supported legacy `glass` Boolean; omit both to keep the current surface. Imported Clink theme documents use `keySurfaceMaterial` for the same choice, including within `keyPaint` and `groupPaint`; when absent, existing `liquidGlass` and legacy 3D glass flags keep their original appearance.

Retro finishes: `key_style(..., material="3d", variant="retro", retro_finish="soft", surface="grain")` uses a narrower bevel, flatter face and tighter shadows. `retro_finish` accepts `classic` or `soft`; omitting it preserves the current finish. Imported theme documents use `retroFinish`, including in `keyPaint` and `groupPaint`. An absent theme field keeps Classic Retro. Finish and surface material are independent.

Material tuning: `key_style(...)` accepts `grain_density` (0...1), `grain_size` (0.25...2 points), `grain_strength` (0...0.3), `gloss_strength` (0...1) and `gloss_spread` (0.1...0.9). Omit a field to keep the current value. Theme documents and Canvas paint use `grainDensity`, `grainSize`, `grainStrength`, `glossStrength` and `glossSpread`; absent theme values default to 1, 0.5, 0.025, 1 and 0.42 respectively. These tune appearance only.

Relief keys: `key_style(..., material="3d", variant="bevel", bevel_inset=True, bevel_depth=4, bevel_light_angle=315)`. Bevel follows the key contour; bevel_inset=false (default) raises the face, true recesses it. bevel_depth is 0...8 (default 3), bevel_light_angle defaults to 315 degrees. Neumorphic pairs soft light/dark shadows and becomes inset when pressed; neumorphic_depth is 0...8 (3), neumorphic_light_angle is degrees (315), neumorphic_softness is 0...12 (6), neumorphic_strength is 0...1 (0.7). Neowriter has an outer rim, colored ring and recessed face following the current shape; neowriter_rim_width is 0...8 (3), neowriter_ring_width is 0...6 (2), neowriter_ring_inset is 0...8 (2) and moves the ring inward independently of rim width and face depth, neowriter_depth is 0...8 (3), neowriter_light_angle is degrees (315), neowriter_softness is 0...12 (2), neowriter_strength is 0...1 (0.7). neowriter_rim_color and neowriter_ring_color accept #RRGGBB strings. Relief angles wrap with 0=top and 90=right. Omitted controls preserve their independent values. Surface finishes remain independent. Bubble uses `key_style(..., material="bubble")` for a softly inflated face, clear-looking rim and curved reflections in the theme’s colors, following the selected key shape. For pill-shaped keys, set `keyCapShape: "capsule"` in the theme document. Theme documents use `material: "bubble"` for Bubble, or `material: "3d"` with `threeDVariant: "bevel"`, `"neumorphic"` or `"neowriter"` and camelCase control fields, including per-key/group paint. Theme color fields are RGBA objects.

Brick keys: `key_style(..., material="3d", variant="brick")` selects a molded phone-keypad crown with a dark socket rim. It supports every keyboard layout, including T9; use `shape="capsule"` for classic rounded phone keys. The normal, gloss, grain and glass surfaces remain independent. Theme documents use `threeDVariant: "brick"`.

The Tools button style control `settings.toolsButtonStyle` accepts `plain`, `flat`, `realistic`, `mechanical`, `transparent` and `dots`. The dot matrix plays a brief opening wave using the theme accent. `settings.toolsButtonTypingReaction` is a Boolean, off by default, enabling subtle typing pulses with the dots style. Reduced motion disables moving waves. Restore the person’s original choices when a temporary effect ends.

The `text.suggestions_height` setting accepts 24–56 points in steps of 1 (default 38). Ribbon suggestions keep their three-line minimum height without replacing the saved value.

### Pet dropdown menus

Return `pet_menu(id, name, items, icon="...")` from `bar_items(state)` to offer a named pet menu. `items` is a flat list of at most 32 `bar_button(id, name, icon="...")` nodes. Use unique child IDs across the plugin. The person selects it in Pets → When tapped → Plugin, including the shared top-bar Pet inspector. Menus do not appear in the toolbar item picker. Opening a menu is read-only; a child tap dispatches `on_action(child_id, None, state)` with existing permissions. Knobs and nested menus are unsupported. Disabled plugins and stale/removed menu items cannot execute.

Pet built-in actions also include Clipboard, Notepad, Translate, Emoji, GIFs, Calculator, Conversion, Dictation, Handwriting, Layouts, Profiles, Themes, Replacements, Text FX, Actions and Panels. Clipboard shows up to eight saved text entries plus the full tool, without reading the system clipboard on open. Other shortcuts retain the native tool's enable and access checks.

Theme documents accepted by `import_theme` may set `keyCapShape` in `keyPaint` or `groupPaint`, using the theme shape values. Omit it to inherit. `rect` uses the independent `cornerRadius` paint; `circle` and `capsule` ignore corner radius. Circle and Capsule follow the full key width and height. Use rect for rounding controlled by Keys settings. These overrides do not change the shared row layout or fan.

`theme_card(title, document, format="clink", photo_url="", label="Download", action="get", value=id)` is an app-page builder for a read-only native keyboard preview with a reserved two-line title and accessible icon-only download control. `document` is a Clink or Keyboard2 (`format="keyboard2"`) document dict up to 256 KiB, not `theme(...)`. Embedded photos and local image references are rejected; optional `photo_url` must use HTTPS on an approved declared host. Localize `label`. The card saves nothing: handle its action with `import_theme(...)` from `on_action`.

The registered `settings.hitboxScale` control accepts 0.5–1.2 in 0.05 steps (default 1). This changes touch targets without resizing the visible keys.

Liquid Glass popup merging: `setting("settings.glassPopupMerge")` and `set_setting("settings.glassPopupMerge", True/False)` read and change the opt-in popup merge control (default False). Flat Liquid Glass floating and balloon key popups join the keys behind them on iOS 26+ and Android; long-press choices and custom painted popup bodies stay separate. Enabling this uses whole-keyboard merging without changing the stored `settings.glassPerRowMerge` preference.

Canvas action labels: imported theme documents accept `actionGlyphs` inside `keyPaint[keyID]` or `groupPaint[group]`, keyed by `return|go|search|send|done|next|previous|continue|join|route|emergency`. Each entry is `{"text":"Find","symbol":false}` (32-character caption) or a symbol name with `symbol:true` (80 characters). Omitted states inherit; empty captions remove the override. These change recognized Return-key appearances only, preserve the actual host action, and leave custom Android host labels intact. They survive sharing and paired appearances; they are not `theme(...)` builder arguments.

Top bar is a standalone page under Keyboard (`clink://settings/topBar`). Its item lists (`settings.topBarItems` and `settings.extraTopBars[].items`) also accept `tool:<panel-id>`: use the same built-in IDs as panel keys, or `tool:customPanel:<installed-panel-id>` for an installed custom panel. Keep `menu`, `suggestions` and existing action strings unchanged. App-builder placement enables the tool; raw settings writes must enable it separately. Tool shortcuts ignore Tools-menu visibility but still require the tool to be enabled and retain platform, permission and membership checks. Missing or disabled custom panels do not run.

Built-in top-bar shortcut finishes use `set_setting("settings.topBarActionLooks", {...})`: map `split`, `oneHanded`, `dismiss`, `openClink` or `automations` to `ring` (Icon), `flat`, `realistic`, `mechanical` or `transparent`. This changes appearance only. Keep the original action IDs in `settings.topBarItems` and `settings.extraTopBars`; do not replace them with plugin controls. Missing or unknown finishes use Icon. Dismiss/Open Clink remain momentary actions, while Split/One-handed reflect their settings.

`settings.toolsButtonResize` enables vertical dragging of the Tools button to resize the keyboard. It defaults off. Also enable `settings.activateWithIcon` so the handle is visible.

Android alone supports the built-in `floating` top-bar action and its optional finish in `topBarActionLooks`. It toggles the movable keyboard window. The `androidFloatingKeyboard` and `androidFloatingInToolsMenu` profile fields default to false, are retained but ignored by iOS, and are not registered `set_setting` controls. The latter only exposes an immediate toggle in the Android Tools menu, independently of toolbar visibility and floating mode; floating is not an `open_panel` target. Window position and width stay on the device rather than in exported profiles.

Native theme documents may use `backgroundEffect.style: "engine"` for Clink’s original mechanical gear train. Typing accelerates the movement and it coasts to rest afterwards; `reactive: false` keeps it still. Use translucent key fills, and keep the user’s Background effects and motion preferences. This is a theme-document effect, not a `theme(...)` or particle-builder argument.

Seasonal cosmetics: Clinkmas 2026 backgrounds `fairyLights`, `frostwork`, `baubleBallet`, `ribbonDance`, `snowGlobe`, `giftParade` and `midnightDelivery` require their matching gift to have been collected on this installation. Imports, plugins and profiles cannot grant them. Native `backgroundEffect.style: "spiders"` requires an existing Halloween gift claim. Imports and plugins cannot grant seasonal access. The six Events Halloween theme pairs remain free for everyone and do not require this claim.

The Spiders backdrop reacts to typing pace with more descending spiders and faster movement, easing back when typing pauses. It respects the existing reaction, density, speed and motion settings.


Swipe composition control: `gestures.swipe_commit_on_space` is a boolean, default false. It keeps taps and glides in one provisional word across finger lifts until a typed delimiter, suppressing automatic spacing and glide-through-Space commits. `gestures.swipe_space_commit` remains the separate glide-into-Space option.

Native `.clinktheme` documents may set `keyGlow: {color: {r,g,b,a}, intensity: 0...1, pressIntensity: 0...1}`. Color defaults to the theme accent. Intensity is steady at rest; pressIntensity is total brightness while held, never below the resting level. Explicit zeroes disable legacy press glow. Glow illuminates key edges and legends across styles (legends only for capless keys). Set the same complete keyGlow object in keyPaint or groupPaint for Canvas overrides; key overrides group, then theme, omission inherits, and explicit zero disables. Glow travels with light/dark appearances and respects device power, thermal and memory limits. This is a native document field, not a `theme(...)` builder argument.


Native theme customization: imported theme documents own an `effects` object with optional `lighting` (a native KeyLighting document, for example `{"style":"ripple"}`), `reactions` (the bounded native schema below), `material` (`kind: clay`, strength/spread 0–1, recovery 0.2–4 seconds, respondsToTouches, ageing, frozen, resetID), `background` (a native BackgroundEffect document), `backgroundEnabled` and `backgroundVisible`. Nil layers explicitly disable them. This complete look travels with theme files and paired appearances. Legacy water/phosphor material values migrate to ripple/reactive lighting; do not author a duplicate material ripple. Legacy top-level livingMaterial/backgroundEffect remain readable. These are native document fields, not `theme(...)` arguments. Local wear is never exported. Imported layout documents may set `sculpt` with `curves` (`r0` etc. or `bottom`, −0.25–0.25), `widths` (`r0-0` etc., 0.6–1.8), `spacing` (0–12 points), `split` (0–0.18), and `spaceOffset` (−0.2–0.2). It affects letter geometry with Form off, including native touch targets.

Portable themes store these rules in `effects.reactions`; compatibility settings writes adjust the selected theme. `settings.keyboardReactions` accepts at most eight native visual rules with stable UUID `id`, `enabled`, `trigger` (`press`, `release`, `hold`, `swipe`, `pace`), `response` (`glow`, `color`, `ripple`, `material`), `target` (`key`, `neighbours`, `keyboard`), `source` (`any`, `shift`, `space`, `delete`, `returnKey`), `strength` (0–1), `recovery` (0.2–4 seconds), `threshold` (0.15–2 seconds for hold, 1–12 taps/second for pace), and optional `color` RGBA. Effects membership applies. These reactions never alter input or record text; holds fade on release and cancellation does not trigger release. Use the native model, never a per-frame plugin timer or setting write. A reaction cannot move hit targets during typing.

Layout keys also accept `control`, `command`, `option`, `fn` and `escape` actions. A modifier tap applies to the next text key, double-tap latches it, and another tap releases it. User-defined combinations in Macros > Shortcuts take priority and can invoke an editing action or a macro; custom macro execution still requires membership. When no custom combination matches, Android sends modified native key events when supported by the host app. iOS uses Clink editing shortcuts; Terminal layouts encode Control/Option as terminal sequences. `escape` inserts U+001B. `fn` opens Symbols for one key or until released when latched; it is not a hardware Fn event. Macro definitions and personal fields belong to the Macros UI, with no script command for reading or executing them.

`open_panel("macroLibrary")` opens the keyboard’s Macros browser on iOS and Android. Opening it does not run anything: the person chooses a free starter or saved macro and answers its prompts before insertion. Custom macro execution retains its membership requirement. The profile field `macroLibraryEnabled` defaults to true independently of Clipboard; it is not a registered `set_setting` control.

Sticker keycaps: `key_style(..., material="stickers")` peels a corner while the key is held. Canvas sticker artwork takes the peel when present.

Terminal keycaps: `key_style(..., material="terminal")` draws open square brackets around each legend using its resolved text colour, with a subtle press tint. Choose a monospaced theme font independently. Theme documents accept `material: "terminal"` at the theme, groupPaint and keyPaint levels; the style survives import/export and paired appearances.

Terminal Glitch: `terminal_glitch` on `key_style` accepts 0...1 (default 0). Theme documents use `terminalGlitch` at theme, groupPaint and keyPaint levels. It adds stretched bracket strokes, torn bands, ink grain and accent-colour trails on the pressed key. Resting brackets stay clean, without an idle animation. Zero gives clean brackets.

The boolean controls `settings.swipeDeleteHaptic` and `settings.clipboardAutomaticGroups` change delete-swipe vibration independently of keypress haptics, and automatic content-type groups in the keyboard clipboard, respectively. Hiding automatic groups does not move or delete clips or hide user-created groups.

Native custom-key hold order is edited in Clink under Hold bar → Reorder. Saved native keys may carry `holdBarOrder` and `shiftHoldBarOrder` arrays, which only reorder available entries and cannot add actions. These are not `layout_key` builder arguments; do not invent a script setter for them.

### Instrument finishes

The Instrument key style accepts `instrument_lamp(key, on)`,
`instrument_readout(key, text)`, `instrument_dial(key, value)`,
`instrument_meter(level)` and `instrument_toggle(key, on)`. They update
session-only visual state on every Instrument finish; they do not change the
saved theme. Other styles show no effect. Address a lowercased character or
`space`, `shift`, `delete`, `return`, `globe`, `123`. Pass `None` to restore the
key's normal behavior. Readouts keep at most 24 characters; at most 64 keys
can hold overrides. Dial and meter values are clamped to 0...1 and quantized
to 32 and 12 steps respectively. Call only when a value changes. For live
typing values, select the typing hooks and obtain the required Typing data
permission. Readout and Nixie display text; Dial moves pointers; Meter moves
its space-bar gauge; Button and Hi-Fi have lamps; Toggle latches its rocker.
Select the finish for the desired primary display. Automations may issue
these visual commands through an approved plugin's `on_automation` hook.

Quick Actions is on by default and free. `set_setting("text.quick_actions", false)` hides contextual toolbar offers; true enables them. This only changes visibility; it never runs an action. iOS needs Full Access and reviews events/reminders in Clink; Android offers available system actions. Email addresses and web links open a composer or browser after a tap. English opening commands such as `Text +44 20 7946 0958`, `Directions to King's Cross` and `Map: British Museum` offer message drafts, routes and place searches on both platforms. Messages and emails are never sent automatically. Android has local fallbacks for these entities and commands when its text classifier is unavailable. The built-in Shorten action is free, with provider setup and device permissions still required. It does not unlock other AI Tools or custom instructions.

`open_panel("stickerPicker")` opens the free KLIPY PNG Sticker tool on iOS and Android. Enable it with `set_setting("tools.sticker_picker", True)`; its profile field is `stickerPickerEnabled` (default false). It is independent of decorative keyboard stickers and GIF favorites. Opening it does not choose or send an image. The person chooses a sticker; iOS copies the PNG for pasting and requires Full Access, while Android inserts it into compatible editors or copies it for pasting.

### Sidekick

Sidekick requires Clink Pro on both platforms; Always on and every activation route respect that gate. The internal `sidekickEnabled` capability flag is not an automation control. Keys & toolbar > Sidekick configures a separate workspace beside the typing keyboard. Toolbar documents may place `tool:sidekick`; this is a workspace toggle, not an `open_panel` target. Its native settings are `sidekickAlwaysOn` (false), `sidekickInToolsMenu` (true), `sidekickSide` (`left` or `right`), and `sidekickSentenceSuggestions` (true). These are not layout-builder arguments. `sidekickPresentation` accepts `automatic` (default), `slide`, or `sideBySide`. Automatic keeps both panes usable in landscape and on unfolded displays at least 600 points/dp wide; narrow portrait clamshells slide. Slide always moves the full-width keyboard aside until its exposed edge is tapped. Side by side always keeps both panes usable. Tool permissions and membership checks still apply. Sidekick hosts tools and sentence suggestions, not custom layouts. Sidekick navigation must not change the primary typing layout.

The five Sidekick preferences are registered `setting`/`set_setting` controls with the `settings.` prefix. Sidekick uses the enabled Tools-menu entries in the same order, including available custom tools, excluding layout toggles and Sidekick itself. There is no separate tool selection. The legacy `sidekickTools` field is retained for import compatibility but ignored by Sidekick and is not an automation control. The legacy `sidekickLayoutID` field is retained for import compatibility but ignored by Sidekick and is not an automation control. Menu visibility is independent of the toolbar shortcut and Always on.

On iOS, `open_panel("keyboardSwitcher")` opens the system keyboard-switch control. The person taps for the next enabled keyboard or holds to choose. It cannot enumerate keyboards, select a named keyboard, or open the system list programmatically. `tools.keyboard_switcher` controls `keyboardSwitcherEnabled` (default true). Android preserves the field but does not use it; this panel ID is iOS-only.
