<script lang="ts">
	let mobileMenuOpen = $state(false);

	const navLinks = [
		{ label: 'Verein', href: '#verein' },
		{ label: 'Mannschaft', href: '#mannschaft' },
		{ label: 'Nachwuchs', href: '#nachwuchs' },
		{ label: 'Mitmachen', href: '#mitmachen' },
		{ label: 'Kontakt', href: '#kontakt' }
	];

	const tableData = [
		{ pos: 1, team: 'SV Weissenbach', sp: 15, td: '+28', pts: 33 },
		{ pos: 2, team: 'FC International', sp: 15, td: '+22', pts: 30 },
		{ pos: 3, team: 'SC Breitenwang', sp: 15, td: '+12', pts: 27 },
		{ pos: 4, team: 'SV Elmen', sp: 15, td: '+8', pts: 25 },
		{ pos: 5, team: 'SBF Pflach', sp: 15, td: '+20', pts: 24, highlight: true },
		{ pos: 6, team: '1. FC Tannheim', sp: 15, td: '-2', pts: 18 },
		{ pos: 7, team: 'FC Hoefen', sp: 15, td: '-10', pts: 15 },
		{ pos: 8, team: 'SC Ehenbichl', sp: 15, td: '-18', pts: 9 },
		{ pos: 9, team: 'SPG Steeg/Holzgau', sp: 15, td: '-30', pts: 6 }
	];
</script>

