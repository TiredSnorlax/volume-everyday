<script lang="ts">
	import { goto } from '$app/navigation';
	import { ChevronLeft, ChevronRight } from '@lucide/svelte';

	// NOTE: CHANGE THIS
	const DAY = 7;
	const DESCRIPTION = "'Normal' Slider?";

	let volume = $state(0);
	interface MousePos {
		x: number;
		y: number;
	}

	let isDragging = $state(false);
	let startMousePos: MousePos = $state({ x: 0, y: 0 });

	const handleMouseDown = (event: MouseEvent) => {
		isDragging = true;
		startMousePos = { x: event.clientX, y: event.clientY };
	};

	const handleMouseUp = () => {
		isDragging = false;
	};

	const handleMouseMove = (e: MouseEvent) => {
		if (isDragging) {
			let dx = e.clientX - startMousePos.x;
			let friction = 1 - volume / 100;
			volume += dx * 0.001 * friction;

			volume = Math.max(0, Math.min(100, volume));
		}
	};

	const touchStart = (e: TouchEvent) => {
		isDragging = true;
		startMousePos = { x: e.touches[0].clientX, y: e.touches[0].clientY };
	};

	const touchEnd = () => {
		isDragging = false;
	};

	const touchMove = (e: TouchEvent) => {
		if (isDragging) {
			let dx = e.touches[0].clientX - startMousePos.x;
			let friction = 1 - volume / 100;
			volume += dx * 0.001 * friction;

			volume = Math.max(0, Math.min(100, volume));
		}
	};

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
		<div
			class="slider"
			onmousedown={handleMouseDown}
			onmousemove={handleMouseMove}
			onmouseup={handleMouseUp}
			onmouseleave={handleMouseUp}
			ontouchstart={touchStart}
			ontouchend={touchEnd}
			ontouchmove={touchMove}
			tabindex="0"
			role="slider"
			aria-valuemin="0"
			aria-valuemax="100"
			aria-valuenow={volume}
		>
			<span class="bar" style="width: {volume}%"></span>
		</div>
	</div>
</main>

<style>
	main {
		display: flex;
		flex-direction: column;
		align-items: center;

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
		text-align: center;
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

	.slider {
		width: 300px;
		height: 2.5rem;

		border: 1px solid black;
	}

	.slider .bar {
		display: block;
		height: 100%;
		background-color: lightblue;
	}
</style>
