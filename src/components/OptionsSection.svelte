<script lang="ts">
	import type { ColorMode, LayoutMode, FontOption } from './Letter.svelte';
	import FontSelector from './FontSelector.svelte';

	let {
		colorMode = $bindable<ColorMode>('default'),
		layoutMode = $bindable<LayoutMode>('horizontal'),
		fontOptions = $bindable<FontOption[]>([]),
		enabledFontCount,
		labels
	}: {
		colorMode?: ColorMode;
		layoutMode?: LayoutMode;
		fontOptions?: FontOption[];
		enabledFontCount: number;
		labels: {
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
		};
	} = $props();

	let showOptions = $state(false);
</script>

<section class="options-section">
	<button class="options-toggle-btn" onclick={() => (showOptions = !showOptions)}>
		<span class="material-symbols-outlined option-icon">tune</span>
		{labels.options}
		<span class="material-symbols-outlined toggle-icon-small" class:rotated={showOptions}
			>expand_more</span
		>
	</button>

	{#if showOptions}
		<div class="options-content">
			<div class="options-grid">
				<div class="option-card">
					<div class="option-label">
						<span class="material-symbols-outlined option-icon">palette</span>
						{labels.colorMode}
					</div>
					<div class="radio-group">
						<label class="radio-item" class:active={colorMode === 'default'}>
							<input type="radio" bind:group={colorMode} value="default" />
							<span class="radio-visual"></span>
							{labels.colorful}
						</label>
						<label class="radio-item" class:active={colorMode === 'sepia'}>
							<input type="radio" bind:group={colorMode} value="sepia" />
							<span class="radio-visual"></span>
							{labels.sepia}
						</label>
						<label class="radio-item" class:active={colorMode === 'monochrome'}>
							<input type="radio" bind:group={colorMode} value="monochrome" />
							<span class="radio-visual"></span>
							{labels.monochrome}
						</label>
					</div>
				</div>

				<div class="option-card">
					<div class="option-label">
						<span class="material-symbols-outlined option-icon">text_format</span>
						{labels.layout}
					</div>
					<div class="radio-group">
						<label class="radio-item" class:active={layoutMode === 'horizontal'}>
							<input type="radio" bind:group={layoutMode} value="horizontal" />
							<span class="radio-visual"></span>
							{labels.horizontal}
						</label>
						<label class="radio-item" class:active={layoutMode === 'vertical'}>
							<input type="radio" bind:group={layoutMode} value="vertical" />
							<span class="radio-visual"></span>
							{labels.vertical}
						</label>
					</div>
				</div>
			</div>

			<FontSelector
				bind:fontOptions
				enabledCount={enabledFontCount}
				selectAllLabel={labels.selectAll}
				deselectAllLabel={labels.deselectAll}
				fontSettingsLabel={labels.fontSettings}
				fontsSelectedLabel={labels.fontsSelected}
			/>
		</div>
	{/if}
</section>

<style>
	.material-symbols-outlined {
		font-variation-settings:
			'FILL' 0,
			'wght' 400,
			'GRAD' 0,
			'opsz' 24;
	}

	.options-section {
		margin-bottom: 1.5rem;
	}

	.options-toggle-btn {
		width: 100%;
		display: flex;
		align-items: center;
		gap: 0.5rem;
		padding: 1rem;
		background: rgba(255, 255, 255, 0.1);
		backdrop-filter: blur(10px);
		border: 2px solid rgba(255, 255, 255, 0.1);
		border-radius: 12px;
		color: rgba(255, 255, 255, 0.9);
		font-size: 0.95rem;
		font-weight: 600;
		cursor: pointer;
		transition: all 0.2s;
		font-family: 'Noto Sans JP', sans-serif;
	}

	.options-toggle-btn:hover {
		background: rgba(255, 255, 255, 0.15);
		border-color: rgba(255, 255, 255, 0.2);
	}

	.options-content {
		margin-top: 1rem;
		padding: 1.5rem;
		background: rgba(255, 255, 255, 0.1);
		backdrop-filter: blur(10px);
		border-radius: 12px;
		border: 1px solid rgba(255, 255, 255, 0.1);
	}

	.options-grid {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
		gap: 1rem;
		margin-bottom: 1rem;
	}

	.option-card {
		background: rgba(255, 255, 255, 0.08);
		border-radius: 12px;
		padding: 1rem;
	}

	.option-label {
		display: flex;
		align-items: center;
		gap: 0.5rem;
		color: rgba(255, 255, 255, 0.9);
		font-weight: 600;
		margin-bottom: 0.75rem;
		font-size: 0.95rem;
	}

	.option-icon {
		font-size: 1.2rem;
	}

	.radio-group {
		display: flex;
		gap: 0.5rem;
		flex-wrap: wrap;
	}

	.radio-item {
		display: flex;
		align-items: center;
		gap: 0.4rem;
		padding: 0.5rem 0.8rem;
		background: rgba(255, 255, 255, 0.1);
		border-radius: 8px;
		cursor: pointer;
		color: rgba(255, 255, 255, 0.8);
		font-size: 0.9rem;
		transition: all 0.2s;
		border: 2px solid transparent;
	}

	.radio-item:hover {
		background: rgba(255, 255, 255, 0.15);
	}

	.radio-item.active {
		background: rgba(255, 229, 229, 0.2);
		border-color: #ffe5e5;
		color: white;
	}

	.radio-item input {
		display: none;
	}

	.radio-visual {
		width: 14px;
		height: 14px;
		border-radius: 50%;
		border: 2px solid rgba(255, 255, 255, 0.5);
		position: relative;
	}

	.radio-item.active .radio-visual {
		border-color: #ffe5e5;
	}

	.radio-item.active .radio-visual::after {
		content: '';
		position: absolute;
		top: 50%;
		left: 50%;
		transform: translate(-50%, -50%);
		width: 6px;
		height: 6px;
		background: #ffe5e5;
		border-radius: 50%;
	}

	.toggle-icon-small {
		font-size: 1.2rem;
		transition: transform 0.3s;
		opacity: 0.7;
	}

	.toggle-icon-small.rotated {
		transform: rotate(180deg);
	}

	@media (max-width: 768px) {
		.options-content {
			padding: 1rem;
		}

		.options-grid {
			grid-template-columns: 1fr;
		}

		.radio-group {
			gap: 0.4rem;
		}

		.radio-item {
			padding: 0.4rem 0.6rem;
			font-size: 0.85rem;
		}

		.options-toggle-btn {
			padding: 0.8rem;
			font-size: 0.9rem;
		}
	}

	@media (max-width: 480px) {
		.option-label {
			font-size: 0.9rem;
		}
	}
</style>
