<script lang="ts">
	import '../app.css';

	let { children } = $props();
</script>

<svelte:head>
	<title>SBF Pflach - Zweigverein Fussball</title>
	<meta name="description" content="Sport- und Bergfreunde Pflach - Zweigverein Fussball. Seit 1975 im Ausserferner Fussball." />
</svelte:head>

{@render children()}
