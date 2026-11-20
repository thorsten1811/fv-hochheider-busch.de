<section id="spenden" class="donation" aria-labelledby="spenden-titel">
	<div>
		<h3 id="spenden-titel">Spenden</h3>
		<p>
			Mit Ihrer Spende unterstützen Sie Projekte, Spielmaterialien und besondere Aktionen für die
			Kinder der Kita am Hochheider Busch. Vielen Dank für Ihre Unterstützung!
		</p>
	</div>

	<div class="bank-details">
		<h4>Spenden per Überweisung</h4>
		<dl>
			<dt>Kontoinhaber</dt>
			<dd>Förderverein Kita Am Hochheider</dd>
			<dt>IBAN</dt>
			<dd class="iban">DE94 8306 5408 0007 0083 50</dd>
			<dt>Verwendungszweck</dt>
			<dd>Spende</dd>
		</dl>
	</div>
</section>

<style>
	.donation {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(min(100%, 16rem), 1fr));
		gap: 1rem 1.5rem;
		align-items: start;
		margin-top: 1.5rem;
		padding: clamp(1rem, 3vw, 1.5rem);
		background: var(--surface-soft);
		border: 1px solid var(--border);
		border-radius: 12px;
	}

	.donation h3 {
		margin: 0 0 0.45rem;
		color: var(--primary);
	}

	.donation p {
		margin: 0;
	}

	.bank-details {
		padding: 1rem;
		background: var(--surface);
		border: 1px solid var(--border);
		border-radius: 10px;
	}

	.bank-details h4 {
		margin: 0 0 0.65rem;
	}

	dl {
		display: grid;
		gap: 0.15rem;
		margin: 0;
	}

	dt {
		color: var(--text-muted);
		font-size: 0.875rem;
	}

	dd {
		margin: 0;
		font-weight: 700;
	}

	dd + dt {
		margin-top: 0.45rem;
	}

	.iban {
		font-variant-numeric: tabular-nums;
		overflow-wrap: anywhere;
	}
</style>
