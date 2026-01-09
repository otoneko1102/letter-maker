<script lang="ts">
	import type { FontOption } from './Letter.svelte';

	let {
		fontOptions = $bindable<FontOption[]>([]),
		enabledCount,
		selectAllLabel,
		deselectAllLabel,
		fontSettingsLabel,
		fontsSelectedLabel
	}: {
		fontOptions?: FontOption[];
		enabledCount: number;
		selectAllLabel: string;
		deselectAllLabel: string;
		fontSettingsLabel: string;
		fontsSelectedLabel: string;
	} = $props();

	let showFontSettings = $state(false);

	function toggleFont(index: number) {
		fontOptions[index].enabled = !fontOptions[index].enabled;
	}

	function selectAllFonts() {
		fontOptions = fontOptions.map((f) => ({ ...f, enabled: true }));
	}

	function deselectAllFonts() {
		fontOptions = fontOptions.map((f) => ({ ...f, enabled: false }));
	}
</script>

<div class="font-section">
	<button onclick={() => (showFontSettings = !showFontSettings)} class="font-toggle-btn">
		<span class="material-symbols-outlined option-icon">font_download</span>
		{fontSettingsLabel}
		<span class="material-symbols-outlined toggle-icon-small" class:rotated={showFontSettings}
			>expand_more</span
		>
		<span class="font-badge">{enabledCount}{fontsSelectedLabel}</span>
	</button>

	{#if showFontSettings}
		<div class="font-panel">
			<div class="font-actions">
				<button onclick={selectAllFonts} class="action-btn">
					<span class="material-symbols-outlined">check_circle</span>
					{selectAllLabel}
				</button>
				<button onclick={deselectAllFonts} class="action-btn">
					<span class="material-symbols-outlined">cancel</span>
					{deselectAllLabel}
				</button>
			</div>
			<div class="font-grid">
				{#each fontOptions as font, index (index)}
					<label class="font-chip" class:selected={font.enabled}>
						<input type="checkbox" checked={font.enabled} onchange={() => toggleFont(index)} />
						<span style="font-family: {font.name}, sans-serif;">{font.displayName}</span>
					</label>
				{/each}
			</div>
		</div>
	{/if}
</div>

<style>
	.material-symbols-outlined {
		font-variation-settings:
			'FILL' 0,
			'wght' 400,
			'GRAD' 0,
			'opsz' 24;
	}

	.font-section {
		margin-top: 1rem;
	}

	.font-toggle-btn {
		width: 100%;
		display: flex;
		align-items: center;
		gap: 0.5rem;
		padding: 1rem;
		background: rgba(255, 255, 255, 0.08);
		border: 2px solid rgba(255, 255, 255, 0.1);
		border-radius: 12px;
		color: rgba(255, 255, 255, 0.9);
		font-size: 0.95rem;
		font-weight: 600;
		cursor: pointer;
		transition: all 0.2s;
	}

	.font-toggle-btn:hover {
		background: rgba(255, 255, 255, 0.12);
		border-color: rgba(255, 255, 255, 0.2);
	}

	.option-icon {
		font-size: 1.2rem;
	}

	.toggle-icon-small {
		font-size: 1.2rem;
		transition: transform 0.3s;
		opacity: 0.7;
	}

	.toggle-icon-small.rotated {
		transform: rotate(180deg);
	}

	.font-badge {
		margin-left: auto;
		background: rgba(255, 229, 229, 0.2);
		padding: 0.25rem 0.75rem;
		border-radius: 20px;
		font-size: 0.8rem;
		color: #ffe5e5;
	}

	.font-panel {
		margin-top: 1rem;
		padding: 1rem;
		background: rgba(0, 0, 0, 0.2);
		border-radius: 12px;
	}

	.font-actions {
		display: flex;
		gap: 0.5rem;
		margin-bottom: 1rem;
	}

	.action-btn {
		display: flex;
		align-items: center;
		gap: 0.3rem;
		padding: 0.5rem 1rem;
		background: rgba(255, 255, 255, 0.1);
		border: 1px solid rgba(255, 255, 255, 0.2);
		border-radius: 8px;
		color: rgba(255, 255, 255, 0.8);
		font-size: 0.85rem;
		cursor: pointer;
		transition: all 0.2s;
	}

	.action-btn .material-symbols-outlined {
		font-size: 1rem;
	}

	.action-btn:hover {
		background: rgba(255, 255, 255, 0.15);
		color: white;
	}

	.font-grid {
		display: flex;
		flex-wrap: wrap;
		gap: 0.5rem;
		max-height: 250px;
		overflow-y: auto;
		padding: 0.25rem;
	}

	.font-grid::-webkit-scrollbar {
		width: 6px;
	}

	.font-grid::-webkit-scrollbar-track {
		background: rgba(255, 255, 255, 0.1);
		border-radius: 3px;
	}

	.font-grid::-webkit-scrollbar-thumb {
		background: rgba(255, 255, 255, 0.3);
		border-radius: 3px;
	}

	.font-chip {
		display: flex;
		align-items: center;
		padding: 0.4rem 0.8rem;
		background: rgba(255, 255, 255, 0.1);
		border: 1px solid rgba(255, 255, 255, 0.15);
		border-radius: 20px;
		cursor: pointer;
		color: rgba(255, 255, 255, 0.7);
		font-size: 0.85rem;
		transition: all 0.2s;
		user-select: none;
	}

	.font-chip:hover {
		background: rgba(255, 255, 255, 0.15);
	}

	.font-chip.selected {
		background: rgba(255, 229, 229, 0.2);
		border-color: #ffe5e5;
		color: white;
	}

	.font-chip input {
		display: none;
	}

	@media (max-width: 768px) {
		.font-toggle-btn {
			padding: 0.8rem;
			font-size: 0.9rem;
		}

		.font-badge {
			padding: 0.2rem 0.5rem;
			font-size: 0.75rem;
		}
	}

	@media (max-width: 480px) {
		.font-chip {
			padding: 0.35rem 0.6rem;
			font-size: 0.8rem;
		}

		.action-btn {
			padding: 0.4rem 0.8rem;
			font-size: 0.8rem;
		}
	}
</style>
