<script lang="ts">
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();

	const siteUrl = import.meta.env.VITE_PUBLIC_SITE_URL;
	const title = '予告状メーカー | Letter Maker';
	const description =
		'新聞や雑誌の切り抜き風メッセージを作成できるWebアプリ。ランダムなフォント、色、角度で予告状風のテキストを生成します。';
	const ogpImage = `${siteUrl}/ogp.png`;
</script>

<svelte:head>
	<!-- Basic Meta -->
	<title>{title}</title>
	<meta name="description" content={description} />
	<meta name="author" content="@rin_montblank" />
	<link rel="icon" href={favicon} />

	<!-- Open Graph / Facebook -->
	<meta property="og:type" content="website" />
	<meta property="og:url" content={siteUrl} />
	<meta property="og:title" content={title} />
	<meta property="og:description" content={description} />
	<meta property="og:image" content={ogpImage} />
	<meta property="og:site_name" content="予告状メーカー" />
	<meta property="og:locale" content="ja_JP" />

	<!-- Twitter -->
	<meta name="twitter:card" content="summary_large_image" />
	<meta name="twitter:url" content={siteUrl} />
	<meta name="twitter:title" content={title} />
	<meta name="twitter:description" content={description} />
	<meta name="twitter:image" content={ogpImage} />
	<meta name="twitter:creator" content="@rin_montblank" />
	<meta name="twitter:site" content="@rin_montblank" />

	<!-- Additional Meta -->
	<meta name="theme-color" content="#1a1a2e" />
	<meta name="application-name" content="予告状メーカー" />

	<!-- Fonts -->
	<link rel="preconnect" href="https://fonts.googleapis.com" />
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
	<link
		href="https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400;700;900&family=Noto+Serif+JP:wght@400;700;900&family=M+PLUS+1p:wght@400;700;900&family=M+PLUS+Rounded+1c:wght@400;700;900&family=M+PLUS+2:wght@400;700;900&family=Mochiy+Pop+One&family=Kosugi+Maru&family=Kosugi&family=Sawarabi+Gothic&family=Sawarabi+Mincho&family=Zen+Kaku+Gothic+New:wght@400;700;900&family=Zen+Maru+Gothic:wght@400;700;900&family=Zen+Kurenaido:wght@400;700;900&family=Zen+Old+Mincho:wght@400;700;900&family=Shippori+Mincho:wght@400;700;900&family=Shippori+Antique&family=Yusei+Magic&family=Hachi+Maru+Pop&family=Klee+One:wght@400;600&family=Reggae+One&family=Rampart+One&family=Stick&family=DotGothic16&family=RocknRoll+One&family=Potta+One&family=Train+One&family=Dela+Gothic+One&family=Kaisei+Decol:wght@400;700&family=Kaisei+Opti:wght@400;700&family=New+Tegomin&family=Yomogi&display=swap"
		rel="stylesheet"
	/>
	<link
		href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:opsz,wght,FILL,GRAD@20..48,100..700,0..1,-50..200&display=swap"
		rel="stylesheet"
	/>
</svelte:head>

{@render children()}
