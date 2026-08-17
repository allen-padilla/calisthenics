<script>
	import { createEventDispatcher } from 'svelte';
	import ExerciseCard from './ExerciseCard.svelte';

	export let month = 1;
	export let title = '';
	export let weeks = '';
	export let cadence = '';
	export let groups = {};
	export let accents = {};
	export let counters = {};
	export let key = (m, n) => `m${m}:${n}`;

	const dispatch = createEventDispatcher();

	// Recomputed whenever a set is logged, so each group's tally stays live
	$: tallies = Object.fromEntries(
		Object.entries(groups).map(([name, exercises]) => [
			name,
			{
				done: exercises.reduce(
					(sum, e) => sum + Math.min(counters[key(month, e.name)] || 0, e.sets),
					0
				),
				total: exercises.reduce((sum, e) => sum + e.sets, 0)
			}
		])
	);
</script>

<section class="month">
	<div class="month-head">
		<h2>{title}</h2>
		<p>{weeks} · {cadence}</p>
	</div>

	{#each Object.entries(groups) as [groupName, exercises]}
		<div class="group" style="--accent: {accents[groupName] || '#007AFF'}">
			<div class="group-head">
				<span class="dot"></span>
				<h3>{groupName}</h3>
				<span class="tally" class:complete={tallies[groupName].done === tallies[groupName].total}>
					{tallies[groupName].done}/{tallies[groupName].total}
				</span>
			</div>

			<div class="cards">
				{#each exercises as exercise}
					<ExerciseCard
						{exercise}
						count={counters[key(month, exercise.name)] || 0}
						on:increment={() => dispatch('increment', { name: exercise.name, max: exercise.sets })}
						on:decrement={() => dispatch('decrement', { name: exercise.name })}
					/>
				{/each}
			</div>
		</div>
	{/each}
</section>

<style>
	.month {
		display: flex;
		flex-direction: column;
		gap: 1.75rem;
	}

	.month-head {
		padding: 0 0.25rem;
	}

	h2 {
		font-size: 1.375rem;
		font-weight: 800;
		letter-spacing: -0.02em;
		margin-bottom: 0.1875rem;
	}

	.month-head p {
		font-size: 0.875rem;
		font-weight: 550;
		color: var(--ink-2);
	}

	.group-head {
		display: flex;
		align-items: center;
		gap: 0.5rem;
		padding: 0 0.25rem;
		margin-bottom: 0.625rem;
	}

	.dot {
		width: 9px;
		height: 9px;
		border-radius: 50%;
		background: var(--accent);
		flex-shrink: 0;
	}

	h3 {
		font-size: 0.9375rem;
		font-weight: 750;
		letter-spacing: 0.01em;
		color: var(--accent);
		flex: 1;
	}

	.tally {
		font-size: 0.8125rem;
		font-weight: 700;
		color: var(--accent);
		background: color-mix(in srgb, var(--accent) 14%, transparent);
		padding: 0.1875rem 0.5rem;
		border-radius: 999px;
		opacity: 0.9;
		transition: background 0.2s ease, color 0.2s ease;
	}

	.tally.complete {
		background: var(--accent);
		color: #fff;
		opacity: 1;
	}

	.cards {
		display: flex;
		flex-direction: column;
		gap: 0.625rem;
	}
</style>
