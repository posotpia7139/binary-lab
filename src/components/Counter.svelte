<svelte:options runes={false} />

<script>
	import Bit from './Bit.svelte';
	import Digit from './Digit.svelte';

	/* 단일 상태 count (0 ~ 255) */
	let count = 0;
	let lastClickTime = 0;
	const COOLDOWN = 450; 

	/* count를 8비트 배열로 변환 [MSB, ..., LSB] */
	$: bits = Array.from({ length: 8 }, (_, idx) => (count >> (7 - idx)) & 1);

	/* 자릿수 분리 (백, 십, 일) */
	$: digits = [
		Math.floor(count / 100),
		Math.floor((count % 100) / 10),
		count % 10
	];

	function increment() {
		const now = Date.now();
		if (now - lastClickTime < COOLDOWN) return; 
		lastClickTime = now;
		if (count < 255) count += 1;
	}

	function decrement() {
		const now = Date.now();
		if (now - lastClickTime < COOLDOWN) return; 
		lastClickTime = now;
		if (count > 0) count -= 1;
	}

	function reset() {
		count = 0;
	}

	/* 키보드 제어 핸들러 */
	function handleKeydown(event) {
		if (event.key === 'ArrowUp') {
			event.preventDefault();
			increment();
		} else if (event.key === 'ArrowDown') {
			event.preventDefault();
			decrement();
		} else if (event.key.toLowerCase() === 'r') {
			event.preventDefault();
			reset();
		}
	}
</script>

<svelte:window on:keydown={handleKeydown} />

