<script lang="ts">
	let mobileMenuOpen = $state(false);
</script>

<div class="w-full min-h-screen bg-white text-gray-900 font-sans flex flex-col">
	<!-- Navigation -->
	<nav class="fixed top-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-sm border-b border-border shadow-sm">
		<div class="max-w-3xl mx-auto px-4 sm:px-6">
			<div class="flex items-center justify-between h-14">
				<div class="flex items-center gap-2">
					<img src="/logo.png" alt="SBF Pflach" class="w-8 h-8" />
					<span class="font-bold text-sm sm:text-base">SBF Pflach</span>
				</div>
				<div class="hidden sm:flex items-center gap-6">
					<a href="#verein" class="text-sm font-medium text-muted hover:text-primary transition-colors">Verein</a>
					<a href="#kontakt" class="text-sm font-medium text-muted hover:text-primary transition-colors">Kontakt</a>
				</div>
				<button class="sm:hidden p-2" onclick={() => (mobileMenuOpen = !mobileMenuOpen)} aria-label="Menu">
					<svg class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
						{#if mobileMenuOpen}
							<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
						{:else}
							<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
						{/if}
					</svg>
				</button>
			</div>
			{#if mobileMenuOpen}
				<div class="sm:hidden py-3 border-t border-border">
					<a href="#verein" class="block py-2 text-sm font-medium text-muted hover:text-primary" onclick={() => (mobileMenuOpen = false)}>Verein</a>
					<a href="#kontakt" class="block py-2 text-sm font-medium text-muted hover:text-primary" onclick={() => (mobileMenuOpen = false)}>Kontakt</a>
				</div>
			{/if}
		</div>
	</nav>

	<!-- Logo + Name -->
	<section class="pt-28 pb-16 flex flex-col items-center text-center px-4">
		<img src="/logo.png" alt="SBF Pflach Logo" class="w-36 sm:w-44 mb-6" />
		<h1 class="text-2xl sm:text-3xl font-black tracking-tight mb-1">Sport- und Bergfreunde Pflach</h1>
		<p class="text-muted text-sm sm:text-base">Zweigverein Fussball</p>
	</section>

	<!-- Verein -->
	<section id="verein" class="max-w-2xl mx-auto w-full px-4 sm:px-6 pb-20">
		<div class="space-y-4">
			{#each [
				{ label: 'Gegruendet', value: '1975 &middot; 50-Jahr-Jubilaeum 2025' },
				{ label: 'Sportanlage', value: 'Alte Strasse, 6600 Pflach &middot; Rasenplatz mit Flutlicht' },
				{ label: 'Nachwuchs', value: 'SPG Pflach&ndash;Lechaschau&ndash;Vils &middot; 83 Kinder, 14 Trainer:innen' },
				{ label: 'Liga', value: 'Ausserferner Fussball Liga (AFL)' }
			] as item}
				<div class="border-b border-border pb-4">
					<div class="text-xs font-semibold uppercase tracking-wider text-primary mb-1">{item.label}</div>
					<div class="text-sm text-gray-700">{@html item.value}</div>
				</div>
			{/each}
		</div>
	</section>

	<!-- Kontakt -->
	<section id="kontakt" class="max-w-2xl mx-auto w-full px-4 sm:px-6 pb-20">
		<h2 class="text-lg font-bold mb-4">Kontakt</h2>
		<div class="space-y-2 text-sm text-gray-700">
			<p><span class="font-medium">Obfrau:</span> Martina Heim</p>
			<p><span class="font-medium">Telefon:</span> <a href="tel:+436642753227" class="text-primary hover:underline">0664 / 275 32 27</a></p>
			<p><span class="font-medium">E-Mail:</span> <a href="mailto:fussball.pflach@gmx.at" class="text-primary hover:underline">fussball.pflach@gmx.at</a></p>
		</div>
	</section>

	<!-- Spacer -->
	<div class="flex-1"></div>

	<!-- Impressum / Footer -->
	<footer class="border-t border-border py-6 text-center text-xs text-muted px-4">
		<p class="font-medium text-gray-700 mb-1">Sport- und Bergfreunde Pflach &middot; ZV Fussball</p>
		<p>Rheintalweg 13a, 6600 Pflach &middot; OeFB-Vereins-ID 6171</p>
		<p>Obfrau: Martina Heim &middot; fussball.pflach@gmx.at</p>
	</footer>
</div>
