<script lang="ts">
	type Language = 'ja' | 'en';

	let {
		lang = $bindable<Language>('ja'),
		title,
		subtitle,
		onLangChange
	}: {
		lang?: Language;
		title: string[];
		subtitle: string;
		onLangChange?: (lang: Language) => void;
	} = $props();

	function handleLangChange(newLang: Language) {
		lang = newLang;
		onLangChange?.(newLang);
	}
	
	// Ensure title is always an array
	let displayTitle = $derived(Array.isArray(title) ? title : []);
</script>

<header class="header">
	<div class="lang-switcher">
		<button class="lang-btn" class:active={lang === 'ja'} onclick={() => handleLangChange('ja')}>
			日本語
		</button>
		<button class="lang-btn" class:active={lang === 'en'} onclick={() => handleLangChange('en')}>
			EN
		</button>
	</div>
	<div class="title-container">
		<h1 class="title">
			{#each displayTitle as char, i (`${char}-${i}`)}
				{@const rotations = [-8, 5, -3, 7, -5, 4, -6, 3, -4, 6, -2]}
				{@const colors = [
					'#FFE5E5',
					'#E5F5FF',
					'#FFF5E5',
					'#E5FFE5',
					'#FFE5FF',
					'#FFFACD',
					'#E0FFFF',
					'#FFE5E5',
					'#E5F5FF',
					'#FFF5E5',
					'#E5FFE5'
				]}
				{#if char === ' '}
					<span class="title-space"></span>
				{:else}
					<span
						class="title-char"
						style="--rotation: {rotations[i % rotations.length]}deg; --bg: {colors[
							i % colors.length
						]};">{char}</span
					>
				{/if}
			{/each}
		</h1>
		<p class="subtitle">{subtitle}</p>
	</div>
</header>

<style>
	.header {
		background: linear-gradient(180deg, rgba(0, 0, 0, 0.3) 0%, transparent 100%);
		padding: 1rem 1rem 2rem;
		text-align: center;
		position: relative;
	}

	.lang-switcher {
		position: absolute;
		top: 1rem;
		right: 1rem;
		display: flex;
		gap: 0.25rem;
	}

	.lang-btn {
		padding: 0.4rem 0.8rem;
		background: rgba(255, 255, 255, 0.1);
		border: 1px solid rgba(255, 255, 255, 0.2);
		border-radius: 6px;
		color: rgba(255, 255, 255, 0.7);
		font-size: 0.8rem;
		cursor: pointer;
		transition: all 0.2s;
		font-family: 'Noto Sans JP', sans-serif;
	}

	.lang-btn:hover {
		background: rgba(255, 255, 255, 0.15);
	}

	.lang-btn.active {
		background: rgba(255, 229, 229, 0.2);
		border-color: #ffe5e5;
		color: white;
	}

	.title-container {
		max-width: 800px;
		margin: 0 auto;
		padding-top: 1.5rem;
	}

	.title {
		display: flex;
		justify-content: center;
		gap: 0.3rem;
		margin: 0 0 1rem 0;
		flex-wrap: wrap;
	}

	.title-char {
		display: inline-block;
		font-size: 2.5rem;
		font-weight: 900;
		padding: 0.3rem 0.5rem;
		background-color: var(--bg);
		transform: rotate(var(--rotation));
		box-shadow: 2px 2px 8px rgba(0, 0, 0, 0.3);
		color: #1a1a2e;
	}

	.title-space {
		width: 1rem;
	}

	.subtitle {
		color: rgba(255, 255, 255, 0.8);
		font-size: 1rem;
		margin: 0;
		letter-spacing: 0.1em;
	}

	@media (max-width: 768px) {
		.header {
			padding: 0.75rem 0.75rem 1.5rem;
		}

		.lang-switcher {
			position: static;
			justify-content: center;
			margin-bottom: 0.5rem;
		}

		.title-container {
			padding-top: 0.5rem;
		}

		.title-char {
			font-size: 2rem;
			padding: 0.2rem 0.4rem;
		}

		.subtitle {
			font-size: 0.9rem;
		}
	}

	@media (max-width: 480px) {
		.title-char {
			font-size: 1.6rem;
			padding: 0.15rem 0.3rem;
		}

		.title {
			gap: 0.2rem;
		}
	}
</style>