<div class="lab-workspace">
	<div class="panel">
		<header class="panel-header">
			<h1>BINARY LAB</h1>
		</header>

		<div class="display-group">
			<!-- 10진수 아날로그 다이얼 표시 (개별 컴포넌트로 분리) -->
			<div class="decimal-box">
				{#each digits as digit, i (i)}
					<Digit value={digit} />
				{/each}
			</div>
		</div>

		<div class="rack-container">
			<div class="bit-rack">
				<!-- 8개의 비트 컴포넌트 렌더링 -->
				{#each bits as bitValue, i (i)}
					<Bit value={bitValue} />
				{/each}
			</div>
		</div>

		<div class="control-deck">
			<button class="reset-switch" on:click={reset}>
				RESET COUNTER
			</button>

			<div class="joystick">
				<button class="action-btn up" on:click={increment} aria-label="Increase counter">
					<svg viewBox="0 0 24 24" width="40" height="40">
						<path d="M12 4l-9 10h18l-9-10z" fill="currentColor"/>
					</svg>
				</button>
				<button class="action-btn down" on:click={decrement} aria-label="Decrease counter">
					<svg viewBox="0 0 24 24" width="40" height="40">
						<path d="M12 20l9-10H3l9 10z" fill="currentColor"/>
					</svg>
				</button>
			</div>
		</div>
	</div>
</div>

<style>
	.lab-workspace {
		display: flex;
		justify-content: center;
		width: 100%;
	}

	.panel {
		background: #1a1a1a;
		padding: 50px 20px;
		border-radius: 24px;
		border: 2px solid #333;
		box-shadow: 0 50px 100px rgba(0,0,0,0.9);
		width: 95%;
		max-width: 900px;
		margin: 20px auto;
	}

	.panel-header {
		text-align: center;
		margin-bottom: 40px;
	}

	.panel-header h1 {
		font-family: 'Roboto Mono', monospace;
		letter-spacing: 0.2rem;
		color: #ff4500;
		text-shadow: 0 0 20px rgba(255, 69, 0, 0.5);
		font-size: 2.5rem;
		margin: 0;
	}

	.display-group {
		text-align: center;
		margin-bottom: 40px;
	}

	.rack-container {
		text-align: center;
		width: 100%;
	}

	.label {
		font-size: 0.84rem;
		color: #888;
		letter-spacing: 4px;
		display: block;
		margin-bottom: 0;
		font-weight: 600;
		font-family: 'Roboto Mono', monospace;
	}

	.rack-label {
		margin-bottom: 10px;
	}

	.instruction {
		font-size: 0.75rem;
		color: #555;
		margin-bottom: 30px;
		font-family: 'Roboto Mono', monospace;
		letter-spacing: 0.5px;
		padding: 0 10px;
		line-height: 1.5;
	}

	.decimal-box {
		font-size: clamp(4rem, 15vw, 7rem);
		font-weight: 700;
		color: #fff;
		font-family: 'Roboto Mono', monospace;
		line-height: 1;
		text-shadow: 0 0 40px rgba(255,255,255,0.1);
		display: flex;
		justify-content: center;
		overflow: hidden;
		/* 높이를 폰트 크기와 정확히 일치시킴 */
		height: 1em;
	}

	.digit-window {
		height: 1em;
		overflow: hidden;
		position: relative;
		/* 자간을 0.6em으로 미세 조정 */
		width: 0.6em;
	}

	.digit-strip {
		display: flex;
		flex-direction: column;
		width: 100%;
		transition: transform 0.6s cubic-bezier(0.45, 0.05, 0.55, 0.95);
	}

	.digit-number {
		height: 1em;
		width: 100%;
		display: flex;
		justify-content: center;
		align-items: center;
		/* 텍스트가 윈도우 중앙에 오도록 강제 */
		line-height: 1;
	}

	.bit-rack {
		display: flex;
		justify-content: center;
		flex-wrap: nowrap;
		gap: 4px;
		background: #0a0a0a;
		padding: 30px 5px;
		border-radius: 16px;
		box-shadow: inset 0 0 50px rgba(0,0,0,1);
		margin-bottom: 40px;
		border: 1px solid #222;
		width: 100%;
		overflow-x: auto;
		scrollbar-width: none; /* Firefox */
	}

	.bit-rack::-webkit-scrollbar {
		display: none; /* Safari and Chrome */
	}

	.control-deck {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 30px;
	}

	.joystick {
		display: flex;
		gap: 20px;
	}

	.action-btn {
		width: clamp(70px, 20vw, 100px);
		height: clamp(70px, 20vw, 100px);
		border-radius: 12px;
		background: #151515;
		border: 1px solid #444;
		color: #ff4500;
		cursor: pointer;
		display: flex;
		justify-content: center;
		align-items: center;
		box-shadow: 0 4px 15px rgba(0,0,0,0.5);
		transition: all 0.3s ease-out;
		font-family: 'Roboto Mono', monospace;
	}

	@media (max-width: 600px) {
		.panel {
			padding: 30px 10px;
		}
		
		.label {
			font-size: 0.7rem;
			letter-spacing: 2px;
		}

		.bit-rack {
			padding: 15px 2px;
			gap: 2px;
		}
		
		.reset-switch {
			width: 100%;
			max-width: 250px;
			padding: 12px 20px;
			font-size: 0.8rem;
		}
	}

	.action-btn:hover {
		color: #ff6a33;
		border-color: #ff4500;
		background: #1a1a1a;
		box-shadow: 0 0 30px rgba(255, 69, 0, 0.2);
	}

	.action-btn:active {
		transform: scale(0.95);
		background: #0a0a0a;
	}

	.reset-switch {
		background: #151515;
		border: 1px solid #444;
		color: #ff4500;
		padding: 15px 10px;
		border-radius: 12px;
		font-size: 0.85rem;
		font-weight: 700;
		letter-spacing: 2px;
		cursor: pointer;
		transition: all 0.3s;
		box-shadow: 0 4px 15px rgba(0,0,0,0.5);
		text-shadow: 0 0 10px rgba(255, 69, 0, 0.3);
		font-family: 'Roboto Mono', monospace;
		width: 100%;
		max-width: 220px; /* 조이스틱 2개(200px) + 간격(20px) 합계에 맞춤 */
		text-align: center;
	}

	.reset-switch:hover {
		border-color: #ff4500;
		background: #1a1a1a;
		box-shadow: 0 0 30px rgba(255, 69, 0, 0.2);
	}

	.reset-switch:active {
		transform: scale(0.95);
		background: #0a0a0a;
	}
</style>
