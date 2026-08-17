<script>
	import { onMount } from 'svelte';
	import MonthSection from './lib/MonthSection.svelte';

	let counters = {};
	let activeMonth = 1;
	let mounted = false;
	const STORAGE_KEY = 'calisthenics_counters';
	const THEME_KEY = 'calisthenics_theme';
	const MODE_KEY = 'calisthenics_mode';

	// mode: 'bodyweight' | 'rings'
	let mode = 'bodyweight';

	function setMode(next) {
		cancelPendingReset();
		mode = next;
		localStorage.setItem(MODE_KEY, mode);
	}

	// theme: 'light' | 'dark' | null (null = follow system)
	let theme = null;
	let systemDark = false;
	let media;

	function applyTheme() {
		if (theme) {
			document.documentElement.setAttribute('data-theme', theme);
		} else {
			document.documentElement.removeAttribute('data-theme');
		}
	}

	function toggleTheme() {
		theme = effectiveDark ? 'light' : 'dark';
		localStorage.setItem(THEME_KEY, theme);
		applyTheme();
	}

	// iOS system accent per body part — solid, vivid, no gradients
	const accents = {
		'Upper Body': '#007AFF',
		'Lower Body': '#FF9500',
		Core: '#AF52DE',
		'Skill Training': '#FF2D55'
	};

	const months = {
		1: {
			title: 'Building Foundation',
			weeks: 'Weeks 1–4',
			cadence: '3× per week · Mon / Wed / Fri',
			groups: {
				'Upper Body': [
					{ name: 'Push-ups', sets: 3, reps: '8–12', video: 'https://www.youtube.com/watch?v=IODxDxX7oi4' },
					{ name: 'Pull-ups', sets: 3, reps: '5–8', video: 'https://www.youtube.com/watch?v=Y3ntNsIS2Q8' },
					{ name: 'Inverted Rows', sets: 3, reps: '5–8', video: 'https://www.youtube.com/watch?v=GdyhjXlxE-U' },
					{ name: 'Dips', sets: 3, reps: '8–12', video: 'https://www.youtube.com/watch?v=l41SoWZiowI' }
				],
				'Lower Body': [
					{ name: 'Squats', sets: 3, reps: '15–20', video: 'https://www.youtube.com/watch?v=xqvCmoLULNY' },
					{ name: 'Lunges', sets: 3, reps: '10–15 / leg', video: 'https://www.youtube.com/watch?v=wrwwXE_x-pQ' }
				],
				Core: [
					{ name: 'Plank', sets: 3, reps: '30–60 sec', video: 'https://www.youtube.com/watch?v=ASdvN_XEl_c' }
				]
			}
		},
		2: {
			title: 'Intensity & Skill',
			weeks: 'Weeks 5–8',
			cadence: '4× per week · Mon / Tue / Thu / Fri',
			groups: {
				'Upper Body': [
					{ name: 'Push-ups', sets: 4, reps: '10–15', video: 'https://www.youtube.com/watch?v=IODxDxX7oi4' },
					{ name: 'Pull-ups', sets: 4, reps: '6–10', video: 'https://www.youtube.com/watch?v=Y3ntNsIS2Q8' },
					{ name: 'Inverted Rows', sets: 4, reps: '6–10', video: 'https://www.youtube.com/watch?v=GdyhjXlxE-U' },
					{ name: 'Dips', sets: 4, reps: '10–15', video: 'https://www.youtube.com/watch?v=l41SoWZiowI' },
					{ name: 'Pike Push-ups', sets: 3, reps: '8–12', video: 'https://www.youtube.com/watch?v=x7_I5SUAd00' },
					{ name: 'Plank to Push-up', sets: 3, reps: '10–15', video: 'https://www.youtube.com/watch?v=56vUOad6Irs' }
				],
				'Lower Body': [
					{ name: 'Squats', sets: 4, reps: '20–25', video: 'https://www.youtube.com/watch?v=xqvCmoLULNY' },
					{ name: 'Lunges', sets: 4, reps: '15–20 / leg', video: 'https://www.youtube.com/watch?v=wrwwXE_x-pQ' },
					{ name: 'Glute Bridges', sets: 3, reps: '20–25', video: 'https://www.youtube.com/watch?v=wPM8icPu6H8' },
					{ name: 'Calf Raises', sets: 3, reps: '20–25', video: 'https://www.youtube.com/watch?v=gwLzBJYoWlI' }
				],
				Core: [
					{ name: 'Hanging Leg Raises', sets: 3, reps: '8–12', video: 'https://www.youtube.com/watch?v=Pr1ieGZ5atk' },
					{ name: 'Russian Twists', sets: 3, reps: '20 / side', video: 'https://www.youtube.com/watch?v=JyUqwkVpsi8' }
				],
				'Skill Training': [
					{ name: 'Handstand Practice', sets: 3, reps: '20–30 sec', video: 'https://www.youtube.com/watch?v=eFmjckKXEoA' },
					{ name: 'L-Sit Progressions', sets: 3, reps: '10–15 sec', video: 'https://www.youtube.com/watch?v=HxDP7SqggpI' }
				]
			}
		},
		3: {
			title: 'Advanced & Mastery',
			weeks: 'Weeks 9–12',
			cadence: '4–5× per week',
			groups: {
				'Upper Body': [
					{ name: 'Decline Push-ups', sets: 4, reps: '10–15', video: 'https://www.youtube.com/watch?v=SKPab2YC8BE' },
					{ name: 'Pull-ups', sets: 4, reps: '8–12', video: 'https://www.youtube.com/watch?v=Y3ntNsIS2Q8' },
					{ name: 'Dips', sets: 4, reps: '10–15', video: 'https://www.youtube.com/watch?v=l41SoWZiowI' },
					{ name: 'Archer Push-ups', sets: 3, reps: '6–10 / side', video: 'https://www.youtube.com/watch?v=MxVbNel13Ek' },
					{ name: 'Plank to Push-up', sets: 3, reps: '15–20', video: 'https://www.youtube.com/watch?v=56vUOad6Irs' }
				],
				'Lower Body': [
					{ name: 'Pistol Squats (Assisted)', sets: 4, reps: '6–10 / leg', video: 'https://www.youtube.com/watch?v=tiA23NSUm7A' },
					{ name: 'Bulgarian Split Squats', sets: 4, reps: '10–15 / leg', video: 'https://www.youtube.com/shorts/9p5e2BSvoLs' },
					{ name: 'Single-Leg Glute Bridges', sets: 3, reps: '15–20 / leg', video: 'https://www.youtube.com/watch?v=3NXv0Nany-Q' },
					{ name: 'Calf Raises', sets: 3, reps: '25–30', video: 'https://www.youtube.com/watch?v=gwLzBJYoWlI' }
				],
				Core: [
					{ name: 'Hanging Leg Raises', sets: 3, reps: '10–15', video: 'https://www.youtube.com/watch?v=Pr1ieGZ5atk' },
					{ name: 'Windshield Wipers', sets: 3, reps: '10–15 / side', video: 'https://www.youtube.com/watch?v=ygwS-vtkhew' }
				],
				'Skill Training': [
					{ name: 'Handstand Practice', sets: 3, reps: '20–30 sec', video: 'https://www.youtube.com/watch?v=eFmjckKXEoA' },
					{ name: 'L-Sit Hold', sets: 3, reps: '10–20 sec', video: 'https://www.youtube.com/watch?v=HxDP7SqggpI' },
					{ name: 'Muscle-Up Progressions', sets: 3, reps: '3–5', video: 'https://www.youtube.com/watch?v=6v6IsZcvqCA' }
				]
			}
		}
	};

	// Ring-based mirror of the same 3-month structure. Video links point to a
	// search query rather than a single video, since ring-specific tutorials
	// vary a lot by rig height and strap length.
	const ringVideo = exercise =>
		`https://www.youtube.com/results?search_query=${encodeURIComponent(exercise + ' gymnastic rings tutorial')}`;

	const ringMonths = {
		1: {
			title: 'Building Foundation',
			weeks: 'Weeks 1–4',
			cadence: '3× per week · Mon / Wed / Fri',
			groups: {
				'Upper Body': [
					{ name: 'Ring Support Hold', sets: 3, reps: '20–30 sec', video: ringVideo('Ring Support Hold') },
					{ name: 'Ring Rows', sets: 3, reps: '8–12', video: ringVideo('Ring Rows') },
					{ name: 'Ring Push-ups', sets: 3, reps: '8–12', video: ringVideo('Ring Push-ups') },
					{ name: 'Negative Ring Dips', sets: 3, reps: '5–8', video: ringVideo('Negative Ring Dips') }
				],
				'Lower Body': [
					{ name: 'Ring-Assisted Squats', sets: 3, reps: '15–20', video: ringVideo('Ring Assisted Squats') },
					{ name: 'Ring-Assisted Lunges', sets: 3, reps: '10–15 / leg', video: ringVideo('Ring Assisted Lunges') }
				],
				Core: [
					{ name: 'Ring Plank', sets: 3, reps: '30–60 sec', video: ringVideo('Ring Plank feet in straps') }
				]
			}
		},
		2: {
			title: 'Intensity & Skill',
			weeks: 'Weeks 5–8',
			cadence: '4× per week · Mon / Tue / Thu / Fri',
			groups: {
				'Upper Body': [
					{ name: 'Ring Push-ups', sets: 4, reps: '10–15', video: ringVideo('Ring Push-ups') },
					{ name: 'Ring Rows', sets: 4, reps: '10–15', video: ringVideo('Ring Rows') },
					{ name: 'Ring Dips', sets: 4, reps: '6–10', video: ringVideo('Ring Dips') },
					{ name: 'Ring Pike Push-ups', sets: 3, reps: '8–12', video: ringVideo('Ring Pike Push-ups') },
					{ name: 'Push-up to Support', sets: 3, reps: '8–12', video: ringVideo('Ring Push-up to Support') }
				],
				'Lower Body': [
					{ name: 'Bulgarian Split Squats', sets: 4, reps: '12–15 / leg', video: ringVideo('Ring Bulgarian Split Squats') },
					{ name: 'Ring Hamstring Curls', sets: 3, reps: '10–15', video: ringVideo('Ring Hamstring Curls') },
					{ name: 'Ring-Assisted Pistol Squats', sets: 3, reps: '6–10 / leg', video: ringVideo('Ring Assisted Pistol Squats') },
					{ name: 'Ring Calf Raises', sets: 3, reps: '20–25', video: ringVideo('Ring Calf Raises') }
				],
				Core: [
					{ name: 'Ring Plank', sets: 3, reps: '45–60 sec', video: ringVideo('Ring Plank') },
					{ name: 'Ring Pike (Jackknife)', sets: 3, reps: '10–15', video: ringVideo('Ring Pike Jackknife') }
				],
				'Skill Training': [
					{ name: 'Support Hold', sets: 3, reps: '20–30 sec', video: ringVideo('Ring Support Hold') },
					{ name: 'Skin the Cat', sets: 3, reps: '5–8', video: ringVideo('Skin the Cat') }
				]
			}
		},
		3: {
			title: 'Advanced & Mastery',
			weeks: 'Weeks 9–12',
			cadence: '4–5× per week',
			groups: {
				'Upper Body': [
					{ name: 'Ring Dips', sets: 4, reps: '10–15', video: ringVideo('Ring Dips') },
					{ name: 'Archer Ring Rows', sets: 3, reps: '6–10 / side', video: ringVideo('Archer Ring Rows') },
					{ name: 'Ring Muscle-Up Progressions', sets: 3, reps: '3–5', video: ringVideo('Ring Muscle-Up Progression') },
					{ name: 'Bulgarian Ring Push-ups', sets: 3, reps: '10–15', video: ringVideo('Bulgarian Ring Push-ups') },
					{ name: 'Push-up to Support', sets: 3, reps: '12–15', video: ringVideo('Ring Push-up to Support') }
				],
				'Lower Body': [
					{ name: 'Ring Pistol Squats', sets: 4, reps: '6–10 / leg', video: ringVideo('Ring Assisted Pistol Squats') },
					{ name: 'Ring Nordic Curl (Assisted)', sets: 3, reps: '5–8', video: ringVideo('Ring Assisted Nordic Curl') },
					{ name: 'Single-Leg Ring RDL', sets: 3, reps: '10–12 / leg', video: ringVideo('Single Leg Ring RDL') },
					{ name: 'Ring Calf Raises', sets: 3, reps: '25–30', video: ringVideo('Ring Calf Raises') }
				],
				Core: [
					{ name: 'Ring Ab Rollout', sets: 3, reps: '8–12', video: ringVideo('Ring Ab Rollout') },
					{ name: 'Ring Pike to Handstand', sets: 3, reps: '5–8', video: ringVideo('Ring Pike to Handstand') }
				],
				'Skill Training': [
					{ name: 'Ring Muscle-Up', sets: 3, reps: '3–5', video: ringVideo('Ring Muscle-Up') },
					{ name: 'Ring L-Sit', sets: 3, reps: '10–20 sec', video: ringVideo('Ring L-Sit') },
					{ name: 'Skin the Cat', sets: 3, reps: '5–8', video: ringVideo('Skin the Cat') }
				]
			}
		}
	};

	const programs = { bodyweight: months, rings: ringMonths };

	// Counters are keyed per month so Month 1 push-ups stay separate from Month 2 push-ups.
	// Bodyweight keeps its original key format (so existing saved progress isn't lost);
	// rings gets its own namespace so the two modes never collide.
	const key = (month, name) => (mode === 'rings' ? `rings:m${month}:${name}` : `m${month}:${name}`);

	onMount(() => {
		const saved = localStorage.getItem(STORAGE_KEY);
		if (saved) {
			try {
				counters = JSON.parse(saved);
			} catch {
				counters = {};
			}
		}

		const storedTheme = localStorage.getItem(THEME_KEY);
		theme = storedTheme === 'light' || storedTheme === 'dark' ? storedTheme : null;

		const storedMode = localStorage.getItem(MODE_KEY);
		mode = storedMode === 'rings' ? 'rings' : 'bodyweight';

		media = window.matchMedia('(prefers-color-scheme: dark)');
		systemDark = media.matches;
		const onChange = e => (systemDark = e.matches);
		media.addEventListener('change', onChange);
		applyTheme();

		mounted = true;
		return () => media.removeEventListener('change', onChange);
	});

	function save() {
		if (mounted) localStorage.setItem(STORAGE_KEY, JSON.stringify(counters));
	}

	function increment({ name, max }) {
		const k = key(activeMonth, name);
		const next = Math.min((counters[k] || 0) + 1, max);
		counters = { ...counters, [k]: next };
		save();
	}

	function decrement({ name }) {
		const k = key(activeMonth, name);
		const next = Math.max((counters[k] || 0) - 1, 0);
		counters = { ...counters, [k]: next };
		save();
	}

	// window.confirm() is silently blocked in iOS home-screen (standalone) web
	// apps, so the reset button uses a tap-again-to-confirm pattern instead —
	// it works everywhere and matches the rest of the UI.
	let confirmingReset = false;
	let resetTimer;

	function requestReset() {
		if (confirmingReset) {
			clearTimeout(resetTimer);
			confirmingReset = false;
			performReset();
			return;
		}
		confirmingReset = true;
		resetTimer = setTimeout(() => (confirmingReset = false), 2500);
	}

	function performReset() {
		const prefix = mode === 'rings' ? `rings:m${activeMonth}:` : `m${activeMonth}:`;
		const next = { ...counters };
		Object.keys(next).forEach(k => {
			if (k.startsWith(prefix)) delete next[k];
		});
		counters = next;
		save();
	}

	// Leaving the month/mode you were about to reset cancels the pending confirm.
	// (Called explicitly from the tab handlers rather than a `$:` block, since a
	// reactive statement here would also re-fire on resetTimer's own writes.)
	function cancelPendingReset() {
		clearTimeout(resetTimer);
		confirmingReset = false;
	}

	function selectMonth(m) {
		cancelPendingReset();
		activeMonth = m;
	}

	$: effectiveDark = theme ? theme === 'dark' : systemDark;

	// Progress across the whole active month
	$: current = programs[mode][activeMonth];
	$: allExercises = Object.values(current.groups).flat();
	$: totalSets = allExercises.reduce((sum, e) => sum + e.sets, 0);
	$: doneSets = allExercises.reduce(
		(sum, e) => sum + Math.min(counters[key(activeMonth, e.name)] || 0, e.sets),
		0
	);
	$: pct = totalSets ? Math.round((doneSets / totalSets) * 100) : 0;
