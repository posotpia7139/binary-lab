<svelte:options runes={false} />

<script>
	/* 개별 비트 컴포넌트 */
	export let value = 0;
</script>

<div class="bit-container">
	<div class="flipper" class:is-one={value === 1}>
		<!-- 앞면: 0 -->
		<div class="face front">0</div>
		<!-- 뒷면: 1 -->
		<div class="face back">1</div>
	</div>
	<!-- 상태 표시 LED -->
	<div class="led" class:active={value === 1}></div>
</div>

<style>
	.bit-container {
		display: flex;
		flex-direction: column;
		align-items: center;
		margin: 2px;
		perspective: 1000px;
	}

	.flipper {
		width: clamp(30px, 8vw, 60px);
		height: clamp(45px, 12vw, 90px);
		position: relative;
		transform-style: preserve-3d;
		/* 십진수 다이얼과 속도 및 곡선 통일 (400ms) */
		transition: transform 0.4s cubic-bezier(0.4, 0, 0.2, 1);
	}

	/* 1일 때 180도 회전 */
	.is-one {
		transform: rotateX(-180deg);
	}

	.face {
		position: absolute;
		width: 100%;
		height: 100%;
		backface-visibility: hidden;
		display: flex;
		justify-content: center;
		align-items: center;
		font-size: clamp(1.2rem, 4vw, 3rem);
		font-weight: 700;
		border-radius: 4px;
		box-shadow: 0 4px 10px rgba(0,0,0,0.5);
		font-family: 'Roboto Mono', monospace;
	}

	.front {
		background: linear-gradient(135deg, #2c1e14, #1a120b);
		color: #6d4c41;
		z-index: 2;
	}

	.back {
		background: linear-gradient(135deg, #8b4513, #5d2906);
		transform: rotateX(180deg);
		color: #ffccbc;
		text-shadow: 0 0 10px rgba(255, 69, 0, 0.6);
	}

	.led {
		margin-top: 10px;
		width: clamp(6px, 2vw, 12px);
		height: clamp(6px, 2vw, 12px);
		border-radius: 50%;
		background: #222;
		border: 1px solid #333;
		/* LED 반응 속도도 통일 */
		transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
	}

	.led.active {
		background: #ff4500;
		box-shadow: 0 0 12px #ff4500, 0 0 20px #ff4500;
	}
</style>