<div class="w-full min-h-screen bg-white text-gray-900 font-sans">
	<!-- Navigation -->
	<nav class="fixed top-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-sm border-b border-border shadow-sm">
		<div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
			<div class="flex items-center justify-between h-16">
				<div class="flex items-center gap-3">
					<img src="/logo.png" alt="SBF Pflach" class="w-10 h-10" />
					<span class="font-bold text-lg hidden sm:block">SBF Pflach</span>
				</div>
				<div class="hidden md:flex items-center gap-8">
					{#each navLinks as link}
						<a href={link.href} class="text-sm font-medium text-muted hover:text-primary transition-colors">
							{link.label}
						</a>
					{/each}
				</div>
				<button class="md:hidden p-2" onclick={() => (mobileMenuOpen = !mobileMenuOpen)}>
					<svg class="w-6 h-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
						{#if mobileMenuOpen}
							<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
						{:else}
							<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
						{/if}
					</svg>
				</button>
			</div>
			{#if mobileMenuOpen}
				<div class="md:hidden py-4 border-t border-border">
					{#each navLinks as link}
						<a href={link.href} class="block py-2 text-sm font-medium text-muted hover:text-primary" onclick={() => (mobileMenuOpen = false)}>
							{link.label}
						</a>
					{/each}
				</div>
			{/if}
		</div>
	</nav>

	<!-- Hero -->
	<section class="relative pt-16 min-h-[80vh] flex items-center bg-gradient-to-br from-gray-900 via-[#2d1215] to-gray-900 overflow-hidden">
		<div class="absolute inset-0 opacity-10">
			<div class="absolute top-1/4 left-1/4 w-96 h-96 rounded-full bg-primary blur-[120px]"></div>
			<div class="absolute bottom-1/4 right-1/4 w-64 h-64 rounded-full bg-primary blur-[100px]"></div>
		</div>
		<div class="relative max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-20 text-center">
			<img src="/logo.png" alt="SBF Pflach Logo" class="w-28 sm:w-36 mx-auto mb-8 drop-shadow-2xl" />
			<h1 class="text-4xl sm:text-5xl lg:text-7xl font-black text-white mb-4 tracking-tight">
				Sport- und Bergfreunde
				<span class="block text-primary">Pflach</span>
			</h1>
			<p class="text-lg sm:text-xl text-white/70 max-w-2xl mx-auto mb-8">
				Zweigverein Fussball &middot; Seit 1975 &middot; Ausserferner Fussball Liga
			</p>
			<div class="flex flex-col sm:flex-row gap-4 justify-center">
				<a href="#mitmachen" class="inline-flex items-center justify-center px-8 py-3 rounded-lg bg-primary text-white font-semibold hover:bg-primary-dark transition-colors">
					Mitmachen
				</a>
				<a href="#verein" class="inline-flex items-center justify-center px-8 py-3 rounded-lg border border-white/30 text-white font-semibold hover:bg-white/10 transition-colors">
					Mehr erfahren
				</a>
			</div>
		</div>
	</section>

	<!-- Ergebnis + Saison -->
	<section class="relative -mt-12 z-10 max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
		<div class="grid grid-cols-1 md:grid-cols-2 gap-4">
			<div class="bg-white rounded-xl shadow-lg border border-border p-6">
				<div class="text-xs font-semibold uppercase tracking-wider text-primary mb-3">Letztes Ergebnis</div>
				<div class="flex items-center justify-between">
					<div class="text-center flex-1">
						<div class="font-bold text-sm">FC International</div>
					</div>
					<div class="px-4 py-2 bg-surface rounded-lg">
						<span class="text-2xl font-black">2 : 1</span>
					</div>
					<div class="text-center flex-1">
						<div class="font-bold text-sm text-primary">SBF Pflach</div>
					</div>
				</div>
				<div class="text-xs text-muted text-center mt-3">07.06.2026 &middot; Spieltag 16</div>
			</div>
			<div class="bg-primary rounded-xl shadow-lg p-6 text-white">
				<div class="text-xs font-semibold uppercase tracking-wider text-white/70 mb-3">Saison 2025/26</div>
				<div class="grid grid-cols-3 gap-4 text-center">
					<div>
						<div class="text-3xl font-black">5.</div>
						<div class="text-xs text-white/70">Platz</div>
					</div>
					<div>
						<div class="text-3xl font-black">45:25</div>
						<div class="text-xs text-white/70">Tore</div>
					</div>
					<div>
						<div class="text-3xl font-black">24</div>
						<div class="text-xs text-white/70">Punkte</div>
					</div>
				</div>
			</div>
		</div>
	</section>

	<!-- Verein -->
	<section id="verein" class="py-24 max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
		<div class="text-center mb-16">
			<h2 class="text-3xl sm:text-4xl font-black mb-4">Unser Verein</h2>
			<p class="text-muted max-w-2xl mx-auto">
				Seit 1959 das Sportzentrum von Pflach. Der Zweigverein Fussball besteht seit 1975
				und feierte 2025 sein 50-jaehriges Jubilaeum.
			</p>
		</div>
		<div class="grid grid-cols-1 md:grid-cols-3 gap-8">
			<div class="bg-white rounded-xl border border-border p-8 hover:shadow-lg hover:border-primary/30 transition-all">
				<div class="w-14 h-14 rounded-lg bg-primary/10 flex items-center justify-center text-primary mb-5">
					<svg class="w-8 h-8" fill="none" viewBox="0 0 24 24" stroke="currentColor">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
					</svg>
				</div>
				<h3 class="text-xl font-bold mb-3">Geschichte</h3>
				<p class="text-muted text-sm leading-relaxed">
					Gegruendet 1959 durch Paul Schuler. Der ZV Fussball startete 1975 und holte 1983/84
					den Doppelsieg aus Liga-Cup und Meistertitel in der Bezirksliga.
				</p>
			</div>
			<div class="bg-white rounded-xl border border-border p-8 hover:shadow-lg hover:border-primary/30 transition-all">
				<div class="w-14 h-14 rounded-lg bg-primary/10 flex items-center justify-center text-primary mb-5">
					<svg class="w-8 h-8" fill="none" viewBox="0 0 24 24" stroke="currentColor">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M3.75 21h16.5M4.5 3h15M5.25 3v18m13.5-18v18M9 6.75h1.5m-1.5 3h1.5m-1.5 3h1.5m3-6H15m-1.5 3H15m-1.5 3H15M9 21v-3.375c0-.621.504-1.125 1.125-1.125h3.75c.621 0 1.125.504 1.125 1.125V21" />
					</svg>
				</div>
				<h3 class="text-xl font-bold mb-3">Sportanlage</h3>
				<p class="text-muted text-sm leading-relaxed">
					Rasen- und Trainingsplatz mit Flutlichtanlage, modernes Clubheim &ndash;
					grossteils in Eigenregie errichtet. Alte Strasse, 6600 Pflach.
				</p>
			</div>
			<div class="bg-white rounded-xl border border-border p-8 hover:shadow-lg hover:border-primary/30 transition-all">
				<div class="w-14 h-14 rounded-lg bg-primary/10 flex items-center justify-center text-primary mb-5">
					<svg class="w-8 h-8" fill="none" viewBox="0 0 24 24" stroke="currentColor">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M16.5 18.75h-9m9 0a3 3 0 013 3h-15a3 3 0 013-3m9 0v-3.375c0-.621-.504-1.125-1.125-1.125h-.871M7.5 18.75v-3.375c0-.621.504-1.125 1.125-1.125h.872m5.007 0H9.497m5.007 0a7.454 7.454 0 01-.982-3.172M9.497 14.25a7.454 7.454 0 00.981-3.172M5.25 4.236c-.982.143-1.954.317-2.916.52A6.003 6.003 0 007.73 9.728M5.25 4.236V4.5c0 2.108.966 3.99 2.48 5.228M5.25 4.236V2.721C7.456 2.41 9.71 2.25 12 2.25c2.291 0 4.545.16 6.75.47v1.516M18.75 4.236c.982.143 1.954.317 2.916.52A6.003 6.003 0 0016.27 9.728M18.75 4.236V4.5c0 2.108-.966 3.99-2.48 5.228m0 0a6.003 6.003 0 01-3.77 1.522m0 0a6.003 6.003 0 01-3.77-1.522" />
					</svg>
				</div>
				<h3 class="text-xl font-bold mb-3">Real Madrid Clinic</h3>
				<p class="text-muted text-sm leading-relaxed">
					2025 Austragungsort einer offiziellen Fundacion Real Madrid Clinic &ndash;
					internationales Fussball-Training direkt in Pflach.
				</p>
			</div>
		</div>
	</section>

	<!-- Mannschaft / Tabelle -->
	<section id="mannschaft" class="py-24 bg-surface">
		<div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
			<div class="text-center mb-16">
				<h2 class="text-3xl sm:text-4xl font-black mb-4">Kampfmannschaft</h2>
				<p class="text-muted max-w-2xl mx-auto">
					Ausserferner Fussball Liga &middot; Saison 2025/26
				</p>
			</div>
			<div class="max-w-3xl mx-auto bg-white rounded-xl shadow-sm border border-border overflow-hidden">
				<div class="overflow-x-auto">
					<table class="w-full text-sm">
						<thead>
							<tr class="bg-accent text-white">
								<th class="py-3 px-4 text-left font-semibold">#</th>
								<th class="py-3 px-4 text-left font-semibold">Mannschaft</th>
								<th class="py-3 px-4 text-center font-semibold">Sp</th>
								<th class="py-3 px-4 text-center font-semibold">TD</th>
								<th class="py-3 px-4 text-center font-semibold">Pkt</th>
							</tr>
						</thead>
						<tbody>
							{#each tableData as row}
								<tr class="border-t border-border {row.highlight ? 'bg-primary/5 font-bold' : 'hover:bg-surface'}">
									<td class="py-3 px-4">{row.pos}</td>
									<td class="py-3 px-4 {row.highlight ? 'text-primary' : ''}">{row.team}</td>
									<td class="py-3 px-4 text-center">{row.sp}</td>
									<td class="py-3 px-4 text-center">{row.td}</td>
									<td class="py-3 px-4 text-center font-semibold">{row.pts}</td>
								</tr>
							{/each}
						</tbody>
					</table>
				</div>
				<div class="text-center py-4 border-t border-border">
					<span class="text-xs text-muted">6 Siege &middot; 6 Unentschieden &middot; 3 Niederlagen</span>
				</div>
			</div>
		</div>
	</section>

	<!-- Nachwuchs -->
	<section id="nachwuchs" class="py-24 max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
		<div class="text-center mb-16">
			<h2 class="text-3xl sm:text-4xl font-black mb-4">Nachwuchs</h2>
			<p class="text-muted max-w-2xl mx-auto">
				83 Kinder, 14 Trainerinnen und Trainer. Gemeinsam staerker durch die
				Spielgemeinschaft Pflach&ndash;Lechaschau&ndash;Vils.
			</p>
		</div>
		<div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
			<div class="bg-gradient-to-br from-primary to-primary-dark rounded-xl p-8 sm:p-10 text-white">
				<div class="text-xs font-semibold uppercase tracking-wider text-white/60 mb-6">
					Spielgemeinschaft seit Juli 2025
				</div>
				<h3 class="text-2xl sm:text-3xl font-black mb-6">&ldquo;Gemeinsam staerker&rdquo;</h3>
				<p class="text-white/80 leading-relaxed mb-8">
					Pflach, Lechaschau und Vils buendeln ihre Kraefte: mehr Spielpraxis,
					altersgerechte Teams, bessere Trainingsbedingungen. Die Kinder bleiben im
					Stammverein, profitieren aber vom groesseren Umfeld.
				</p>
				<div class="grid grid-cols-2 gap-6">
					<div>
						<div class="text-4xl font-black">83</div>
						<div class="text-sm text-white/60">Kinder</div>
					</div>
					<div>
						<div class="text-4xl font-black">14</div>
						<div class="text-sm text-white/60">Trainer:innen</div>
					</div>
				</div>
			</div>
			<div class="space-y-4">
				{#each [
					{ title: 'Sportliche Entwicklung', desc: 'Altersgerechtes Training mit Fokus auf Spass und individuelle Staerken.' },
					{ title: 'Persoenliche Entwicklung', desc: 'Teamgeist, Fairplay und Freundschaft stehen im Mittelpunkt.' },
					{ title: 'Bessere Infrastruktur', desc: 'Drei Vereine teilen Ressourcen fuer optimale Bedingungen.' },
					{ title: 'Entlastung fuer Eltern und Vereine', desc: 'Gemeinsame Organisation von Training und Spielbetrieb.' }
				] as item}
					<div class="bg-white border border-border rounded-xl p-6 hover:shadow-md hover:border-primary/30 transition-all">
						<div class="flex items-start gap-4">
							<div class="w-2 h-2 mt-2 rounded-full bg-primary shrink-0"></div>
							<div>
								<h4 class="font-bold mb-1">{item.title}</h4>
								<p class="text-sm text-muted">{item.desc}</p>
							</div>
						</div>
					</div>
				{/each}
			</div>
		</div>
	</section>

	<!-- Mitmachen -->
	<section id="mitmachen" class="py-24 bg-surface">
		<div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
			<div class="text-center mb-16">
				<h2 class="text-3xl sm:text-4xl font-black mb-4">Mitmachen</h2>
				<p class="text-muted max-w-2xl mx-auto">
					Egal ob als Spieler:in, Trainer:in, Mitglied oder Sponsor &ndash; wir freuen uns auf dich!
				</p>
			</div>
			<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
				{#each [
					{ emoji: '⚽', title: 'Kind anmelden', desc: 'Schnuppertraining jederzeit moeglich. Einfach vorbeikommen!' },
					{ emoji: '🏅', title: 'Trainer:in werden', desc: 'Wir suchen immer engagierte Betreuer:innen fuer unseren Nachwuchs.' },
					{ emoji: '🤝', title: 'Mitglied werden', desc: 'Unterstuetze den Verein als Mitglied und werde Teil der SBF-Familie.' },
					{ emoji: '⭐', title: 'Sponsor werden', desc: 'Sichtbarkeit fuer dein Unternehmen und Unterstuetzung fuer den Nachwuchs.' }
				] as item}
					<div class="bg-white rounded-xl border border-border p-6 text-center hover:shadow-lg hover:-translate-y-1 transition-all">
						<div class="text-4xl mb-4">{item.emoji}</div>
						<h3 class="font-bold mb-2">{item.title}</h3>
						<p class="text-sm text-muted">{item.desc}</p>
					</div>
				{/each}
			</div>
		</div>
	</section>

	<!-- Kontakt -->
	<section id="kontakt" class="py-24 max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
		<div class="text-center mb-16">
			<h2 class="text-3xl sm:text-4xl font-black mb-4">Kontakt</h2>
		</div>
		<div class="grid grid-cols-1 md:grid-cols-3 gap-8 max-w-4xl mx-auto">
			<div class="text-center">
				<div class="w-14 h-14 mx-auto rounded-full bg-primary/10 flex items-center justify-center text-primary mb-4">
					<svg class="w-6 h-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M15.75 6a3.75 3.75 0 11-7.5 0 3.75 3.75 0 017.5 0zM4.501 20.118a7.5 7.5 0 0114.998 0A17.933 17.933 0 0112 21.75c-2.676 0-5.216-.584-7.499-1.632z" />
					</svg>
				</div>
				<h3 class="font-bold mb-1">Obfrau</h3>
				<p class="text-sm text-muted">Martina Heim</p>
				<a href="tel:+436642753227" class="text-sm text-primary hover:underline">0664 / 275 32 27</a>
			</div>
			<div class="text-center">
				<div class="w-14 h-14 mx-auto rounded-full bg-primary/10 flex items-center justify-center text-primary mb-4">
					<svg class="w-6 h-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M21.75 6.75v10.5a2.25 2.25 0 01-2.25 2.25h-15a2.25 2.25 0 01-2.25-2.25V6.75m19.5 0A2.25 2.25 0 0019.5 4.5h-15a2.25 2.25 0 00-2.25 2.25m19.5 0v.243a2.25 2.25 0 01-1.07 1.916l-7.5 4.615a2.25 2.25 0 01-2.36 0L3.32 8.91a2.25 2.25 0 01-1.07-1.916V6.75" />
					</svg>
				</div>
				<h3 class="font-bold mb-1">E-Mail</h3>
				<a href="mailto:fussball.pflach@gmx.at" class="text-sm text-primary hover:underline">fussball.pflach@gmx.at</a>
			</div>
			<div class="text-center">
				<div class="w-14 h-14 mx-auto rounded-full bg-primary/10 flex items-center justify-center text-primary mb-4">
					<svg class="w-6 h-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M15 10.5a3 3 0 11-6 0 3 3 0 016 0z" />
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M19.5 10.5c0 7.142-7.5 11.25-7.5 11.25S4.5 17.642 4.5 10.5a7.5 7.5 0 1115 0z" />
					</svg>
				</div>
				<h3 class="font-bold mb-1">Sportplatz</h3>
				<p class="text-sm text-muted">Alte Strasse</p>
				<p class="text-sm text-muted">6600 Pflach</p>
			</div>
		</div>
		<div class="mt-12 flex justify-center">
			<a
				href="https://www.facebook.com/sbfpflach"
				target="_blank"
				rel="noopener noreferrer"
				aria-label="SBF Pflach auf Facebook"
				class="w-12 h-12 rounded-full bg-surface flex items-center justify-center text-muted hover:bg-primary hover:text-white transition-colors"
			>
				<svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
					<path d="M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.47h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.47h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z" />
				</svg>
			</a>
		</div>
	</section>

	<!-- Footer -->
	<footer class="bg-accent text-white py-8">
		<div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
			<div class="flex flex-col sm:flex-row items-center justify-between gap-4">
				<div class="flex items-center gap-3">
					<img src="/logo.png" alt="SBF Pflach" class="w-8 h-8" />
					<span class="text-sm font-medium">Sport- und Bergfreunde Pflach &middot; ZV Fussball</span>
				</div>
				<div class="text-sm text-white/50">Rheintalweg 13a, 6600 Pflach &middot; OeFB-ID 6171</div>
			</div>
		</div>
	</footer>
</div>
