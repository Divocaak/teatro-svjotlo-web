<script>
	import favicon from '$lib/assets/favicon.svg';
	import { onMount, onDestroy } from 'svelte';
	import gsap from 'gsap';
	import { ScrollTrigger } from 'gsap/ScrollTrigger';
	import { ScrollSmoother } from 'gsap/ScrollSmoother';

	let { children } = $props();

	gsap.registerPlugin(ScrollTrigger, ScrollSmoother);

	let smoother;

	onMount(() => {
		smoother = ScrollSmoother.create({
			wrapper: '#smooth-wrapper',
			content: '#smooth-content',
			smooth: 1.2,
			effects: true,
			normalizeScroll: true
		});

		ScrollTrigger.refresh();
	});

	onDestroy(() => {
		smoother?.kill();
		ScrollTrigger.getAll().forEach((t) => t.kill());
	});
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<div id="smooth-wrapper">
	<div id="smooth-content">
		{@render children()}
	</div>
</div>

<style>
	:global(:root) {
		--black: #242526;
		--white: #f6f6f6;

		--red: #e92d2f;
		--green: #00ac4d;
		--blue: #0a61ac;

		--general-px: 3rem;
	}

	:global(body) {
		background-color: var(--black);
		color: var(--white);
		margin: 0;
		overflow: hidden; /* REQUIRED */
	}

	:global(html, body) {
		height: 100%;
	}

	#smooth-wrapper {
		height: 100vh;
		overflow: hidden;
	}

	#smooth-content {
		will-change: transform;
		
		/* margin: 0 var(--general-px);
		width: calc(100% - 2 * var(--general-px)); */
	}
</style>
