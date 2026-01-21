<script>
	import { onMount } from 'svelte';
	import gsap from 'gsap';
	import { ScrollTrigger } from 'gsap/ScrollTrigger';

	gsap.registerPlugin(ScrollTrigger);

	let hero;
	let slashes;
	let svjotlo;

	let sections = [1, 2, 3, 4, 5, 6];

	onMount(() => {
		const tl = gsap.timeline({
			scrollTrigger: {
				trigger: hero,
				start: 'top top',
				end: '+=200%', // controls how long it stays pinned
				pin: true,
				scrub: true,
				anticipatePin: 1
			}
		});

		tl.to(slashes, {
			opacity: 1,
			stagger: 0.15,
			ease: 'power2.out'
		});
		tl.to(
			slashes,
			{
				textShadow: '0 0 20px currentColor',
				repeat: 1,
				yoyo: true,
				duration: 0.2
			},
			'<'
		);

		tl.to(
			svjotlo,
			{
				opacity: 1,
				duration: 1,
				ease: 'power2.out'
			},
			'-=0.3'
		);
	});
</script>

<h1 class="hero" bind:this={hero}>
	<span class="word teatro">Teatro&nbsp;</span>
	<span class="slashes" bind:this={slashes}>
		<span class="glow r" data-txt="/">/</span>
		<span class="glow g" data-txt="/">/</span>
		<span class="glow b" data-txt="/">/</span>
	</span>
	<br />
	<span class="word svjotlo" bind:this={svjotlo}>Svjötlo</span>
</h1>

<style>
	.hero {
		line-height: 1.1;
		font-family: arial;
		font-size: 150px;
		text-align: center;
	}

	.slashes,
	.svjotlo {
		opacity: 0;
	}

	.glow {
		position: relative;
	}

	.glow::before {
		content: attr(data-txt);
		position: absolute;
		inset: 0;
		filter: blur(8px);
		opacity: 0.9;
		z-index: -1;
	}

	.glow::after {
		content: attr(data-txt);
		position: absolute;
		inset: 0;
		filter: blur(24px);
		opacity: 0.6;
		z-index: -2;
	}

	.glow.r {
		color: var(--red);
	}
	.glow.g {
		color: var(--green);
	}
	.glow.b {
		color: var(--blue);
	}
</style>
