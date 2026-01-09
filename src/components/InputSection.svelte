<script lang="ts">
	let {
		value = $bindable(''),
		label,
		placeholder
	}: {
		value?: string;
		label: string;
		placeholder: string;
	} = $props();
</script>

<section class="input-section">
	<div class="section-header">
		<span class="material-symbols-outlined section-icon">mail</span>
		<h2>{label}</h2>
	</div>
	<textarea bind:value {placeholder} rows="5"></textarea>
</section>

<style>
	.material-symbols-outlined {
		font-variation-settings:
			'FILL' 0,
			'wght' 400,
			'GRAD' 0,
			'opsz' 24;
	}

	.section-header {
		display: flex;
		align-items: center;
		gap: 0.5rem;
		margin-bottom: 1rem;
		color: white;
	}

	.section-header h2 {
		margin: 0;
		font-size: 1.1rem;
		font-weight: 600;
	}

	.section-icon {
		font-size: 1.3rem;
	}

	.input-section {
		background: rgba(255, 255, 255, 0.1);
		backdrop-filter: blur(10px);
		border-radius: 16px;
		padding: 1.5rem;
		margin-bottom: 1.5rem;
		border: 1px solid rgba(255, 255, 255, 0.1);
	}

	textarea {
		width: 100%;
		padding: 1rem;
		font-size: 1rem;
		border: 2px solid rgba(255, 255, 255, 0.2);
		border-radius: 12px;
		resize: vertical;
		font-family: 'Noto Sans JP', sans-serif;
		box-sizing: border-box;
		background: rgba(255, 255, 255, 0.95);
		transition:
			border-color 0.2s,
			box-shadow 0.2s;
	}

	textarea:focus {
		outline: none;
		border-color: #ffe5e5;
		box-shadow: 0 0 0 3px rgba(255, 229, 229, 0.3);
	}

	textarea::placeholder {
		color: #999;
	}

	@media (max-width: 768px) {
		.input-section {
			padding: 1rem;
		}
	}

	@media (max-width: 480px) {
		.section-header h2 {
			font-size: 1rem;
		}
	}
</style>
