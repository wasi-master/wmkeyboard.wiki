


<div class="wm-stats not-content">
	<a href="/languages/overview/"><strong>352</strong> languages</a>
	<a href="/languages/custom-layouts/"><strong>1,274</strong> layouts</a>
	<a href="/languages/dictionaries/"><strong>333</strong> wordlists</a>
	<a href="/tools/overview/"><strong>63</strong> toolbar tools</a>
	<a href="/tools/whisper/"><strong>29</strong> Whisper models</a>
	<a href="/tools/ai/"><strong>8</strong> local LLMs</a>
</div>

<p class="wm-kicker">The short version</p>

## Why WM Keyboard

<CardGrid>
	<Card title="Offline first" icon="padlock">
		Dictionaries, prediction, autocorrect, transliteration and emoji search all run on
		device. No telemetry, no cloud round-trips. The network is opt-in, one tool at a time.
	</Card>
	<Card title="350+ languages" icon="translate">
		You start in the languages your phone is already set to. Avro-style Bangla phonetic
		typing, CJK input and downloadable dictionaries for 330+ languages are all here, plus
		musical notation, braille chording and Morse.
	</Card>
	<Card title="A real tool belt" icon="setting">
		Clipboard manager, translator, OCR & QR scanner, voice typing (online and offline
		Whisper), handwriting, GIFs & stickers, calculator, media controls, even an
		on-device LLM.
	</Card>
	<Card title="Yours to shape" icon="puzzle">
		Material You themes with a full editor, icon packs, addon repositories you can
		self-host, and sandboxed Lua plugins that add new tools to the keyboard.
	</Card>
</CardGrid>

<FeatureRow kicker="Glide typing" title="Slide to type" href="/typing/gestures/" linkText="All the gestures">
	<Fragment slot="media"><GestureDemo type="glide" /></Fragment>
	Trace a path over the letters and lift your finger. The glide engine runs on the
	same dictionaries as prediction, so it works in every language, Bangla included.
	Cursor swipes, long-press popups and spacebar gestures ride along.
</FeatureRow>

<FeatureRow kicker="Voice typing" title="Speech that stays on the phone" href="/tools/whisper/" linkText="Set up Whisper" flip>
	<Fragment slot="media">
		<PhoneFrame caption="The Whisper model catalog">
			![The Whisper model catalog inside WM Keyboard settings](../../assets/screens/tools/whisper-catalog.webp)
		</PhoneFrame>
	</Fragment>
	Dictate with Whisper running entirely on device. Pick from 29 models, tiny ones
	for older phones up to big multilingual ones, and nothing you say leaves the
	device. There is a lighter online engine too, if you want it.
</FeatureRow>

<FeatureRow kicker="Languages" title="843 languages, one keyboard" href="/languages/overview/" linkText="Browse the languages">
	<Fragment slot="media"><LayoutExplorer layout={bengali} /></Fragment>
	This is the Bangla National (Jatiya) layout, rendered live from the same key
	data the app ships. Hover any key to peek at its long-press alternates, or tap
	shift for the second layer. Avro phonetic typing, custom layouts and per-field
	language detection are all part of the same system.
</FeatureRow>

<FeatureRow kicker="Privacy" title="Private by construction" href="/privacy/overview/" linkText="Read the privacy tour" flip>
	<Fragment slot="media">
		<PhoneFrame caption="On-device learning, under your control">
			![The on-device learning toggles in settings](../../assets/screens/privacy/on-device-learning-toggles.webp)
		</PhoneFrame>
	</Fragment>
	Prediction, autocorrect and learning all happen offline. Every tool that touches
	the network says so up front and stays off until you switch it on. Learned words
	can be inspected, exported or cleared at any time.
</FeatureRow>

<p class="wm-kicker">Pick a door</p>

## Jump in

<CardGrid>
	[Install & set up](/wasi-master/wmkeyboard/wiki/wasi-master/wmkeyboard/wiki/Installation) - Get the APK, enable the keyboard, and pick your languages.
	[A two-minute tour](/wasi-master/wmkeyboard/wiki/wasi-master/wmkeyboard/wiki/A-two‐minute-tour) - The strip, the toolbar and the panels, in the order you'll meet them.
	[Languages & layouts](/wasi-master/wmkeyboard/wiki/wasi-master/wmkeyboard/wiki/Languages-overview) - Add languages, switch between them, and edit or build your own layout.
	[The tool belt](/wasi-master/wmkeyboard/wiki/wasi-master/wmkeyboard/wiki/The-toolbar) - Clipboard, translate, voice, OCR, handwriting and the rest of the panels.
	[Suggestions & autocorrect](/wasi-master/wmkeyboard/wiki/wasi-master/wmkeyboard/wiki/Suggestions-&-prediction) - Tune prediction, autocorrect confidence, smart chips and your personal dictionary.
	[Themes & appearance](/wasi-master/wmkeyboard/wiki/wasi-master/wmkeyboard/wiki/Theming-overview) - Material You themes, the theme editor, fonts, icon packs and backgrounds.
	[Privacy at a glance](/wasi-master/wmkeyboard/wiki/wasi-master/wmkeyboard/wiki/Privacy-at-a-glance) - What stays on device, what the network is used for, and how to turn it off.
	[Every setting, explained](/wasi-master/wmkeyboard/wiki/wasi-master/wmkeyboard/wiki/Settings-AZ) - The reference section documents every screen, toggle and slider.
</CardGrid>

<div class="wm-cta not-content">
	<p class="wm-cta-kicker">Free and open source</p>
	## Get WM Keyboard
	<p>No ads, no tracking, MIT licensed. Grab the APK and make it yours.</p>
	<div class="wm-cta-actions">
		[Install guide](/wasi-master/wmkeyboard/wiki/wasi-master/wmkeyboard/wiki/Installation)
		[Latest release](https://github.com/wasi-master/wmkeyboard/releases)
	</div>
</div>