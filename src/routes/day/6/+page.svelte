<script lang="ts">
	import { goto } from '$app/navigation';
	import { ChevronLeft, ChevronRight } from '@lucide/svelte';

	// NOTE: CHANGE THIS
	const DAY = 6;
	const DESCRIPTION = 'Going in circles';

	let radius = $state(1);
	const MAX_RADIUS = Math.sqrt(100 / Math.PI);

	interface MousePos {
		x: number;
		y: number;
	}

	let isDragging = $state(false);
	let startMousePos: MousePos = $state({ x: 0, y: 0 });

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

	const startDragging = (event: MouseEvent) => {
		startMousePos = { x: event.clientX, y: event.clientY };
		isDragging = true;
	};

	const changeRadius = (event: MouseEvent) => {
		if (isDragging) {
			let x = event.clientX;
			let y = event.clientY;

			let rect = document.querySelector('.controller')!.getBoundingClientRect();
			let center = { x: rect.left + rect.width / 2, y: rect.top + rect.height / 2 };

			let distanceToCenter = Math.sqrt((x - center.x) ** 2 + (y - center.y) ** 2);
			let prevDistanceToCenter = Math.sqrt(
				(startMousePos.x - center.x) ** 2 + (startMousePos.y - center.y) ** 2
			);

			console.log(distanceToCenter, prevDistanceToCenter);

			let delta = (distanceToCenter - prevDistanceToCenter) * 0.0001;
			radius += delta;

			if (radius > MAX_RADIUS) {
				radius = MAX_RADIUS;
			} else if (radius < 0) {
				radius = 0;
			}
		}
	};

	const endDragging = () => {
		isDragging = false;
	};

	const touchStart = (e: TouchEvent) => {
		startMousePos = { x: e.touches[0].clientX, y: e.touches[0].clientY };
		isDragging = true;
	};

	const touchEnd = () => {
		isDragging = false;
	};

	const changeRadiusTouch = (event: TouchEvent) => {
		if (isDragging) {
			let x = event.touches[0].clientX;
			let y = event.touches[0].clientY;

			let rect = document.querySelector('.controller')!.getBoundingClientRect();
			let center = { x: rect.left + rect.width / 2, y: rect.top + rect.height / 2 };

			let distanceToCenter = Math.sqrt((x - center.x) ** 2 + (y - center.y) ** 2);
			let prevDistanceToCenter = Math.sqrt(
				(startMousePos.x - center.x) ** 2 + (startMousePos.y - center.y) ** 2
			);

			let delta = (distanceToCenter - prevDistanceToCenter) * 0.0001;
			radius += delta;

			if (radius > MAX_RADIUS) {
				radius = MAX_RADIUS;
			} else if (radius < 0) {
				radius = 0;
			}
		}
	};

	const getArea = () => {
		return Math.PI * radius * radius;
	};

	let volume = $derived(getArea());
</script>

<main class:dragging={isDragging}>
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
		<p class="radius-number">Radius: {radius.toFixed(2)}</p>
		<div
			class="controller"
			onmousedown={startDragging}
			onmouseup={endDragging}
			onmousemove={changeRadius}
			ontouchstart={touchStart}
			ontouchend={touchEnd}
			ontouchmove={changeRadiusTouch}
			tabindex="0"
			role="slider"
			aria-valuemin="0"
			aria-valuemax="100"
			aria-valuenow={volume}
		>
			<span
				class="max-circle"
				style="width: {MAX_RADIUS * 2 * 40}px; height: {MAX_RADIUS * 2 * 40}px"
			></span>
			<div class="circle" style="width: {radius * 2 * 40}px; height: {radius * 2 * 40}px"></div>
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

	.controller {
		width: 500px;
		height: 500px;
		display: flex;
		justify-content: center;
		align-items: center;
	}

	.dragging {
		cursor: grabbing;
	}

	.max-circle {
		position: absolute;
		width: 400px;
		height: 400px;

		border-radius: 999px;

		border: 1px dashed black;
	}

	.circle {
		border-radius: 999px;
		background-color: lightskyblue;
	}
</style>
