<script lang="ts">
	import { listMeals, sendToBring, mealImageUrl } from '$lib/api';
	import type { Meal } from '$lib/types';
	import { t, formatDate } from '$lib/i18n';
	import {
		weekOfDate,
		mondaySundayOf,
		isPastWeek,
		formatWeekRange,
		localDateString
	} from '$lib/week';
	import { CalendarState } from '$lib/calendar.svelte';
	import { PlannerState } from '$lib/planner.svelte';
	import Icon from '$lib/Icon.svelte';
	import { fly, fade, scale } from 'svelte/transition';
	import { flip } from 'svelte/animate';
	import { tierDuration } from '$lib/motion';
	import DeleteConfirmDialog from '$lib/DeleteConfirmDialog.svelte';
import { focusTrap } from '$lib/focusTrap';
	import { page } from '$app/state';

	const planner = new PlannerState();
	const calendar = new CalendarState();
	let calendarCollapsed = $state(false);

	// Meal picker state
	let mealPickerOpen = $state(false);
	let planDeleteOpen = $state(false);
	let pickerSearch = $state('');
	let pickerResults = $state<Meal[]>([]);

	// Current week info
	let currentWeekInfo = $state(weekOfDate(new Date()));
	const focusCurrent = $derived(page.url.searchParams.get('focus') === 'current');

	// Derived today string for highlighting today's cell in the grid
	const todayStr = $derived(new Date().toDateString());

	$effect(() => {
		planner.loadSummaries(calendar.year, calendar.month);
	});

	$effect(() => {
		if (planner.selectedWeek !== null && planner.selectedWeekYear !== null) {
			planner.loadSelected();
		}
	});

	$effect(() => {
		if (focusCurrent && planner.selectedWeek === null) {
			planner.selectWeek(currentWeekInfo.year, currentWeekInfo.week);
			const { monday } = mondaySundayOf(currentWeekInfo.year, currentWeekInfo.week);
			calendar.showMonthOf(monday.getUTCFullYear(), monday.getUTCMonth());
		}
	});

	// Mobile: collapse calendar when a week is selected. Only a week the
	// visitor picked herself scrolls the plan into view: the arrival
	// selection from `?focus=current` keeps the page at the top, so the
	// heading is not half hidden under the sticky app bar.
	let scrollToPlan = $state(false);

	$effect(() => {
		if (planner.selectedWeek !== null && window.innerWidth < 768) {
			calendarCollapsed = true;
		}
	});

	// Scroll only once the selected plan is rendered: before the fetch
	// settles the page is barely taller than the viewport, so an early
	// scrollIntoView would stop short.
	$effect(() => {
		if (!scrollToPlan || planner.loading || planner.selectedWeek === null) return;
		if (window.innerWidth >= 768) return;
		scrollToPlan = false;
		requestAnimationFrame(() => {
			document.querySelector('.planner-detail')?.scrollIntoView({ behavior: 'smooth', block: 'start' });
		});
	});

	async function onGenerate() {
		await planner.createSelected();
	}

	async function onDeletePlan() {
		planDeleteOpen = true;
	}

	async function confirmDeletePlan() {
		planDeleteOpen = false;
		await planner.deleteSelected();
	}

	async function onRemoveMeal(mealId: number) {
		await planner.removeMeal(mealId);
	}

	async function openMealPicker() {
		mealPickerOpen = true;
		pickerSearch = '';
		await searchMeals('');
	}

	async function searchMeals(query: string) {
		try {
			pickerResults = await listMeals(query || undefined);
		} catch {
			pickerResults = [];
		}
	}

	async function onAddMeal(mealId: number) {
		await planner.addMeal(mealId);
	}

	// Weekday header dates (Mon–Sun reference week: Jan 5–11 2026)
	const weekdayDates = Array.from({ length: 7 }, (_, i) => new Date(2026, 0, 5 + i));

	function onWeekClick(week: { year: number; week: number }) {
		if (window.innerWidth < 768) scrollToPlan = true;
		planner.selectWeek(week.year, week.week);
	}

	// Bring! integration state — per-ingredient send tracking by ingredient name
	let bringStates = $state<Record<string, { loading: boolean; error: string | null; success: boolean }>>({});

	function bringSpec(entry: { name: string; numeric_total: { value: number; unit: string | null } | null }): string | null {
		if (entry.numeric_total) {
			const { value, unit } = entry.numeric_total;
			return unit ? `${value} ${unit}` : `${value}`;
		}
		return null;
	}

	async function onBringSend(entry: { name: string; numeric_total: { value: number; unit: string | null } | null }) {
		const key = entry.name;
		bringStates[key] = { loading: true, error: null, success: false };
		try {
			await sendToBring(entry.name, bringSpec(entry));
			bringStates[key] = { loading: false, error: null, success: true };
		} catch (err) {
			const msg = err instanceof Error ? err.message : String(err);
			bringStates[key] = { loading: false, error: msg, success: false };
		}
	}
