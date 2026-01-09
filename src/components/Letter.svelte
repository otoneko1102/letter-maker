<script lang="ts">
	interface CharStyle {
		char: string;
		x: number;
		y: number;
		rotation: number;
		fontSize: number;
		bgColor: string;
		font: string;
		width: number;
		height: number;
	}

	export interface FontOption {
		name: string;
		displayName: string;
		enabled: boolean;
	}

	export type ColorMode = 'default' | 'sepia' | 'monochrome';
	export type LayoutMode = 'horizontal' | 'vertical';

	let {
		text = $bindable(''),
		enabledFonts = $bindable<string[]>([]),
		colorMode = $bindable<ColorMode>('default'),
		layoutMode = $bindable<LayoutMode>('horizontal'),
		fontsLoaded = $bindable(false),
		onGenerate
	}: {
		text?: string;
		enabledFonts?: string[];
		colorMode?: ColorMode;
		layoutMode?: LayoutMode;
		fontsLoaded?: boolean;
		onGenerate?: () => void;
	} = $props();

	let canvasEl = $state<HTMLCanvasElement>();
	let generatedChars = $state<CharStyle[]>([]);

	export const availableFonts: FontOption[] = [
		{ name: '"Noto Sans JP"', displayName: 'Noto Sans JP', enabled: true },
		{ name: '"Noto Serif JP"', displayName: 'Noto Serif JP', enabled: true },
		{ name: '"M PLUS 1p"', displayName: 'M PLUS 1p', enabled: true },
		{ name: '"M PLUS Rounded 1c"', displayName: 'M PLUS Rounded 1c', enabled: true },
		{ name: '"M PLUS 2"', displayName: 'M PLUS 2', enabled: true },
		{ name: '"Mochiy Pop One"', displayName: 'Mochiy Pop One', enabled: true },
		{ name: '"Kosugi Maru"', displayName: 'Kosugi Maru', enabled: true },
		{ name: '"Kosugi"', displayName: 'Kosugi', enabled: true },
		{ name: '"Sawarabi Gothic"', displayName: 'Sawarabi Gothic', enabled: true },
		{ name: '"Sawarabi Mincho"', displayName: 'Sawarabi Mincho', enabled: true },
		{ name: '"Zen Kaku Gothic New"', displayName: 'Zen Kaku Gothic New', enabled: true },
		{ name: '"Zen Maru Gothic"', displayName: 'Zen Maru Gothic', enabled: true },
		{ name: '"Zen Kurenaido"', displayName: 'Zen Kurenaido', enabled: true },
		{ name: '"Zen Old Mincho"', displayName: 'Zen Old Mincho', enabled: true },
		{ name: '"Shippori Mincho"', displayName: 'Shippori Mincho', enabled: true },
		{ name: '"Shippori Antique"', displayName: 'Shippori Antique', enabled: true },
		{ name: '"Yusei Magic"', displayName: 'Yusei Magic', enabled: true },
		{ name: '"Hachi Maru Pop"', displayName: 'Hachi Maru Pop', enabled: true },
		{ name: '"Klee One"', displayName: 'Klee One', enabled: true },
		{ name: '"Reggae One"', displayName: 'Reggae One', enabled: true },
		{ name: '"Rampart One"', displayName: 'Rampart One', enabled: true },
		{ name: '"Stick"', displayName: 'Stick', enabled: true },
		{ name: '"DotGothic16"', displayName: 'DotGothic16', enabled: true },
		{ name: '"RocknRoll One"', displayName: 'RocknRoll One', enabled: true },
		{ name: '"Potta One"', displayName: 'Potta One', enabled: true },
		{ name: '"Train One"', displayName: 'Train One', enabled: true },
		{ name: '"Dela Gothic One"', displayName: 'Dela Gothic One', enabled: true },
		{ name: '"Kaisei Decol"', displayName: 'Kaisei Decol', enabled: true },
		{ name: '"Kaisei Opti"', displayName: 'Kaisei Opti', enabled: true },
		{ name: '"New Tegomin"', displayName: 'New Tegomin', enabled: true },
		{ name: '"Yomogi"', displayName: 'Yomogi', enabled: true },
		{ name: 'Arial', displayName: 'Arial', enabled: true },
		{ name: 'Georgia', displayName: 'Georgia', enabled: true }
	];

	$effect(() => {
		if (typeof document !== 'undefined') {
			if (document.fonts.status === 'loaded') {
				fontsLoaded = true;
			} else {
				document.fonts.ready.then(() => {
					fontsLoaded = true;
				});
			}
		}
	});

	const defaultColors = [
		'#FFE5E5',
		'#E5F5FF',
		'#FFF5E5',
		'#E5FFE5',
		'#FFE5FF',
		'#FFFACD',
		'#FFE4E1',
		'#E0FFFF',
		'#F0E68C',
		'#FFE4B5',
		'#FFF0F5',
		'#F0FFF0',
		'#F5F5DC',
		'#FDF5E6',
		'#FAF0E6',
		'#FFEFD5',
		'#FFF8DC',
		'#F5FFFA',
		'#FAFAD2',
		'#FFE4C4'
	];

	const sepiaColors = [
		'#F4E7D7',
		'#E8D5C4',
		'#D9C5B2',
		'#C9B79C',
		'#B8A186',
		'#F5E6D3',
		'#EDD9C3',
		'#E5CCB3',
		'#DDBFA3',
		'#D4B293',
		'#F0DCC8',
		'#E8D0BA',
		'#E0C4AB',
		'#D8B89D',
		'#D0AC8E'
	];

	const monochromeColors = [
		'#FFFFFF',
		'#F5F5F5',
		'#EFEFEF',
		'#E5E5E5',
		'#DDDDDD',
		'#D5D5D5',
		'#CCCCCC',
		'#C5C5C5',
		'#BBBBBB',
		'#B5B5B5'
	];

	function getColorPalette(): string[] {
		switch (colorMode) {
			case 'sepia':
				return sepiaColors;
			case 'monochrome':
				return monochromeColors;
			default:
				return defaultColors;
		}
	}

	function getRandomInt(min: number, max: number): number {
		return Math.floor(Math.random() * (max - min + 1)) + min;
	}

	function getRandomRotation(): number {
		if (Math.random() < 0.8) {
			return 0;
		}

		const r = Math.random();
		const magnitude = Math.pow(r, 3) * 30;
		const sign = Math.random() < 0.5 ? -1 : 1;
		return Math.round(magnitude * sign);
	}

	export function generateStyles() {
		const chars = text.split('');
		if (chars.length === 0) return;

		const activeFonts =
			enabledFonts.length > 0
				? enabledFonts
				: availableFonts.filter((f) => f.enabled).map((f) => f.name);

		if (activeFonts.length === 0) {
			alert('少なくとも1つのフォントを選択してください');
			return;
		}

		const colors = getColorPalette();

		if (layoutMode === 'vertical') {
			generateVertical(chars, activeFonts, colors);
		} else {
			generateHorizontal(chars, activeFonts, colors);
		}

		setTimeout(() => drawCanvas(), 0);

		if (onGenerate) {
			onGenerate();
		}
	}

	function generateHorizontal(chars: string[], activeFonts: string[], colors: string[]) {
		const padding = 30;
		const minFontSize = 22;
		const maxFontSize = 36;
		const lineHeight = 55;

		let currentX = padding;
		let lineY = padding + 40;
		const tempChars: CharStyle[] = [];

		for (const char of chars) {
			if (char === '\n') {
				currentX = padding;
				lineY += lineHeight;
				continue;
			}

			if (char.trim() === '') {
				currentX += 20;
				continue;
			}

			const fontSize = getRandomInt(minFontSize, maxFontSize);
			const font = activeFonts[getRandomInt(0, activeFonts.length - 1)];
			const rotation = getRandomRotation();
			const bgColor = colors[getRandomInt(0, colors.length - 1)];

			const paddingX = getRandomInt(8, 16);
			const paddingY = getRandomInt(6, 12);
			const charWidth = fontSize * 0.9 + paddingX;
			const charHeight = fontSize + paddingY;

			const rotationRad = Math.abs(rotation) * (Math.PI / 180);
			const extraWidth = Math.sin(rotationRad) * charHeight * 0.5;

			const yOffset = getRandomInt(-6, 6);

			tempChars.push({
				char,
				x: currentX + charWidth / 2,
				y: lineY + yOffset,
				rotation,
				fontSize,
				bgColor,
				font,
				width: charWidth,
				height: charHeight
			});

			currentX += charWidth + extraWidth + getRandomInt(3, 10);
		}

		generatedChars = tempChars;
	}

	function generateVertical(chars: string[], activeFonts: string[], colors: string[]) {
		const padding = 30;
		const minFontSize = 22;
		const maxFontSize = 36;
		const columnWidth = 55;

		let columnX = padding + 40;
		let currentY = padding + 40;
		const tempChars: CharStyle[] = [];

		let tempColumnCount = 1;
		for (const char of chars) {
			if (char === '\n') {
				tempColumnCount++;
				continue;
			}
			if (char.trim() === '') {
				continue;
			}
		}

		columnX = padding + tempColumnCount * columnWidth;
		currentY = padding + 40;

		for (const char of chars) {
			if (char === '\n') {
				columnX -= columnWidth;
				currentY = padding + 40;
				continue;
			}

			if (char.trim() === '') {
				currentY += 20;
				continue;
			}

			const fontSize = getRandomInt(minFontSize, maxFontSize);
			const font = activeFonts[getRandomInt(0, activeFonts.length - 1)];
			const rotation = getRandomRotation();
			const bgColor = colors[getRandomInt(0, colors.length - 1)];

			const paddingX = getRandomInt(8, 16);
			const paddingY = getRandomInt(6, 12);
			const charWidth = fontSize * 0.9 + paddingX;
			const charHeight = fontSize + paddingY;

			const rotationRad = (Math.abs(rotation) * Math.PI) / 180;
			const extraHeight = Math.sin(rotationRad) * charWidth * 0.5;

			const xOffset = getRandomInt(-6, 6);

			tempChars.push({
				char,
				x: columnX + xOffset,
				y: currentY + charHeight / 2,
				rotation,
				fontSize,
				bgColor,
				font,
				width: charWidth,
				height: charHeight
			});

			currentY += charHeight + extraHeight + getRandomInt(3, 10);
		}

		generatedChars = tempChars;
	}

	function drawCanvas() {
		if (!canvasEl || generatedChars.length === 0) return;

		const ctx = canvasEl.getContext('2d');
		if (!ctx) return;

		const maxX = Math.max(...generatedChars.map((c) => c.x + c.width / 2)) + 60;
		const maxY = Math.max(...generatedChars.map((c) => c.y + c.height / 2)) + 60;

		canvasEl.width = Math.max(maxX, 200);
		canvasEl.height = Math.max(maxY, 200);

		ctx.fillStyle = '#ffffff';
		ctx.fillRect(0, 0, canvasEl.width, canvasEl.height);

		generatedChars.forEach((charData) => {
			ctx.save();

			ctx.translate(charData.x, charData.y);
			ctx.rotate((charData.rotation * Math.PI) / 180);

			ctx.font = `${charData.fontSize}px ${charData.font}, sans-serif`;
			ctx.textBaseline = 'middle';
			ctx.textAlign = 'center';

			const metrics = ctx.measureText(charData.char);
			const width = metrics.width + 12;
			const height = charData.fontSize + 8;

			ctx.fillStyle = charData.bgColor;
			ctx.fillRect(-width / 2, -height / 2, width, height);

			ctx.fillStyle = '#000000';
			ctx.fillText(charData.char, 0, 0);

			ctx.restore();
		});
	}

	export function saveImage() {
		if (!canvasEl) return;

		const randomStr = Math.random().toString(36).substring(2, 8);
		const timestamp = Date.now();
		const filename = `letter-maker_${randomStr}-${timestamp}.png`;

		canvasEl.toBlob((blob) => {
			if (!blob) return;
			const url = URL.createObjectURL(blob);
			const a = document.createElement('a');
			a.href = url;
			a.download = filename;
			a.click();
			URL.revokeObjectURL(url);
		});
	}

	export function hasGeneratedContent(): boolean {
		return generatedChars.length > 0;
	}
</script>

{#if generatedChars.length > 0}
	<div class="canvas-container">
		<div class="canvas-wrapper">
			<canvas bind:this={canvasEl}></canvas>
		</div>
	</div>
{/if}

<style>
	.canvas-container {
		background: rgba(255, 255, 255, 0.1);
		backdrop-filter: blur(10px);
		border-radius: 16px;
		padding: 1.5rem;
		border: 1px solid rgba(255, 255, 255, 0.1);
		overflow: auto;
	}

	.canvas-wrapper {
		display: inline-block;
		border-radius: 8px;
		overflow: hidden;
		box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
	}

	canvas {
		display: block;
		background-color: white;
	}
</style>
