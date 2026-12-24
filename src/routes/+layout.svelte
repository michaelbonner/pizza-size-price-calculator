<script lang="ts">
	import '../app.css';

	let { children } = $props();
</script>

<svelte:head>
	<title>Pizza Size Price Calculator | Compare Pizza Deals</title>
	<meta
		name="description"
		content="Compare pizza sizes and prices to find the best deal. See the cost per square inch, price per person, total area, and how many people each order feeds."
	/>
	<meta name="author" content="Michael Bonner" />
	<meta name="robots" content="index, follow" />
	<meta property="og:title" content="Pizza Size Price Calculator" />
	<meta
		property="og:description"
		content="Which pizza is the best deal? Compare sizes, prices, servings, and cost per square inch in seconds."
	/>
	<meta property="og:image" content="https://pizza.michaelbonner.dev/og-image.jpg" />
	<meta property="og:image:secure_url" content="https://pizza.michaelbonner.dev/og-image.jpg" />
	<meta property="og:url" content="https://pizza.michaelbonner.dev/" />
	<meta property="og:type" content="website" />
	<meta property="og:site_name" content="Pizza Size Price Calculator" />
	<meta property="og:locale" content="en_US" />
	<meta property="og:image:width" content="1200" />
	<meta property="og:image:height" content="630" />
	<meta
		property="og:image:alt"
		content="Pizza Size Price Calculator with two differently sized pepperoni pizzas and the words Compare pizza deals."
	/>
	<meta property="og:image:type" content="image/jpeg" />
	<meta name="twitter:card" content="summary_large_image" />
	<meta name="twitter:title" content="Pizza Size Price Calculator" />
	<meta
		name="twitter:description"
		content="Which pizza is the best deal? Compare sizes, prices, servings, and cost per square inch in seconds."
	/>
	<meta name="twitter:image" content="https://pizza.michaelbonner.dev/og-image.jpg" />
	<meta
		name="twitter:image:alt"
		content="Pizza Size Price Calculator with two differently sized pepperoni pizzas and the words Compare pizza deals."
	/>
	<meta name="color-scheme" content="light only" />
	<meta name="theme-color" content="#FDF8E8" />

	<link rel="canonical" href="https://pizza.michaelbonner.dev/" />
	<script type="application/ld+json">
		{
			"@context": "https://schema.org",
			"@graph": [
				{
					"@type": "WebSite",
					"@id": "https://pizza.michaelbonner.dev/#website",
					"url": "https://pizza.michaelbonner.dev/",
					"name": "Pizza Size Price Calculator",
					"description": "Compare pizza sizes and prices to find the best deal.",
					"inLanguage": "en-US"
				},
				{
					"@type": "WebApplication",
					"@id": "https://pizza.michaelbonner.dev/#app",
					"url": "https://pizza.michaelbonner.dev/",
					"name": "Pizza Size Price Calculator",
					"description": "Compare pizza sizes and prices by cost per square inch, price per person, total area, and estimated servings.",
					"applicationCategory": "UtilitiesApplication",
					"operatingSystem": "Any",
					"browserRequirements": "Requires JavaScript",
					"isAccessibleForFree": true,
					"inLanguage": "en-US",
					"image": "https://pizza.michaelbonner.dev/og-image.jpg",
					"isPartOf": { "@id": "https://pizza.michaelbonner.dev/#website" },
					"creator": {
						"@type": "Person",
						"name": "Michael Bonner",
						"url": "https://michaelbonner.dev/"
					}
				}
			]
		}
	</script>
</svelte:head>

<div
	aria-hidden="true"
	class="pointer-events-none fixed inset-0 -z-10 overflow-hidden print:hidden"
>
	<svg
		viewBox="0 0 360 360"
		class="absolute -top-20 -right-20 size-80 sm:-top-16 sm:-right-16 sm:size-[26rem]"
		fill="none"
	>
		<path d="M180 180 L180 28 A152 152 0 0 1 311.6 104 Z" fill="#f59e0b" fill-opacity="0.1" />
		<g stroke="#92400e" stroke-opacity="0.16" stroke-width="1.25">
			<circle cx="180" cy="180" r="152" stroke-dasharray="6 6" />
			<circle cx="180" cy="180" r="118" />
			<circle cx="180" cy="180" r="88" stroke-dasharray="4 4" />
			<line x1="180" y1="18" x2="180" y2="342" stroke-opacity="0.1" />
			<line x1="18" y1="180" x2="342" y2="180" stroke-opacity="0.1" />
			<circle cx="180" cy="180" r="3" fill="#92400e" fill-opacity="0.2" />
		</g>
	</svg>

	<svg
		viewBox="0 0 360 360"
		class="absolute -bottom-24 -left-24 size-80 sm:-bottom-20 sm:-left-20 sm:size-[26rem]"
		fill="none"
	>
		<path d="M180 180 L300 180 A120 120 0 0 1 240 283.9 Z" fill="#ea580c" fill-opacity="0.08" />
		<g stroke="#92400e" stroke-opacity="0.16" stroke-width="1.25">
			<circle cx="180" cy="180" r="144" />
			<circle cx="180" cy="180" r="108" stroke-dasharray="5 5" />
			<circle cx="180" cy="180" r="72" />
			<line x1="36" y1="180" x2="324" y2="180" stroke-opacity="0.1" />
			<line x1="180" y1="36" x2="180" y2="324" stroke-opacity="0.1" />
		</g>
	</svg>
</div>

<main class="px-4 sm:px-8">
	<div class="mx-auto max-w-7xl py-8">
		{@render children?.()}
	</div>
</main>
<footer class="px-4 pb-10 sm:px-8">
	<p
		class="mx-auto w-fit max-w-full rounded-2xl bg-white/70 px-5 py-3 text-center text-sm text-pretty text-amber-950 shadow-sm ring-1 ring-amber-900/10 backdrop-blur-lg sm:text-base"
	>
		Made with 🧀 by
		<a
			class="font-semibold underline decoration-amber-900/30 underline-offset-2 hover:decoration-amber-900"
			href="https://michaelbonner.dev"
		>
			Michael Bonner
		</a>
		at
		<a
			class="font-semibold underline decoration-amber-900/30 underline-offset-2 hover:decoration-amber-900"
			href="https://bootpackdigital.com"
		>
			Bootpack Digital
		</a>
	</p>
</footer>
