<script lang="ts">
	import { goto } from '$app/navigation';
	import { ChevronLeft, ChevronRight } from '@lucide/svelte';

	// NOTE: CHANGE THIS
	const DAY = 4;
	const DESCRIPTION = 'Bit by Bit';

	let volume = $state(0);
	let bits = $state([false, false, false, false, false, false, false]);

	const deriveVolume = () => {
		let bitVolume = 0;
		let b: boolean[] = $state.snapshot(bits);
		for (let i = 0; i < b.length; i++) {
			bitVolume = bitVolume << 1;
			// Let true represent a bit set to 1, false represent a bit set to 0
			if (b[i]) {
				bitVolume = bitVolume | 1;
			}
		}

		volume = bitVolume;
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

	$effect(() => {
		deriveVolume();
	});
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
		<div class="bit-container">
			{#each bits as bit, i (i)}
				<div class="bit">
					<label for="bit-{i}">{bit ? '1' : '0'}</label>
					<input id="bit-{i}" type="checkbox" bind:checked={bits[i]} />
				</div>
			{/each}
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

	.bit-container {
		display: flex;
		justify-content: center;
		align-items: center;
		gap: 0.5rem;
	}

	.bit-container .bit {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 0.25rem;
	}

	.bit label {
		font-size: 2rem;
	}
</style>
