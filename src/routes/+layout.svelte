<script lang="ts">
	import { page } from '$app/state';

	let { children } = $props();
	let mobileMenuOpen = $state(false);

	const navItems = [
		{ href: '/', label: 'Start' },
		{ href: '/ueber-uns', label: 'Der Förderverein' },
		{ href: '/satzung', label: 'Satzung' },
		{ href: '/datenschutz', label: 'Datenschutzerklärung' },
		{ href: '/impressum', label: 'Impressum' }
	];
</script>

<svelte:head>
	<link rel="icon" href="/logo.png" />
	<link rel="preconnect" href="https://fonts.googleapis.com" />
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
	<link
		href="https://fonts.googleapis.com/css2?family=Baloo+2:wght@500;600;700;800&family=Nunito:wght@400;500;600;700;800&display=swap"
		rel="stylesheet"
	/>
	<title>Förderverein Kita am Hochheider Busch e.V.</title>
	<meta
		name="description"
		content="Förderverein Kita am Hochheider Busch e.V. – Informationen zum Verein, Satzung und Datenschutz."
	/>
</svelte:head>

<div class="page">
	<header>
		<div class="topbar container">
			<a class="logo-link" href="/" aria-label="Zur Startseite">
				<img src="/logo.png" alt="Logo Förderverein Kita am Hochheider Busch e.V." />
			</a>
			<div class="top-content">
				<div class="brand">
					<div>
						<p class="eyebrow">Förderverein</p>
						<h1>Förderverein Kita am Hochheider Busch e.V.</h1>
					</div>
					<div class="top-actions">
						<a class="cta-top" href="/mitglied-werden">Mitglied werden</a>
						<button
							class="menu-toggle"
							type="button"
							aria-label="Navigation öffnen"
							aria-expanded={mobileMenuOpen}
							onclick={() => (mobileMenuOpen = !mobileMenuOpen)}
						>
							<span></span>
							<span></span>
							<span></span>
						</button>
					</div>
				</div>
				<div class="nav-wrap desktop-nav">
					<nav>
						{#each navItems as item}
							<a class:active={page.url.pathname === item.href} href={item.href}>{item.label}</a>
						{/each}
					</nav>
				</div>
			</div>
		</div>
	</header>

	<button
		class="drawer-backdrop"
		class:open={mobileMenuOpen}
		type="button"
		aria-label="Navigation schließen"
		onclick={() => (mobileMenuOpen = false)}
	></button>
	<aside class="mobile-drawer" class:open={mobileMenuOpen} aria-hidden={!mobileMenuOpen}>
		<div class="drawer-head">
			<strong>Navigation</strong>
			<button type="button" class="drawer-close" aria-label="Navigation schließen" onclick={() => (mobileMenuOpen = false)}
				>✕</button
			>
		</div>
		<nav class="mobile-nav-list">
			{#each navItems as item}
				<a
					class:active={page.url.pathname === item.href}
					href={item.href}
					onclick={() => (mobileMenuOpen = false)}>{item.label}</a
				>
			{/each}
		</nav>
	</aside>

	<main class="container">
		{@render children()}
	</main>

	<div class="mobile-actions" aria-label="Schnellaktionen">
		<a href="/mitglied-werden">Mitglied werden</a>
		<a href="mailto:foedervereinkitaamhochheiderbu@gmail.com">E-Mail</a>
	</div>
</div>

<style>
	:global(:root) {
		--bg: #f7faf8;
		--surface: #ffffff;
		--surface-soft: #f2f7f4;
		--text: #1f2a24;
		--text-muted: #5a6a63;
		--primary: #1f6b5c;
		--primary-hover: #185346;
		--accent: #f2a65a;
		--accent-soft: #ffe2b8;
		--berry-soft: #ffd9df;
		--sky-soft: #dff2ff;
		--border: #d8e3dd;
	}

	:global(body) {
		margin: 0;
		font-family: 'Nunito', system-ui, -apple-system, sans-serif;
		background:
			linear-gradient(180deg, #ffffff 0, #ffffff 120px, transparent 120px),
			radial-gradient(circle at 100% 0%, #eaf5f0 0, transparent 30%),
			radial-gradient(circle at 5% 18%, #fff2de 0, transparent 24%),
			var(--bg);
		color: var(--text);
	}

	.page {
		padding-bottom: 2rem;
	}

	header {
		position: sticky;
		top: 0;
		z-index: 20;
		background: rgb(255 255 255 / 94%);
		backdrop-filter: blur(10px);
		border-bottom: 1px solid var(--border);
	}

	.container {
		width: min(1180px, calc(100% - 2rem));
		margin: 0 auto;
	}

	.topbar {
		display: flex;
		align-items: center;
		gap: 1rem;
		padding: 0.7rem 0;
	}

	.top-content {
		flex: 1;
		min-width: 0;
	}

	.brand {
		display: flex;
		gap: 1rem;
		align-items: center;
		justify-content: space-between;
	}

	img {
		width: 96px;
		height: 96px;
		object-fit: contain;
		object-position: center;
		display: block;
		border-radius: 14px;
		background: #f9fcfa;
		box-shadow: 0 8px 20px rgb(31 107 92 / 14%);
	}

	.logo-link {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		flex-shrink: 0;
	}

	.eyebrow {
		margin: 0;
		font-size: 0.8rem;
		letter-spacing: 0.04em;
		text-transform: uppercase;
		color: var(--text-muted);
		font-weight: 700;
	}

	h1 {
		margin: 0.25rem 0 0;
		font-size: clamp(1rem, 1.5vw, 1.22rem);
		line-height: 1.2;
		font-family: 'Baloo 2', 'Nunito', system-ui, sans-serif;
		letter-spacing: 0.01em;
	}

	.cta-top {
		background: var(--primary);
		color: white;
		text-decoration: none;
		font-weight: 700;
		padding: 0.55rem 0.95rem;
		border-radius: 999px;
		white-space: nowrap;
	}

	.cta-top:hover {
		background: var(--primary-hover);
	}

	.nav-wrap {
		border-top: 1px solid var(--border);
		margin-top: 0.55rem;
	}

	nav {
		display: flex;
		gap: 0.55rem;
		flex-wrap: wrap;
		padding: 0.55rem 0;
	}

	a {
		color: var(--text);
		text-decoration: none;
		padding: 0.4rem 0.68rem;
		border-radius: 8px;
		font-weight: 700;
		font-size: 0.92rem;
	}

	a.active {
		background: var(--sky-soft);
		color: var(--primary);
	}

	a:focus-visible {
		outline: 3px solid var(--accent);
		outline-offset: 2px;
	}

	main {
		margin-top: 1rem;
		padding: 0.8rem 0 0;
		line-height: 1.6;
	}

	:global(h2) {
		margin-top: 0;
		color: #16352d;
	}

	.menu-toggle,
	.mobile-drawer,
	.drawer-backdrop {
		display: none;
	}

	.top-actions {
		display: flex;
		align-items: center;
		gap: 0.55rem;
	}

	.mobile-actions {
		display: none;
	}

	@media (min-width: 760px) {
		main {
			padding-top: 1rem;
		}
	}

	@media (max-width: 700px) {
		img {
			width: 62px;
			height: 62px;
		}

		.container {
			width: min(1180px, calc(100% - 1.1rem));
		}

		.brand {
			gap: 0.6rem;
		}

		.eyebrow {
			font-size: 0.72rem;
		}

		h1 {
			font-size: 0.98rem;
			line-height: 1.15;
		}

		.cta-top {
			font-size: 0.86rem;
			padding: 0.46rem 0.76rem;
		}

		.desktop-nav {
			display: none;
		}

		.menu-toggle {
			display: inline-flex;
			width: 38px;
			height: 38px;
			padding: 0;
			align-items: center;
			justify-content: center;
			flex-direction: column;
			gap: 4px;
			border: 1px solid var(--border);
			background: #fff;
			border-radius: 9px;
		}

		.menu-toggle span {
			display: block;
			width: 18px;
			height: 2px;
			background: var(--text);
			border-radius: 3px;
		}

		.drawer-backdrop.open {
			display: block;
			position: fixed;
			inset: 0;
			background: rgb(20 35 28 / 28%);
			z-index: 39;
		}

		.mobile-drawer {
			display: block;
			position: fixed;
			top: 0;
			right: 0;
			bottom: 0;
			width: min(84vw, 320px);
			background: #fff;
			z-index: 40;
			transform: translateX(100%);
			transition: transform 180ms ease;
			padding: 0.9rem 0.8rem;
			border-left: 1px solid var(--border);
			box-shadow: -10px 0 30px rgb(20 35 28 / 16%);
		}

		.mobile-drawer.open {
			transform: translateX(0);
		}

		.drawer-head {
			display: flex;
			align-items: center;
			justify-content: space-between;
			margin-bottom: 0.5rem;
		}

		.drawer-close {
			border: 1px solid var(--border);
			background: #fff;
			border-radius: 8px;
			width: 34px;
			height: 34px;
		}

		.mobile-nav-list {
			display: grid;
			gap: 0.35rem;
		}

		.mobile-nav-list a {
			padding: 0.6rem 0.65rem;
			border: 1px solid var(--border);
			border-radius: 9px;
			background: #fff;
			font-size: 0.9rem;
		}

		.mobile-actions {
			position: fixed;
			left: 0.55rem;
			right: 0.55rem;
			bottom: 0.55rem;
			z-index: 30;
			display: grid;
			grid-template-columns: 1fr 1fr;
			gap: 0.5rem;
			background: rgb(255 255 255 / 94%);
			border: 1px solid var(--border);
			border-radius: 14px;
			padding: 0.45rem;
			box-shadow: 0 14px 28px rgb(20 35 28 / 16%);
		}

		.mobile-actions a {
			text-align: center;
			padding: 0.62rem 0.55rem;
			border-radius: 10px;
			font-size: 0.9rem;
			font-weight: 800;
		}

		.mobile-actions a:first-child {
			background: var(--primary);
			color: #fff;
		}

		.mobile-actions a:last-child {
			background: var(--accent-soft);
			color: #4a3112;
		}

		main {
			padding-top: 0.55rem;
		}

		.page {
			padding-bottom: 5.8rem;
		}
	}
</style>
