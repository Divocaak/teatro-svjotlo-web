<script>
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

{@render children()}

<style>
	:global(:root){
		--black: #242526;
		--white: #f6f6f6;

		--red: #e92d2f;
		--green: #00ac4d;
		--blue: #0a61ac;
	}

	:global(body){
		background-color: var(--black);
		color: var(--white);
	}
</style>