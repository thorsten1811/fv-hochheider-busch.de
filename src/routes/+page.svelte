<script lang="ts">
	import DonationSection from '$lib/DonationSection.svelte';
</script>

<h2>Willkommen beim Förderverein</h2>

<p>
	Der <strong>Förderverein Kita am Hochheider Busch e.V.</strong> unterstützt den Kindergarten ideell und
	finanziell, damit zusätzliche Projekte, Materialien und besondere Aktionen für die Kinder möglich
	werden.
</p>

<DonationSection />

<section class="notice" aria-label="Hinweis Baustelle Webseite">
	<h3>Website im Aufbau</h3>
	<p>
		Unsere Website wird aktuell überarbeitet. Einige Inhalte und Funktionen sind daher noch nicht
		vollständig verfügbar.
	</p>
	<p>
		Vielen Dank für Ihr Verständnis. Bei Fragen erreichen Sie uns unter
		<a href="mailto:info@fv-hochheider-busch.de">info@fv-hochheider-busch.de</a>.
	</p>
</section>

<style>
	.notice {
		margin-top: 1rem;
		background: #fff8ef;
		border: 1px solid var(--accent-soft);
		border-radius: 12px;
		padding: 1rem;
	}

	h3 {
		margin-top: 0;
		margin-bottom: 0.45rem;
	}

	p {
		margin-top: 0;
	}
</style>
