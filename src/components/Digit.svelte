<svelte:options runes={false} />

<script>
	export let value = 0;
	
	let prevValue = value;
	let style = `transform: translateY(-${value + 1}em); transition: none;`;
	let timeoutId = null;
	
	const ANIM_DURATION = 400;
	const preciseEase = "cubic-bezier(0.4, 0, 0.2, 1)";

	/* 값이 변할 때마다 개별적으로 애니메이션 처리 */
	$: if (value !== prevValue) {
		const durationS = ANIM_DURATION / 1000;

		if (timeoutId) {
			clearTimeout(timeoutId);
		}

		// 9에서 0으로 (증가)
		if (prevValue === 9 && value === 0) {
			style = `transform: translateY(-11em); transition: transform ${durationS}s ${preciseEase};`;
			timeoutId = setTimeout(() => {
				style = `transform: translateY(-1em); transition: none;`;
				timeoutId = null;
			}, ANIM_DURATION);
		} 
		// 0에서 9로 (감소)
		else if (prevValue === 0 && value === 9) {
			style = `transform: translateY(0em); transition: transform ${durationS}s ${preciseEase};`;
			timeoutId = setTimeout(() => {
				style = `transform: translateY(-10em); transition: none;`;
				timeoutId = null;
			}, ANIM_DURATION);
		}
		// 일반 이동
		else {
			style = `transform: translateY(-${value + 1}em); transition: transform ${durationS}s ${preciseEase};`;
		}
		
		prevValue = value;
	}
</script>

<div class="digit-window">
	<div class="digit-strip" {style}>
		<div class="digit-number">9</div>
		{#each Array(10) as _, n}
			<div class="digit-number">{n}</div>
		{/each}
		<div class="digit-number">0</div>
	</div>
</div>

<style>
	.digit-window {
		height: 1em;
		overflow: hidden;
		position: relative;
		width: 0.6em;
	}

	.digit-strip {
		display: flex;
		flex-direction: column;
		width: 100%;
	}

	.digit-number {
		height: 1em;
		width: 100%;
		display: flex;
		justify-content: center;
		align-items: center;
		line-height: 1;
	}
</style>
