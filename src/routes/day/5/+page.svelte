<script lang="ts">
	import { goto } from '$app/navigation';
	import { ChevronLeft, ChevronRight } from '@lucide/svelte';

	// NOTE: CHANGE THIS
	const DAY = 5;
	const DESCRIPTION = 'Binary Search';

	let volume = $state(50);

	let prompt: string | null = $state(null);
	let promptHigh = $state(100);
	let promptLow = $state(0);
	let promptVolume = $state(50);

	let found = $state(false);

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

	const onStart = () => {
		promptLow = 0;
		promptHigh = 100;
		promptVolume = 50;
		found = false;
		prompt = 'Is your target volume higher or lower than 50%?';
	};

	const onHigher = () => {
		promptLow = promptVolume;
		promptVolume = Math.floor((promptHigh + promptLow) / 2);
		if (checkOver()) return;
		prompt = `Is your target volume higher or lower than ${promptVolume}%?`;
	};

	const onLower = () => {
		promptHigh = promptVolume;
		promptVolume = Math.floor((promptHigh + promptLow) / 2);
		if (checkOver()) return;
		prompt = `Is your target volume higher or lower than ${promptVolume}%?`;
	};

	const onCorrect = () => {
		prompt = null;
		found = true;
		volume = promptVolume;
	};

	const checkOver = () => {
		console.log(promptLow, promptHigh);
		if (promptHigh <= promptLow) {
			prompt = null;
			found = true;
			volume = promptVolume;
			return true;
		}
		return false;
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
		{#if !prompt}
			<p class="volume-number">{volume.toFixed(2)}%</p>
		{/if}
		<div class="prompt-container">
			{#if prompt}
				<div class="prompt">
					<h3>{prompt}</h3>
					<div class="options">
						<button class="higher" onclick={onHigher}>Higher</button>
						<button class="lower" onclick={onLower}>Lower</button>
						<button class="correct" onclick={onCorrect}>Correct</button>
					</div>
				</div>
			{:else if found}
				<p>You found it! The volume is {volume.toFixed(2)}%.</p>
				<button class="start-btn" onclick={onStart}>Restart</button>
			{:else}
				<button class="start-btn" onclick={onStart}>Start</button>
			{/if}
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

	.prompt {
		display: flex;
		flex-direction: column;
		justify-content: center;
		align-items: center;

		gap: 1rem;
	}

	.options {
		display: flex;
		gap: 1rem;
	}

	.options button {
		padding: 0.5rem 1rem;
		font-size: 1rem;
		border: 1px solid black;
		border-radius: 4px;
		cursor: pointer;
	}

	.higher {
		background-color: lightblue;
	}

	.lower {
		background-color: lightsalmon;
	}

	.correct {
		background-color: lightgreen;
	}

	.start-btn {
		background: lightgreen;
		padding: 1rem 1.5rem;
		border-radius: 0.5rem;

		font-size: 1.2rem;
	}
</style>