</script>

<main>

	<header class="page-hero glass">
		<h1 class="page-hero__title">{t('plannerTitle')}</h1>
		<p class="page-hero__sub">{t('plannerSubtitle')}</p>
	</header>

	<!-- Month navigation -->
	<div class="cal-nav glass">
		<button class="btn btn--ghost btn--icon" onclick={() => calendar.prevMonth()} aria-label={t('plannerMonthPrev')} title={t('plannerMonthPrev')}>
			<Icon name="chevron-left" size={20} />
		</button>
		<span class="cal-nav__label">{formatDate(new Date(calendar.year, calendar.month, 1), { month: 'long', year: 'numeric' })}</span>
		<button class="btn btn--ghost btn--icon" onclick={() => calendar.nextMonth()} aria-label={t('plannerMonthNext')} title={t('plannerMonthNext')}>
			<Icon name="chevron-right" size={20} />
		</button>
		<button class="btn btn--ghost btn--icon" onclick={() => calendar.showToday()} aria-label={t('plannerToday')} title={t('plannerToday')}>
			<Icon name="calendar" size={20} />
		</button>
	</div>

	<!-- Two-column planner layout -->
	<div class="planner-layout">
		<aside class="planner-weeks glass" class:planner-weeks--collapsed={calendarCollapsed}>

			<!-- Compact selected week bar (mobile collapsed) -->
			{#if planner.selectedWeek !== null && planner.selectedWeekYear !== null}
				<button class="planner-weeks__compact" onclick={() => calendarCollapsed = false} aria-label={t('plannerChangeWeek')}>
					<span class="planner-weeks__compact-info">
						<span class="planner-weeks__week">{t('plannerWeek', { week: String(planner.selectedWeek) })}</span>
						<span class="planner-weeks__range">{formatWeekRange(planner.selectedWeekYear!, planner.selectedWeek!)}</span>
					</span>
					<Icon name="chevron-down" size={14} />
				</button>
			{/if}

			<!-- Full calendar (hidden when collapsed on mobile) -->
			<div class="planner-weeks__calendar">
				<div class="cal-grid__header">
					{#each weekdayDates as d}
						<div class="cal-grid__dow" role="columnheader">
							{formatDate(d, { weekday: 'short' }).replace(/\.$/, '')}
						</div>
					{/each}
				</div>

				{#each calendar.rows as row}
					{@const weekPlan = planner.plans.find(p => p.year === row.week.year && p.week_number === row.week.week)}
					{@const isCurrent = row.week.year === currentWeekInfo.year && row.week.week === currentWeekInfo.week}
					{@const isPast = isPastWeek(row.week.year, row.week.week, currentWeekInfo)}
					{@const isActive = planner.selectedWeek === row.week.week && planner.selectedWeekYear === row.week.year}
					<button
						class="week-cell"
						class:week-cell--past={isPast}
						class:week-cell--current={isCurrent}
						class:week-cell--active={isActive}
						class:week-cell--has-plan={!!weekPlan}
						onclick={() => onWeekClick(row.week)}
						aria-label={t('plannerWeekAria', { week: String(row.week.week), range: formatWeekRange(row.week.year, row.week.week) })}
					>
						{#each row.cells as cell}
							<span
								class="cal-day"
								class:cal-day--out={!cell.inMonth}
								class:cal-day--today={localDateString(cell.date) === todayStr}
							>
								<span class="cal-day__chip">{cell.date.getUTCDate()}</span>
							</span>
						{/each}
						{#if weekPlan}
							<span class="week-cell__badge" title={t('plannerHasPlan')}></span>
						{/if}
					</button>
				{/each}

				{#if planner.selectedWeek !== null && planner.selectedWeekYear !== null}
					<div class="planner-weeks__info">
						<span class="planner-weeks__week">{t('plannerWeek', { week: String(planner.selectedWeek) })}</span>
						<span class="planner-weeks__range">{formatWeekRange(planner.selectedWeekYear!, planner.selectedWeek!)}</span>
					</div>
				{/if}
			</div>
		</aside>

		<!-- Plan detail -->
		<div class="planner-detail">
			{#if planner.selectedWeek !== null}
				<section class="plan-detail glass" in:fly={{ y: 8, duration: tierDuration(250) }}>
					<header class="plan-detail__header">
						<h2>{t('plannerWeek', { week: String(planner.selectedWeek) })}</h2>
						{#if planner.selectedWeekYear !== null}
							<p class="plan-detail__date-range">
								{formatWeekRange(planner.selectedWeekYear!, planner.selectedWeek!)}
							</p>
						{/if}
					</header>

					{#if planner.loading}
						<div class="planner-loading">
							<Icon name="loader-circle" size={24} spin={true} />
							<span>{t('plannerLoading')}</span>
						</div>
					{:else if planner.selectedPlan}
						<!-- Existing plan -->
						<div class="plan-meals">
							{#if planner.selectedPlan.meals.length === 0}
								<p class="plan-empty-msg">{t('plannerNoMeals')}</p>
							{:else}
								<div class="plan-meal-grid">
									{#each planner.selectedPlan.meals as meal (meal.id)}
										<article class="plan-meal-card" animate:flip={{ duration: tierDuration(200) }}>
											<a href="/meals/{meal.id}" class="plan-meal-card__link" aria-label={t('mealCardCookAria', { name: meal.name })}>
												<div class="plan-meal-card__media">
													{#if meal.has_image}
														<img src={mealImageUrl(meal.id)} alt={meal.name} class="plan-meal-card__img" loading="lazy" />
													{:else}
														<div class="plan-meal-card__placeholder" aria-hidden="true">
															<Icon name="utensils" size={36} />
														</div>
													{/if}
												</div>
												<div class="plan-meal-card__body">
													<h3 class="plan-meal-card__name" title={meal.name}>{meal.name}</h3>
													<span class="meal-card__chip">
														{meal.ingredients.length === 1
															? t('ingredientCountOne')
															: t('ingredientCount', { count: String(meal.ingredients.length) })}
													</span>
												</div>
											</a>
											<button
												class="plan-meal-card__remove"
												onclick={() => onRemoveMeal(meal.id)}
												aria-label="{t('plannerRemove')} {meal.name}"
												title="{t('plannerRemove')} {meal.name}"
											>
												<Icon name="trash-2" size={14} />
											</button>
										</article>
									{/each}

									<button class="plan-meal-card plan-meal-card--add" onclick={openMealPicker}>
										<div class="plan-meal-card__add-icon">
											<Icon name="plus" size={28} />
										</div>
										<span class="plan-meal-card__add-label">{t('plannerAddMeal')}</span>
									</button>
								</div>
							{/if}
						</div>

						<!-- Ingredient summary -->
						{#if planner.selectedPlan.ingredient_summary.length > 0}
							<div class="plan-summary">
								<h3>{t('plannerIngredientSummary')}</h3>
								<div class="summary-grid">
									{#each planner.selectedPlan.ingredient_summary as entry (entry.name)}
										{@const bs = bringStates[entry.name] ?? { loading: false, error: null, success: false }}
										<div class="summary-card" class:summary-card--ok={bs.success}>
											<div class="summary-card__main">
												<span class="summary-card__name">{entry.name}</span>
												{#if entry.numeric_total}
													<span class="summary-card__num">
														{entry.numeric_total.value}{#if entry.numeric_total.unit}{' '}{entry.numeric_total.unit}{/if}
													</span>
												{/if}
												{#each entry.non_numeric as qty}
													<span class="summary-card__text">{qty}</span>
												{/each}
											</div>
											<button
												class="bring-btn"
												class:bring-btn--loading={bs.loading}
												class:bring-btn--success={bs.success}
												class:bring-btn--error={bs.error !== null}
												onclick={() => onBringSend(entry)}
												disabled={bs.loading || bs.success}
												aria-label={bs.loading ? t('bringSending') : bs.success ? t('bringSent') : t('bringSend')}
												title={bs.loading ? t('bringSending') : bs.success ? t('bringSent') : t('bringSend')}
											>
												{#if bs.loading}
													<Icon name="loader-circle" size={16} spin={true} />
												{:else if bs.success}
													<Icon name="check" size={16} />
												{:else}
													<Icon name="shopping-bag" size={16} />
												{/if}
											</button>
											{#if bs.error}
												<p class="summary-card__error" role="alert">
													<Icon name="circle-alert" size={12} />
													{bs.error}
												</p>
											{/if}
										</div>
									{/each}
								</div>
							</div>
						{/if}

						<div class="plan-actions">
							<button class="btn btn--danger-ghost" onclick={onDeletePlan}>
								<Icon name="trash-2" size={16} />
								{t('plannerDeletePlan')}
							</button>
						</div>
					{:else}
						<!-- No plan - show generate form -->
						<div class="plan-generate">
							<Icon name="sparkles" size={32} />
							<p class="plan-empty-msg">{t('plannerEmptyState')}</p>
							<label class="field">
								<span class="field__label">{t('plannerCount')}</span>
								<input type="number" bind:value={planner.mealCount} min={1} max={20} class="plan-count-input" />
							</label>
							<button class="btn btn--primary" onclick={onGenerate} aria-label={t('plannerGenerateAria')}>
								<Icon name="sparkles" size={16} />
								{t('plannerGenerate')}
							</button>
						</div>
					{/if}

					{#if planner.planError}
						<p class="form-error" role="alert">
							<Icon name="circle-alert" size={18} />
							<span>{planner.planError}</span>
						</p>
					{/if}
				</section>
			{:else}
				<div class="planner-empty glass">
					<div class="planner-empty__icon">
						<Icon name="calendar" size={48} />
					</div>
					<h2>{t('plannerPickWeekTitle')}</h2>
					<p>{t('plannerPickWeekHint')}</p>
				</div>
			{/if}
		</div>
	</div>

	<!-- Meal picker overlay -->
	{#if mealPickerOpen}
		<div class="meal-picker-overlay" transition:fade={{ duration: tierDuration(200) }} onclick={(e) => { if (e.target === e.currentTarget) mealPickerOpen = false; }} onkeydown={(e) => { if (e.key === 'Escape') mealPickerOpen = false; }} role="dialog" aria-modal="true" aria-label={t('plannerPickMeals')} tabindex="-1">
			<div class="meal-picker" tabindex="-1" use:focusTrap in:scale={{ duration: tierDuration(250), start: 0.95 }}>
				<div class="meal-picker__header">
					<h3>{t('plannerPickMeals')}</h3>
					<button class="btn btn--ghost btn--icon" onclick={() => mealPickerOpen = false} aria-label={t('plannerClose')} title={t('plannerClose')}>
						<Icon name="x" size={18} />
					</button>
				</div>
				<input
					type="search"
					class="meal-picker__search"
					bind:value={pickerSearch}
					placeholder={t('searchPlaceholder')}
					aria-label={t('searchAriaLabel')}
					oninput={(e) => searchMeals((e.target as HTMLInputElement).value)}
				/>
				<ul class="meal-picker__results">
					{#each pickerResults as meal (meal.id)}
						<li class="meal-picker__item">
							<div class="meal-picker__thumb">
								{#if meal.has_image}
									<img
										src={mealImageUrl(meal.id)}
										alt=""
										class="meal-picker__thumb-img"
										loading="lazy"
										onerror={(e) => {
											const t = e.currentTarget as HTMLImageElement;
											t.style.display = 'none';
											t.nextElementSibling?.classList.remove('meal-picker__thumb-placeholder--hidden');
										}}
									/>
									<div class="meal-picker__thumb-placeholder meal-picker__thumb-placeholder--hidden" aria-hidden="true">
										<Icon name="utensils" size={14} />
									</div>
								{:else}
									<div class="meal-picker__thumb-placeholder" aria-hidden="true">
										<Icon name="utensils" size={14} />
									</div>
								{/if}
							</div>
							<span class="meal-picker__name">{meal.name}</span>
							<button class="btn btn--primary btn--sm" onclick={() => onAddMeal(meal.id)}>
								{t('plannerAddMeal')}
							</button>
						</li>
					{/each}
					{#if pickerResults.length === 0}
						<li class="meal-picker__empty">
							{pickerSearch ? t('noResults', { search: pickerSearch }) : t('plannerPickMealsHelp')}
						</li>
					{/if}
				</ul>
			</div>
		</div>
	{/if}
	<DeleteConfirmDialog
		open={planDeleteOpen}
		title={t('plannerDeletePlan')}
		message={t('confirmDeletePlan')}
		confirmLabel={t('plannerDeletePlan')}
		cancelLabel={t('buttonCancel')}
		onconfirm={confirmDeletePlan}
		oncancel={() => (planDeleteOpen = false)}
	/>
</main>

<style>
	/* ---- Calendar Navigation ---- */
	.cal-nav {
		display: flex;
		align-items: center;
		justify-content: center;
		gap: var(--space-3);
		margin-bottom: var(--space-4);
		position: sticky;
		top: var(--app-bar-h);
		z-index: 15;
		padding: var(--space-2) var(--space-4);
		border-radius: var(--radius-lg);
	}
	.cal-nav__label {
		font-size: var(--text-xl);
		font-weight: var(--weight-semibold);
		min-width: 16ch;
		text-align: center;
	}

	/* ---- Two-column planner layout ---- */
	.planner-layout {
		display: grid;
		grid-template-columns: 1fr;
		gap: 0;
	}

	/* ---- Week selector sidebar ---- */
	.planner-weeks {
		display: flex;
		flex-direction: column;
		gap: var(--space-1);
		padding: var(--space-3);
		border-radius: var(--radius-lg);
	}
	.planner-weeks__info {
		margin-top: var(--space-3);
		padding: var(--space-3) var(--space-2);
		border-top: 1px solid var(--color-border);
		display: flex;
		flex-direction: column;
		gap: var(--space-0-5);
	}
	.planner-weeks__week {
		font-family: var(--font-display);
		font-size: var(--text-lg);
		font-weight: var(--weight-semibold);
		color: var(--color-primary);
	}
	.planner-weeks__range {
		font-size: var(--text-xs);
		color: var(--color-text-secondary);
	}

	/* ---- Compact selected-week bar (mobile collapsed) ---- */
	.planner-weeks__compact {
		display: none;
		width: 100%;
		align-items: center;
		gap: var(--space-2);
		padding: var(--space-3) var(--space-4);
		border: 1px solid var(--glass-border);
		border-radius: var(--radius-md);
		background: var(--glass-bg);
		color: var(--color-text);
		font-family: inherit;
		font-size: var(--text-sm);
		cursor: pointer;
		transition: background var(--transition-fast), border-color var(--transition-fast);
		backdrop-filter: blur(var(--glass-blur-low));
		-webkit-backdrop-filter: blur(var(--glass-blur-low));
	}
	.planner-weeks__compact:hover {
		background: var(--glass-bg-strong);
		border-color: var(--color-border-strong);
	}
	.planner-weeks__compact-info {
		flex: 1;
		min-width: 0;
		display: flex;
		flex-wrap: wrap;
		align-items: baseline;
		gap: var(--space-2);
	}
	.planner-weeks__compact .planner-weeks__week {
		font-size: var(--text-base);
	}
	.planner-weeks__compact .planner-weeks__range {
		font-size: var(--text-xs);
	}

	/* Calendar wrapper for collapse control */
	.planner-weeks__calendar {
		display: flex;
		flex-direction: column;
		gap: var(--space-1);
	}

	/* The detail header names the selected week on desktop; the caption under
	   the grid would repeat it a few hundred pixels away. Keep the caption for
	   the expanded mobile calendar, where the detail sits far below. */
	@media (min-width: 768px) {
		.planner-weeks__info {
			display: none;
		}
	}

	/* ---- Plan detail area ---- */
	.planner-detail {
		min-height: 300px;
		display: flex;
		flex-direction: column;
		/* Programmatic scroll must clear the sticky app bar. */
		scroll-margin-top: calc(var(--app-bar-h) + var(--space-4));
	}

	/* ---- Empty state (no week selected) ---- */
	.planner-empty {
		flex: 1;
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		gap: var(--space-4);
		padding: var(--space-16) var(--space-4);
		text-align: center;
		border-radius: var(--radius-lg);
	}
	.planner-empty__icon {
		color: var(--color-text-muted);
		margin-bottom: var(--space-2);
	}
	.planner-empty h2 {
		margin: 0;
		font-family: var(--font-display);
		font-size: var(--text-xl);
		font-weight: var(--weight-semibold);
	}
	.planner-empty p {
		margin: 0;
		max-width: 32ch;
		color: var(--color-text-secondary);
	}

	/* ---- Loading state ---- */
	.planner-loading {
		display: flex;
		align-items: center;
		gap: var(--space-3);
		padding: var(--space-8) var(--space-4);
		color: var(--color-text-secondary);
	}

	/* ---- Weekday header ---- */
	.cal-grid__header {
		display: grid;
		grid-template-columns: repeat(7, 1fr);
		gap: var(--space-1);
	}
	.cal-grid__dow {
		text-align: center;
		font-size: var(--text-xs);
		color: var(--color-text-muted);
		padding: var(--space-1) 0 var(--space-2);
		text-transform: none;
	}

	/* ---- Week Row ---- */
	.week-cell {
		display: grid;
		grid-template-columns: repeat(7, 1fr);
		justify-items: center;
		gap: 2px;
		width: 100%;
		padding: var(--space-2) var(--space-1);
		border: 1px solid transparent;
		border-radius: var(--radius-md);
		background: transparent;
		cursor: pointer;
		transition: background var(--motion-morph), border-color var(--motion-morph), transform var(--motion-morph);
		transform: scale(1);
		position: relative;
	}
	.week-cell:active {
		transform: var(--motion-scale-press);
	}
	.week-cell:hover {
		background: var(--color-surface);
		border-color: var(--color-border);
	}
	.week-cell--has-plan {
		background: var(--color-surface);
	}
	.week-cell--current {
		background: var(--color-surface);
		border-color: var(--color-primary-soft);
	}
	.week-cell--active {
		background: var(--color-primary-soft);
		border-color: var(--color-primary);
	}
	.week-cell--past {
		opacity: 0.45;
	}
	.week-cell--past.week-cell--active {
		opacity: 0.65;
	}
	.week-cell--past:hover {
		background: transparent;
		border-color: transparent;
	}

	/* ---- Day Chip ---- */
	.cal-day {
		display: flex;
		align-items: center;
		justify-content: center;
		padding: 2px;
	}
	.cal-day__chip {
		display: flex;
		align-items: center;
		justify-content: center;
		width: 28px;
		height: 28px;
		border-radius: 50%;
		font-size: var(--text-xs);
		font-weight: var(--weight-medium);
		color: var(--color-text);
		transition: background var(--transition-fast), color var(--transition-fast);
	}
	.cal-day--today .cal-day__chip {
		background: var(--color-primary);
		color: var(--color-on-primary);
		font-weight: var(--weight-bold);
	}
	.cal-day--out {
		opacity: 0.35;
	}

	/* ---- Plan Badge ---- */
	.week-cell__badge {
		position: absolute;
		top: 4px;
		right: 6px;
		width: 7px;
		height: 7px;
		border-radius: 50%;
		background: var(--color-primary);
	}
	.week-cell--active .week-cell__badge {
		background: var(--color-primary-hover);
	}

	/* ---- Plan Detail Panel ---- */
	.plan-detail {
		border-radius: var(--radius-lg);
		padding: var(--space-6);
	}
	.plan-detail__header {
		margin-bottom: var(--space-6);
	}
	.plan-detail__header h2 {
		margin: 0;
		font-family: var(--font-display);
		font-size: var(--text-2xl);
		font-weight: var(--weight-semibold);
		letter-spacing: -0.01em;
	}
	.plan-detail__date-range {
		margin: var(--space-2) 0 0;
		font-size: var(--text-sm);
		color: var(--color-text-secondary);
	}

	/* ---- Meal card grid ---- */
	.plan-meals { margin-bottom: var(--space-6); }
	.plan-empty-msg {
		color: var(--color-text-secondary);
		padding: var(--space-4) 0;
	}
	.plan-meal-grid {
		display: grid;
		grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
		gap: var(--space-3);
	}
	.plan-meal-card {
		position: relative;
		border: 1px solid var(--color-border);
		border-radius: var(--radius-lg);
		background: var(--color-surface);
		overflow: hidden;
		transition: border-color var(--transition-base), box-shadow var(--transition-base), transform var(--transition-base);
	}
	.plan-meal-card:hover {
		border-color: var(--color-border-strong);
		box-shadow: var(--shadow-md);
		transform: translateY(-2px);
	}
	.plan-meal-card__link {
		display: flex;
		flex-direction: column;
		height: 100%;
		text-decoration: none;
		color: inherit;
	}
	.plan-meal-card__media {
		aspect-ratio: 16 / 9;
		background: var(--color-surface-2);
		overflow: hidden;
	}
	.plan-meal-card__img {
		width: 100%;
		height: 100%;
		object-fit: cover;
		display: block;
	}
	.plan-meal-card__placeholder {
		width: 100%;
		height: 100%;
		display: flex;
		align-items: center;
		justify-content: center;
		color: var(--color-text-muted);
		background: var(--color-primary-soft);
	}
	.plan-meal-card__body {
		padding: var(--space-2) var(--space-3);
		display: flex;
		flex: 1;
		flex-direction: column;
		align-items: flex-start;
		gap: var(--space-1);
	}
	.plan-meal-card__body .meal-card__chip {
		margin-top: auto;
	}
	.plan-meal-card__name {
		margin: 0;
		max-width: 100%;
		font-family: var(--font-display);
		font-size: var(--text-base);
		font-weight: var(--weight-semibold);
		line-height: 1.3;
		overflow-wrap: break-word;
		/* Match the meal cards: the first three lines identify the meal, the
		   full name stays in the `title` attribute and the cover link name. */
		display: -webkit-box;
		-webkit-line-clamp: 3;
		line-clamp: 3;
		-webkit-box-orient: vertical;
		overflow: hidden;
	}
	.plan-meal-card__remove {
		position: absolute;
		top: var(--space-1);
		right: var(--space-1);
		display: inline-flex;
		align-items: center;
		justify-content: center;
		width: 28px;
		height: 28px;
		padding: 0;
		border: 0;
		border-radius: var(--radius-full);
		background: var(--glass-bg-strong);
		color: var(--color-text-secondary);
		cursor: pointer;
		opacity: 0;
		pointer-events: none;
		transition: opacity var(--transition-fast), color var(--transition-fast), background var(--transition-fast);
		backdrop-filter: blur(var(--glass-blur-low));
		-webkit-backdrop-filter: blur(var(--glass-blur-low));
	}
	.plan-meal-card:hover .plan-meal-card__remove,
	.plan-meal-card:focus-within .plan-meal-card__remove {
		opacity: 1;
		pointer-events: auto;
	}
	.plan-meal-card__remove:hover {
		color: var(--color-danger);
		background: var(--color-danger-soft);
	}
	.plan-meal-card__remove:focus-visible {
		outline: 2px solid var(--color-primary);
		outline-offset: 2px;
		opacity: 1;
		pointer-events: auto;
	}
	@media (hover: none) {
		.plan-meal-card__remove {
			opacity: 1;
			pointer-events: auto;
		}
	}

	/* ---- Add-meal tile ---- */
	.plan-meal-card--add {
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		gap: var(--space-2);
		padding: var(--space-4);
		border-style: dashed;
		border-color: var(--color-border-strong);
		background: transparent;
		color: var(--color-text-secondary);
		cursor: pointer;
	}
	.plan-meal-card--add:hover {
		border-color: var(--color-primary);
		color: var(--color-primary);
		background: var(--color-primary-soft);
		transform: translateY(-2px);
	}
	.plan-meal-card__add-icon {
		display: flex;
		align-items: center;
		justify-content: center;
		color: inherit;
	}
	.plan-meal-card__add-label {
		font-size: var(--text-sm);
		font-weight: var(--weight-medium);
	}

	/* ---- Ingredient summary grid ---- */
	.plan-summary {
		margin-bottom: var(--space-4);
	}
	.plan-summary h3 {
		margin: 0 0 var(--space-3);
		font-family: var(--font-display);
		font-size: var(--text-lg);
		font-weight: var(--weight-semibold);
	}
	.summary-grid {
		display: grid;
		grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
		gap: var(--space-2);
	}
	.summary-card {
		display: flex;
		align-items: center;
		gap: var(--space-2);
		padding: var(--space-2) var(--space-3);
		border: 1px solid var(--color-border);
		border-radius: var(--radius-md);
		background: var(--color-surface);
		transition: border-color var(--transition-fast);
	}
	.summary-card--ok {
		border-color: var(--color-success);
		background: var(--color-success-bg);
	}
	.summary-card__main {
		flex: 1;
		min-width: 0;
		display: flex;
		flex-wrap: wrap;
		align-items: baseline;
		gap: var(--space-1);
	}
	.summary-card__name {
		font-weight: var(--weight-medium);
		font-size: var(--text-sm);
	}
	.summary-card__num {
		font-weight: var(--weight-semibold);
		color: var(--color-primary);
		font-size: var(--text-sm);
	}
	.summary-card__text {
		font-size: var(--text-xs);
		color: var(--color-text-secondary);
	}
	.summary-card__error {
		display: flex;
		align-items: center;
		gap: var(--space-1);
		margin: var(--space-1) 0 0;
		color: var(--color-danger);
		font-size: var(--text-xs);
	}

	/* ---- Actions ---- */
	.plan-actions {
		margin-top: var(--space-4);
		display: flex;
		justify-content: flex-end;
	}

	/* ---- Generate form ---- */
	.plan-generate {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: var(--space-4);
		padding: var(--space-8) var(--space-4);
		text-align: center;
	}
	.plan-generate .plan-empty-msg {
		max-width: 32ch;
	}
	.plan-count-input {
		max-width: 80px;
	}

	/* Meal picker overlay */
	.meal-picker-overlay {
		position: fixed;
		inset: 0;
		background: var(--glass-scrim-dark);
		display: flex;
		align-items: center;
		justify-content: center;
		z-index: 1000;
		padding: var(--space-4);
	}
	.meal-picker {
		background: var(--color-surface);
		border: 1px solid var(--glass-border);
		border-radius: var(--radius-lg);
		box-shadow: var(--shadow-lg);
		padding: var(--space-6);
		max-width: 480px;
		width: 100%;
		max-height: 80vh;
		display: flex;
		flex-direction: column;
		gap: var(--space-4);
	}
	.meal-picker__header {
		display: flex;
		justify-content: space-between;
		align-items: center;
	}
	.meal-picker__header h3 {
		margin: 0;
		font-family: var(--font-display);
		font-size: var(--text-xl);
		font-weight: var(--weight-semibold);
	}
	.meal-picker__search {
		width: 100%;
	}
	.meal-picker__results {
		list-style: none;
		padding: 0;
		margin: 0;
		overflow-y: auto;
		max-height: 400px;
		display: flex;
		flex-direction: column;
		gap: var(--space-2);
	}
	.meal-picker__item {
		display: flex;
		align-items: center;
		gap: var(--space-2);
		padding: var(--space-2) var(--space-3);
		border: 1px solid var(--color-border);
		border-radius: var(--radius-md);
	}
	.meal-picker__thumb {
		width: 40px;
		height: 40px;
		border-radius: var(--radius-sm);
		overflow: hidden;
		flex-shrink: 0;
		background: var(--color-surface-2);
	}
	.meal-picker__thumb-img {
		width: 100%;
		height: 100%;
		object-fit: cover;
		display: block;
	}
	.meal-picker__thumb-placeholder {
		width: 100%;
		height: 100%;
		display: flex;
		align-items: center;
		justify-content: center;
		color: var(--color-text-muted);
	}
	.meal-picker__thumb-placeholder--hidden {
		display: none;
	}
	.meal-picker__name {
		flex: 1;
		min-width: 0;
		overflow: hidden;
		text-overflow: ellipsis;
		white-space: nowrap;
	}
	.meal-picker__empty {
		color: var(--color-text-secondary);
		text-align: center;
		padding: var(--space-8);
	}

	/* ---- Bring! button ---- */
	.bring-btn {
		flex-shrink: 0;
		margin-left: auto;
		display: inline-flex;
		align-items: center;
		justify-content: center;
		width: 32px;
		height: 32px;
		padding: 0;
		border: 1px solid var(--glass-border);
		background: var(--glass-bg);
		color: var(--color-text-secondary);
		border-radius: var(--radius-full);
		cursor: pointer;
		transition: color var(--transition-fast), border-color var(--transition-fast), background var(--transition-fast);
	}
	.bring-btn:hover {
		color: var(--color-primary);
		border-color: var(--color-border-strong);
		background: var(--glass-bg-strong);
	}
	.bring-btn:focus-visible {
		outline: 2px solid var(--color-primary);
		outline-offset: 2px;
	}
	.bring-btn:disabled {
		cursor: wait;
		opacity: 0.6;
	}
	.bring-btn--loading {
		opacity: 0.6;
		cursor: wait;
	}
	.bring-btn--success {
		color: var(--color-success);
	}
	.bring-btn--error {
		color: var(--color-danger);
	}

	/* ---- Responsive ---- */
	@media (min-width: 768px) {
		.planner-layout {
			grid-template-columns: 300px 1fr;
			gap: var(--space-6);
			align-items: start;
		}
		.planner-weeks {
			position: sticky;
			top: calc(var(--app-bar-h) + var(--space-16));
		}
	}

	@media (max-width: 767px) {
		.planner-layout {
			gap: var(--space-4);
		}
		.cal-day__chip {
			width: 24px;
			height: 24px;
		}
		.cal-nav__label {
			min-width: 0;
			flex: 1;
			font-size: var(--text-lg);
			white-space: nowrap;
		}
		/* Under 400px the month label no longer fits beside three 44px
		   controls; tighten the row instead of letting the text run into
		   the next button. */
		@media (max-width: 399px) {
			.cal-nav {
				gap: var(--space-1);
				padding-inline: var(--space-2);
			}
			.cal-nav__label {
				font-size: var(--text-base);
			}
		}
		.plan-meal-grid {
			grid-template-columns: repeat(2, 1fr);
			gap: var(--space-2);
		}
		.summary-grid {
			grid-template-columns: 1fr;
		}
		.plan-detail__header h2 {
			font-size: var(--text-xl);
		}
		.plan-generate {
			padding: var(--space-6) var(--space-2);
		}

		/* Collapsed calendar: show compact bar, hide grid */
		.planner-weeks--collapsed .planner-weeks__compact {
			display: flex;
		}
		.planner-weeks--collapsed .planner-weeks__calendar {
			display: none;
		}
	}


	@media (prefers-reduced-motion: reduce) {
		.bring-btn {
			transition: none;
		}
	}
</style>
