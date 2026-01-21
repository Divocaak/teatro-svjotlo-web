<h1>
	Teatro&nbsp;
	<span class="glow r" data-txt="/">/</span>
	<span class="glow g" data-txt="/">/</span>
	<span class="glow b" data-txt="/">/</span><br />
	Svjötlo
</h1>

<style>
	h1 {
		font-family: arial;
		font-size: 250px;
		text-align: end;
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
