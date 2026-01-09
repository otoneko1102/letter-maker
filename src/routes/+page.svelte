<script lang="ts">
	import { browser } from '$app/environment';
	import Letter, {
		type FontOption,
		type ColorMode,
		type LayoutMode
	} from '../components/Letter.svelte';
	import Header from '../components/Header.svelte';
	import InputSection from '../components/InputSection.svelte';
	import OptionsSection from '../components/OptionsSection.svelte';
	import ActionButtons from '../components/ActionButtons.svelte';

	type Language = 'ja' | 'en';

	type Translations = {
		titleChars: string[];
		subtitle: string;
		inputLabel: string;
		placeholder: string;
		options: string;
		colorMode: string;
		colorful: string;
		sepia: string;
		monochrome: string;
		layout: string;
		horizontal: string;
		vertical: string;
		fontSettings: string;
		fontsSelected: string;
		selectAll: string;
		deselectAll: string;
		generate: string;
		loadingFonts: string;
		saveImage: string;
		footer: string;
	};

	const translations: Record<Language, Translations> = {
		ja: {
			titleChars: ['予', '告', '状', 'メ', 'ー', 'カ', 'ー'],
			subtitle: '新聞や雑誌の切り抜き風メッセージを作成',
			inputLabel: 'メッセージ',
			placeholder: '入力した文章を予告状風にします',
			options: 'オプション',
			colorMode: 'カラー',
			colorful: 'カラフル',
			sepia: 'セピア',
			monochrome: 'モノクロ',
			layout: 'レイアウト',
			horizontal: '横並び',
			vertical: '縦並び',
			fontSettings: 'フォント設定',
			fontsSelected: '選択済みフォント',
			selectAll: '全選択',
			deselectAll: '全解除',
			generate: '生成',
			loadingFonts: 'フォント読み込み中...',
			saveImage: '画像を保存',
			footer: '生成した画像はご自由にお使いください'
		},
		en: {
			titleChars: ['L', 'e', 't', 't', 'e', 'r', ' ', 'M', 'a', 'k', 'e', 'r'],
			subtitle: 'Create ransom-style notes from your text',
			inputLabel: 'Message',
			placeholder: 'Type your message to style it',
			options: 'Options',
			colorMode: 'Color mode',
			colorful: 'Colorful',
			sepia: 'Sepia',
			monochrome: 'Monochrome',
			layout: 'Layout',
			horizontal: 'Horizontal',
			vertical: 'Vertical',
			fontSettings: 'Font settings',
			fontsSelected: 'Fonts selected',
			selectAll: 'Select all',
			deselectAll: 'Clear all',
			generate: 'Generate',
			loadingFonts: 'Loading fonts...',
			saveImage: 'Save image',
			footer: 'Feel free to use the generated images'
		}
	};

	let currentLang = $state<Language>('ja');
	let texts = $derived(translations[currentLang]);
	let titleChars = $derived(texts.titleChars);
	let subtitle = $derived(texts.subtitle);

	$effect(() => {
		if (browser) {
			document.documentElement.lang = currentLang;
		}
	});

	function changeLang(lang: Language) {
		currentLang = lang;
	}

	let textarea = $state('');
	let letterComponent = $state<Letter>();
	let hasContent = $state(false);
	let fontOptions = $state<FontOption[]>([]);
	let colorMode = $state<ColorMode>('default');
	let layoutMode = $state<LayoutMode>('horizontal');
	let fontsLoaded = $state(false);

	$effect(() => {
		if (letterComponent) {
			fontOptions = letterComponent.availableFonts.map((f) => ({ ...f }));
		}
	});

	let enabledFontNames = $derived(fontOptions.filter((f) => f.enabled).map((f) => f.name));
	let enabledFontCount = $derived(fontOptions.filter((f) => f.enabled).length);

	function handleGenerate() {
		if (letterComponent) {
			letterComponent.generateStyles();
		}
	}

	function handleSave() {
		if (letterComponent) {
			letterComponent.saveImage();
		}
	}

	function updateHasContent() {
		hasContent = letterComponent?.hasGeneratedContent() ?? false;
	}
</script>

<div class="page-wrapper">
	<Header
		bind:lang={currentLang}
		title={titleChars}
		subtitle={subtitle}
		onLangChange={changeLang}
	/>

<main class="main-content">
	<InputSection bind:value={textarea} label={texts.inputLabel} placeholder={texts.placeholder} />

	<OptionsSection
		bind:colorMode
		bind:layoutMode
		bind:fontOptions
		enabledFontCount={enabledFontCount}
		labels={{
			options: texts.options,
			colorMode: texts.colorMode,
			colorful: texts.colorful,
			sepia: texts.sepia,
			monochrome: texts.monochrome,
			layout: texts.layout,
			horizontal: texts.horizontal,
			vertical: texts.vertical,
			fontSettings: texts.fontSettings,
			fontsSelected: texts.fontsSelected,
			selectAll: texts.selectAll,
			deselectAll: texts.deselectAll
		}}
	/>

	<ActionButtons
		onGenerate={handleGenerate}
		onSave={handleSave}
		{hasContent}
		disabled={!textarea.trim() || !fontsLoaded}
		generateLabel={fontsLoaded ? texts.generate : texts.loadingFonts}
		saveLabel={texts.saveImage}
	/>

	<div class="result-section">
		<Letter
			bind:this={letterComponent}
			bind:text={textarea}
			bind:enabledFonts={enabledFontNames}
			bind:colorMode
			bind:layoutMode
			bind:fontsLoaded
			onGenerate={updateHasContent}
		/>
	</div>
</main>

<footer class="footer">
	<p>
		<span class="material-symbols-outlined footer-icon">content_cut</span>
		{texts.footer}
	</p>
</footer>
</div>

<style>
	:global(body) {
		margin: 0;
		background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
		min-height: 100vh;
	}

	.page-wrapper {
		min-height: 100vh;
		font-family: 'Noto Sans JP', sans-serif;
	}

	.main-content {
		max-width: 900px;
		margin: 0 auto;
		padding: 1rem;
	}

	.result-section {
		display: flex;
		justify-content: center;
	}

	.footer {
		text-align: center;
		padding: 2rem 1rem;
		color: rgba(255, 255, 255, 0.5);
		font-size: 0.9rem;
	}

	.footer p {
		display: flex;
		align-items: center;
		justify-content: center;
		gap: 0.5rem;
		margin: 0;
	}

	.footer-icon {
		font-size: 1.2rem;
	}

	.material-symbols-outlined {
		font-variation-settings:
			'FILL' 0,
			'wght' 400,
			'GRAD' 0,
			'opsz' 24;
	}

	@media (max-width: 768px) {
		.main-content {
			padding: 0.75rem;
		}

		.result-section {
			overflow-x: auto;
		}

		.footer {
			padding: 1.5rem 1rem;
			font-size: 0.85rem;
		}

		.footer p {
			flex-direction: column;
			gap: 0.3rem;
		}
	}
</style>