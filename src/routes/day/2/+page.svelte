<script lang="ts">
	import { goto } from '$app/navigation';
	import { ChevronLeft, ChevronRight } from '@lucide/svelte';

	// NOTE: CHANGE THIS
	const DAY = 2;
	const DESCRIPTION = 'Press and Hold';

	let volume = $state(50);
	let delta = $state(1);
	let interval: NodeJS.Timeout | null = $state(null);

	const goNext = () => {
		goto(`/day/${DAY + 1}`);
	};

	const goPrev = () => {
		if (DAY > 1) {
			goto(`/day/${DAY - 1}`);
		} else {
			goto(`/`);
		}
	};

	const onPress = () => {
		if (interval) {
			clearInterval(interval);
			interval = null;
		} else {
			interval = setInterval(() => {
				volume += delta;
				if (volume > 100) {
					volume = 100;
					delta = -1;
				} else if (volume < 0) {
					volume = 0;
					delta = 1;
				}
			}, 50);
		}
	};

	const onRelease = () => {
		if (interval) {
			clearInterval(interval);
			interval = null;
		}
	};
</script>

<main>
	<div class="header">
		<div class="day">
			<button onclick={goPrev}><ChevronLeft /></button>
			<h1>Day {DAY}</h1>
			<button onclick={goNext}><ChevronRight /></button>
		</div>
		<p class="title">{DESCRIPTION}</p>
	</div>

	<div class="content">
		<p class="volume-number">{volume.toFixed(2)}%</p>
		<div class="controller">
			<div class="slider">
				<span style="width: {volume}%"></span>
			</div>
			<button onmousedown={onPress} onmouseup={onRelease}>Press</button>
		</div>
	</div>
</main>

<style>
	main {
		display: flex;
		flex-direction: column;
		align-items: center;

		overflow: hidden;
		width: 100vw;
		height: 100vh;

		padding-top: 4rem;
		gap: 2rem;
	}

	h1 {
		font-size: 3rem;
		text-align: center;
	}

	.title {
		font-size: 2rem;
	}

	.day {
		display: flex;
		justify-content: center;
		align-items: center;
		gap: 1rem;

		margin-bottom: 2rem;
	}

	.day button:hover {
		transform: translateY(-2px);
	}

	.content {
		flex: 1 1 auto;
		display: flex;
		flex-direction: column;
		justify-content: center;
		align-items: center;
		gap: 2rem;
	}

	.volume-number {
		font-size: 3rem;
	}

	.controller {
		display: flex;
		flex-direction: column;
		justify-content: center;
		align-items: center;

		gap: 1rem;
	}

	.slider {
		width: 300px;
		height: 2rem;
		border-radius: 0.5rem;

		border: 2px solid black;
	}

	.slider span {
		display: block;
		height: 100%;
		background-color: seagreen;

		transition: all 0.1s;
	}
</style>
