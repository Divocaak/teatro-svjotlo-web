<script>
	import { onDestroy, onMount } from 'svelte';
	import { gsap } from 'gsap';
	import { ScrollTrigger } from 'gsap/ScrollTrigger';
	import { SplitText } from 'gsap/SplitText';

	gsap.registerPlugin(ScrollTrigger, SplitText);

	let hero;
	let slashes;
	let svjotlo;

	let ctx;

	onMount(() => {
		ctx = gsap.context(() => {
			let split = SplitText.create(slashes, { type: 'chars' });
			gsap.set(split.chars, {
				autoAlpha: 0
			});

			const tl = gsap.timeline({
				scrollTrigger: {
					trigger: hero,
					start: 'top top',
					end: '+=200%', // controls how long it stays pinned
					pin: true,
					scrub: true,
					anticipatePin: 1
					/* markers: true */
				}
			});

			let splitTeatro = SplitText.create('.teatro', { type: 'chars' });
			tl.from(splitTeatro.chars, {
				y: 15,
				autoAlpha: 0,
				stagger: 0.05
			});

			tl.to(split.chars, {
				autoAlpha: 1,
				stagger: 0.15,
				duration: 0.3,
				ease: 'power2.out'
			});

			tl.fromTo(
				split.chars,
				{
					filter: 'drop-shadow(0 0 40px currentColor)',
					duration: 0.6
				},
				{
					filter: 'drop-shadow(0 0 12px currentColor)',
					stagger: 0.15,
					duration: 0.6,
					ease: 'power2.out'
				},
				'<+=0.1'
			);

			tl.to(
				svjotlo,
				{
					opacity: 1,
					duration: .5,
					ease: 'power2.out',
					filter: 'drop-shadow(0 0 2px currentColor)'
				},
				'<.2'
			);
		});
	});

	onDestroy(() => ctx?.revert());
</script>

<h1 class="hero" bind:this={hero}>
	<span class="word teatro">Teatro&nbsp;</span>
	<span class="slashes" bind:this={slashes}>
		<span class="glow r">/</span>
		<span class="glow g">/</span>
		<span class="glow b">/</span>
	</span>
	<br />
	<span class="word svjotlo" bind:this={svjotlo}>Svjötlo</span>
</h1>

<section id="content">tady nejakej content, taky animovanej</section>

<style>
	.hero {
		line-height: 1.1;
		font-family: arial;
		font-size: 150px;
		text-align: center;
	}

	.svjotlo {
		opacity: 0;
	}

	.glow {
		position: relative;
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

	#content {
		/* border: 1px solid black; */
		width: 100%;
		height: 1000px;
	}
</style>
