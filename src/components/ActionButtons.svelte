<script lang="ts">
	let {
		onGenerate,
		onSave,
		hasContent = false,
		disabled = false,
		generateLabel,
		saveLabel
	}: {
		onGenerate: () => void;
		onSave: () => void;
		hasContent?: boolean;
		disabled?: boolean;
		generateLabel: string;
		saveLabel: string;
	} = $props();
</script>

<div class="action-section">
	<button onclick={onGenerate} class="generate-btn" {disabled}>
		<span class="material-symbols-outlined btn-icon">auto_awesome</span>
		{generateLabel}
	</button>
	{#if hasContent}
		<button onclick={onSave} class="save-btn">
			<span class="material-symbols-outlined btn-icon">download</span>
			{saveLabel}
		</button>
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

	.action-section {
		display: flex;
		gap: 1rem;
		justify-content: center;
		flex-wrap: wrap;
		margin-bottom: 2rem;
	}

	.generate-btn,
	.save-btn {
		display: flex;
		align-items: center;
		gap: 0.5rem;
		padding: 1rem 2rem;
		font-size: 1.1rem;
		font-weight: 700;
		border: none;
		border-radius: 12px;
		cursor: pointer;
		transition: all 0.2s;
		box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
		font-family: 'Noto Sans JP', sans-serif;
	}

	.generate-btn {
		background: linear-gradient(135deg, #e74c3c 0%, #c0392b 100%);
		color: white;
	}

	.generate-btn:hover:not(:disabled) {
		transform: translateY(-2px);
		box-shadow: 0 6px 20px rgba(231, 76, 60, 0.4);
	}

	.generate-btn:disabled {
		opacity: 0.5;
		cursor: not-allowed;
	}

	.save-btn {
		background: linear-gradient(135deg, #f39c12 0%, #d68910 100%);
		color: white;
	}

	.save-btn:hover {
		transform: translateY(-2px);
		box-shadow: 0 6px 20px rgba(243, 156, 18, 0.4);
	}

	.btn-icon {
		font-size: 1.3rem;
	}

	@media (max-width: 768px) {
		.action-section {
			gap: 0.75rem;
		}

		.generate-btn,
		.save-btn {
			width: 100%;
			justify-content: center;
			padding: 0.9rem 1.5rem;
			font-size: 1rem;
		}
	}
</style>
