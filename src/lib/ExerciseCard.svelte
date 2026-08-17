<script>
	import { createEventDispatcher } from 'svelte';

	export let exercise = {};
	export let count = 0;

	const dispatch = createEventDispatcher();

	$: complete = count >= exercise.sets;
	$: pips = Array.from({ length: exercise.sets }, (_, i) => i < count);
</script>

<div class="card" class:complete>
	<div class="row">
		<div class="left">
			<h4>{exercise.name}</h4>
			<div class="meta">
				<span class="pill">{exercise.sets} sets</span>
				<span class="pill">{exercise.reps}</span>
			</div>
		</div>

		<a
			class="video"
			href={exercise.video}
			target="_blank"
			rel="noopener noreferrer"
			aria-label="Watch {exercise.name} tutorial"
		>
			<svg viewBox="0 0 24 24" width="15" height="15" aria-hidden="true">
				<path d="M8 5.5v13l11-6.5z" fill="currentColor" />
			</svg>
		</a>
	</div>

	<div class="row bottom">
		<div class="pips" aria-label="{count} of {exercise.sets} sets done">
			{#each pips as filled}
				<span class="pip" class:filled></span>
			{/each}
		</div>

		<div class="actions">
			<button
				class="undo"
				on:click={() => dispatch('decrement')}
				disabled={count === 0}
				aria-label="Undo last set"
			>
				<svg viewBox="0 0 24 24" width="17" height="17" aria-hidden="true">
					<path d="M6 12h12" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" />
				</svg>
			</button>

			<button
				class="finish"
				on:click={() => dispatch('increment')}
				disabled={complete}
			>
				{#if complete}
					<svg viewBox="0 0 24 24" width="16" height="16" aria-hidden="true">
						<path
							d="M5 12.5l4.5 4.5L19 7.5"
							fill="none"
							stroke="currentColor"
							stroke-width="2.75"
							stroke-linecap="round"
							stroke-linejoin="round"
						/>
					</svg>
					Done
				{:else}
					Finish Set
				{/if}
			</button>
		</div>
	</div>
</div>

<style>
	.card {
		background: var(--surface);
		border-radius: 16px;
		padding: 0.875rem 0.9375rem 0.8125rem;
		box-shadow: var(--shadow);
		transition: background 0.25s ease;
	}

	.card.complete {
		background: color-mix(in srgb, var(--accent) 9%, var(--surface));
	}

	.row {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 0.75rem;
	}

	.bottom {
		margin-top: 0.8125rem;
	}

	.left {
		min-width: 0;
	}

	h4 {
		font-size: 1.0625rem;
		font-weight: 700;
		letter-spacing: -0.01em;
		line-height: 1.25;
		margin-bottom: 0.375rem;
	}

	.meta {
		display: flex;
		gap: 0.375rem;
		flex-wrap: wrap;
	}

	.pill {
		font-size: 0.75rem;
		font-weight: 650;
		color: var(--ink-2);
		background: var(--fill);
		padding: 0.1875rem 0.5rem;
		border-radius: 7px;
		white-space: nowrap;
	}

	.video {
		flex-shrink: 0;
		width: 34px;
		height: 34px;
		display: flex;
		align-items: center;
		justify-content: center;
		border-radius: 50%;
		color: var(--accent);
		background: color-mix(in srgb, var(--accent) 14%, transparent);
		text-decoration: none;
		transition: transform 0.18s ease, background 0.18s ease;
	}

	.video:active {
		transform: scale(0.9);
		background: color-mix(in srgb, var(--accent) 26%, transparent);
	}

	.pips {
		display: flex;
		gap: 0.3125rem;
		align-items: center;
	}

	.pip {
		width: 22px;
		height: 6px;
		border-radius: 999px;
		background: var(--fill-strong);
		transition: background 0.28s cubic-bezier(0.32, 0.72, 0, 1);
	}

	.pip.filled {
		background: var(--accent);
	}

	.actions {
		display: flex;
		align-items: center;
		gap: 0.4375rem;
		flex-shrink: 0;
	}

	button {
		font-family: var(--font);
		border: none;
		cursor: pointer;
		display: flex;
		align-items: center;
		justify-content: center;
		transition: transform 0.16s ease, opacity 0.16s ease, background 0.2s ease;
	}

	.undo {
		width: 36px;
		height: 36px;
		border-radius: 50%;
		background: var(--fill);
		color: var(--ink);
		opacity: 0.75;
	}

	.undo:active:not(:disabled) {
		transform: scale(0.9);
	}

	.undo:disabled {
		opacity: 0.22;
		cursor: default;
	}

	.finish {
		gap: 0.3125rem;
		height: 36px;
		padding: 0 0.9375rem;
		border-radius: 999px;
		background: var(--accent);
		color: #fff;
		font-size: 0.9375rem;
		font-weight: 700;
		letter-spacing: -0.01em;
	}

	.finish:active:not(:disabled) {
		transform: scale(0.94);
	}

	.finish:disabled {
		background: color-mix(in srgb, var(--accent) 18%, transparent);
		color: var(--accent);
		cursor: default;
	}

	@media (max-width: 380px) {
		.pip {
			width: 16px;
		}

		.finish {
			padding: 0 0.75rem;
			font-size: 0.875rem;
		}
	}
</style>