</script>

<div class="app">
	<header>
		<div>
			<p class="eyebrow">{mode === 'rings' ? 'Ring Training' : '3-Month Program'}</p>
			<h1>{mode === 'rings' ? 'Rings' : 'Calisthenics'}</h1>
		</div>
		<button
			class="theme-toggle"
			on:click={toggleTheme}
			aria-label={effectiveDark ? 'Switch to light mode' : 'Switch to dark mode'}
			title={effectiveDark ? 'Switch to light mode' : 'Switch to dark mode'}
		>
			{#if effectiveDark}
				<svg viewBox="0 0 24 24" width="19" height="19" aria-hidden="true">
					<circle cx="12" cy="12" r="4.5" fill="currentColor" />
					<g stroke="currentColor" stroke-width="2" stroke-linecap="round">
						<path d="M12 2.5v2.5M12 19v2.5M21.5 12H19M5 12H2.5" />
						<path d="M18.4 5.6l-1.8 1.8M7.4 16.6l-1.8 1.8M18.4 18.4l-1.8-1.8M7.4 7.4L5.6 5.6" />
					</g>
				</svg>
			{:else}
				<svg viewBox="0 0 24 24" width="18" height="18" aria-hidden="true">
					<path
						d="M20 14.5A8.5 8.5 0 019.5 4a8.5 8.5 0 1010.5 10.5z"
						fill="currentColor"
					/>
				</svg>
			{/if}
		</button>
	</header>

	<div class="segmented mode-segmented" role="tablist">
		<button
			role="tab"
			aria-selected={mode === 'bodyweight'}
			class="segment"
			class:active={mode === 'bodyweight'}
			on:click={() => setMode('bodyweight')}
		>
			🤸 Bodyweight
		</button>
		<button
			role="tab"
			aria-selected={mode === 'rings'}
			class="segment"
			class:active={mode === 'rings'}
			on:click={() => setMode('rings')}
		>
			⭕ Rings
		</button>
	</div>

	<div class="segmented" role="tablist">
		{#each [1, 2, 3] as m}
			<button
				role="tab"
				aria-selected={activeMonth === m}
				class="segment"
				class:active={activeMonth === m}
				on:click={() => selectMonth(m)}
			>
				Month {m}
			</button>
		{/each}
	</div>

	<div class="progress-card">
		<div class="progress-top">
			<div>
				<p class="progress-label">Today's progress</p>
				<p class="progress-count">{doneSets} <span>of {totalSets} sets</span></p>
			</div>
			<div class="progress-top-right">
				<p class="progress-pct">{pct}%</p>
				{#if confirmingReset}
					<button
						class="reset-icon confirming"
						on:click={requestReset}
						aria-label="Tap again to confirm reset"
						title="Tap again to confirm reset"
					>
						<svg viewBox="0 0 24 24" width="15" height="15" aria-hidden="true">
							<path
								d="M5 12.5l4.5 4.5L19 7.5"
								fill="none"
								stroke="currentColor"
								stroke-width="2.75"
								stroke-linecap="round"
								stroke-linejoin="round"
							/>
						</svg>
					</button>
				{:else}
					<button
						class="reset-icon"
						on:click={requestReset}
						aria-label="Reset Month {activeMonth}"
						title="Reset Month {activeMonth}"
					>
						<svg viewBox="0 0 24 24" width="16" height="16" aria-hidden="true">
							<path
								d="M4 4v6h6M20 20v-6h-6"
								fill="none"
								stroke="currentColor"
								stroke-width="2.25"
								stroke-linecap="round"
								stroke-linejoin="round"
							/>
							<path
								d="M4.5 15a8 8 0 0014.5 3.5M19.5 9A8 8 0 005 5.5"
								fill="none"
								stroke="currentColor"
								stroke-width="2.25"
								stroke-linecap="round"
							/>
						</svg>
					</button>
				{/if}
			</div>
		</div>
		<div class="track">
			<div class="fill" style="width: {pct}%"></div>
		</div>
	</div>

	{#key mode + activeMonth}
		<MonthSection
			month={activeMonth}
			title={current.title}
			weeks={current.weeks}
			cadence={current.cadence}
			groups={current.groups}
			{accents}
			{counters}
			{key}
			on:increment={e => increment(e.detail)}
			on:decrement={e => decrement(e.detail)}
		/>
	{/key}

	<footer>Tap ✓ after every set. Progress saves on this device.</footer>
</div>

<style>
	:global(*) {
		margin: 0;
		padding: 0;
		box-sizing: border-box;
		-webkit-tap-highlight-color: transparent;
	}

	:global(button),
	:global(a),
	:global(h1),
	:global(h2),
	:global(h3),
	:global(h4) {
		-webkit-user-select: none;
		user-select: none;
		touch-action: manipulation;
	}

	:global(:root) {
		/* One playful family everywhere — rounded, friendly, Apple-adjacent */
		--font: 'Nunito Variable', ui-rounded, 'SF Pro Rounded', system-ui, sans-serif;

		--bg: #f2f2f7;
		--surface: #ffffff;
		--ink: #000000;
		--ink-2: rgba(60, 60, 67, 0.6);
		--ink-3: rgba(60, 60, 67, 0.3);
		--hairline: rgba(60, 60, 67, 0.12);
		--fill: rgba(120, 120, 128, 0.12);
		--fill-strong: rgba(120, 120, 128, 0.2);
		--green: #34c759;
		--segment-active: #ffffff;
		--shadow: 0 1px 2px rgba(0, 0, 0, 0.04), 0 8px 24px rgba(0, 0, 0, 0.06);
	}

	@media (prefers-color-scheme: dark) {
		:global(:root:not([data-theme='light'])) {
			--bg: #000000;
			--surface: #1c1c1e;
			--ink: #ffffff;
			--ink-2: rgba(235, 235, 245, 0.6);
			--ink-3: rgba(235, 235, 245, 0.3);
			--hairline: rgba(235, 235, 245, 0.15);
			--fill: rgba(120, 120, 128, 0.24);
			--fill-strong: rgba(120, 120, 128, 0.36);
			--green: #30d158;
			--segment-active: #5a5a5e;
			--shadow: none;
		}
	}

	:global(:root[data-theme='dark']) {
		--bg: #000000;
		--surface: #1c1c1e;
		--ink: #ffffff;
		--ink-2: rgba(235, 235, 245, 0.6);
		--ink-3: rgba(235, 235, 245, 0.3);
		--hairline: rgba(235, 235, 245, 0.15);
		--fill: rgba(120, 120, 128, 0.24);
		--fill-strong: rgba(120, 120, 128, 0.36);
		--green: #30d158;
		--segment-active: #5a5a5e;
		--shadow: none;
	}

	:global(body) {
		font-family: var(--font);
		background: var(--bg);
		color: var(--ink);
		min-height: 100vh;
		-webkit-font-smoothing: antialiased;
		font-synthesis: none;
	}

	.app {
		max-width: 560px;
		margin: 0 auto;
		padding: 1.25rem 1.125rem calc(2.5rem + env(safe-area-inset-bottom));
		display: flex;
		flex-direction: column;
		gap: 1.125rem;
	}

	header {
		padding-top: 0.75rem;
		display: flex;
		align-items: flex-start;
		justify-content: space-between;
		gap: 0.75rem;
	}

	.theme-toggle {
		flex-shrink: 0;
		width: 40px;
		height: 40px;
		border-radius: 50%;
		border: none;
		background: var(--fill);
		color: var(--ink);
		display: flex;
		align-items: center;
		justify-content: center;
		cursor: pointer;
		margin-top: 0.375rem;
		transition: transform 0.16s ease, background 0.18s ease;
	}

	.theme-toggle:active {
		transform: scale(0.9);
		background: var(--fill-strong);
	}

	.eyebrow {
		font-size: 0.8125rem;
		font-weight: 700;
		letter-spacing: 0.04em;
		text-transform: uppercase;
		color: var(--ink-2);
		opacity: 0.85;
		margin-bottom: 0.125rem;
	}

	h1 {
		font-size: 2.375rem;
		font-weight: 800;
		letter-spacing: -0.03em;
		line-height: 1.05;
	}

	/* iOS segmented control */
	.segmented {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: 0.125rem;
		background: var(--fill);
		border-radius: 12px;
		padding: 0.1875rem;
	}

	.segment {
		font-family: var(--font);
		font-size: 0.9375rem;
		font-weight: 650;
		color: var(--ink);
		opacity: 0.55;
		background: transparent;
		border: none;
		border-radius: 9px;
		padding: 0.5rem 0.25rem;
		cursor: pointer;
		transition: opacity 0.18s ease, transform 0.18s ease;
	}

	.segment.active {
		background: var(--segment-active);
		opacity: 1;
		box-shadow: 0 1px 3px rgba(0, 0, 0, 0.12);
	}

	.segment:active {
		transform: scale(0.96);
	}

	.mode-segmented {
		grid-template-columns: repeat(2, 1fr);
	}

	.progress-card {
		background: var(--surface);
		border-radius: 18px;
		padding: 1.125rem;
		box-shadow: var(--shadow);
	}

	.progress-top {
		display: flex;
		align-items: flex-start;
		justify-content: space-between;
		margin-bottom: 0.875rem;
	}

	.progress-label {
		font-size: 0.8125rem;
		font-weight: 600;
		color: var(--ink-2);
		margin-bottom: 0.125rem;
	}

	.progress-count {
		font-size: 1.5rem;
		font-weight: 800;
		letter-spacing: -0.02em;
	}

	.progress-count span {
		font-size: 0.9375rem;
		font-weight: 600;
		color: var(--ink-2);
		letter-spacing: 0;
	}

	.progress-top-right {
		display: flex;
		align-items: center;
		gap: 0.5rem;
	}

	.progress-pct {
		font-size: 1.5rem;
		font-weight: 800;
		color: var(--green);
		letter-spacing: -0.02em;
	}

	.reset-icon {
		flex-shrink: 0;
		width: 30px;
		height: 30px;
		border-radius: 50%;
		border: none;
		background: var(--fill);
		color: var(--ink);
		opacity: 0.65;
		display: flex;
		align-items: center;
		justify-content: center;
		cursor: pointer;
		transition: transform 0.16s ease, opacity 0.18s ease, background 0.18s ease;
	}

	.reset-icon:active {
		transform: scale(0.88) rotate(-45deg);
		opacity: 1;
		background: var(--fill-strong);
	}

	.reset-icon.confirming {
		width: auto;
		padding: 0 0.625rem;
		border-radius: 999px;
		background: #ff3b30;
		color: #fff;
		opacity: 1;
		gap: 0.3125rem;
	}

	.reset-icon.confirming::after {
		content: 'Tap to confirm';
		font-family: var(--font);
		font-size: 0.75rem;
		font-weight: 700;
		white-space: nowrap;
	}

	.reset-icon.confirming:active {
		transform: scale(0.94);
	}

	.track {
		height: 10px;
		background: var(--fill-strong);
		border-radius: 999px;
		overflow: hidden;
	}

	.fill {
		height: 100%;
		background: var(--green);
		border-radius: 999px;
		transition: width 0.35s cubic-bezier(0.32, 0.72, 0, 1);
	}

	footer {
		text-align: center;
		font-size: 0.8125rem;
		font-weight: 550;
		color: var(--ink-2);
		opacity: 0.75;
		padding: 0.5rem 1rem 0;
	}

	@media (max-width: 400px) {
		h1 {
			font-size: 2.0625rem;
		}

		.app {
			padding-left: 1rem;
			padding-right: 1rem;
		}
	}
</style>
