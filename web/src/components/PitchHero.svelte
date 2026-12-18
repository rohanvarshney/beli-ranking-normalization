<script lang="ts">
  import {
    FOOD_TIERS,
    formatDatasetNames,
    getDatasetItems,
    getTierForScore,
  } from '../lib/foodInsights';
  import { normalizeScores } from '../lib/normalize';
  import type { UserRatings } from '../lib/types';

  type Props = {
    users: UserRatings[];
    seed: number;
  };

  let { users, seed }: Props = $props();

  let mode = $state<'before' | 'after'>('before');
  let userInteracted = false;

  $effect(() => {
    if (typeof window === 'undefined') return;
    if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
      mode = 'after';
      return;
    }
    const timer = window.setTimeout(() => {
      if (!userInteracted) {
        mode = 'after';
      }
    }, 1150);
    return () => window.clearTimeout(timer);
  });

  const selectMode = (next: 'before' | 'after') => {
    userInteracted = true;
    mode = next;
  };

  const scoreToPct = (score: number): number => {
    const raw = ((Math.max(1.0, Math.min(10.0, score)) - 1.0) / 9.0) * 100;
    return Math.max(1.5, Math.min(98.5, raw));
  };

  const LANDMARK_INDICES = [0, 14, 34, 54];

  const heroData = $derived.by(() => {
    const items = getDatasetItems(users, 'diner:0', seed);
    const formatted = formatDatasetNames(items);
    const rawBefore = items.map((x) => x.score);
    const rawAfter = normalizeScores(rawBefore, 'quantile_map');

    const sorted = items
      .map((item, idx) => ({
        id: item.id,
        name: formatted[idx].displayName,
        beforeScore: rawBefore[idx],
        afterScore: rawAfter[idx],
      }))
      .sort((a, b) => b.beforeScore - a.beforeScore);

    const count = sorted.length;
    const inTightBand = rawBefore.filter((s) => s >= 7.5 && s <= 9.0).length;
    const tightPct = count > 0 ? Math.round((inTightBand / count) * 100) : 0;

    const featuredSet = new Set(LANDMARK_INDICES.filter((i) => i < count));

    const dots = sorted.map((spot, idx) => {
      const rank = idx + 1;
      const beforeTier = getTierForScore(spot.beforeScore);
      const afterTier = getTierForScore(spot.afterScore);
      return {
        id: spot.id,
        rank,
        beforePct: scoreToPct(spot.beforeScore),
        afterPct: scoreToPct(spot.afterScore),
        beforeColor: beforeTier.color,
        afterColor: afterTier.color,
        jitterY: ((rank * 37) % 9) - 4,
        isFeatured: featuredSet.has(idx),
      };
    });

    const landmarks = LANDMARK_INDICES.filter((i) => i < count).map((i) => {
      const spot = sorted[i];
      return {
        id: spot.id,
        rank: i + 1,
        name: spot.name,
        beforeScore: spot.beforeScore,
        afterScore: spot.afterScore,
        beforeTier: getTierForScore(spot.beforeScore),
        afterTier: getTierForScore(spot.afterScore),
      };
    });

    return {
      count,
      tightPct,
      dots,
      landmarks,
    };
  });

  const tierBoundaries = FOOD_TIERS.slice(0, -1).map((tier) => ({
    id: tier.id,
    pct: ((tier.max - 1.0) / 9.0) * 100,
  }));
</script>

<section id="pitch" class="hero-stage">
  <div class="hero-glow" aria-hidden="true"></div>

  <div class="hero-inner">
    <header class="hero-header">
      <span class="hero-eyebrow">Product Proposal for Beli</span>
      <h1>
        Make every point on Beli
        <span class="headline-accent">mean something again.</span>
      </h1>
      <p class="hero-lead">
        Automatic score calibration opens up crowded 8.2 lists across the full 1–10 scale—keeping
        every rank locked with zero extra taps.
      </p>

      <div class="hero-actions">
        <a class="cta-primary" href="#demo">See It in Action ↓</a>
        <a class="cta-secondary" href="#problem">Read the Pitch</a>
      </div>
    </header>

    <div class="hero-showcase" aria-label="Interactive Before and After score calibration preview">
      <div class="showcase-bar">
        <div class="showcase-status">
          <span class="status-title">Typical {heroData.count}-spot Beli list</span>
          {#if mode === 'before'}
            <span class="status-badge is-before num">
              {heroData.tightPct}% packed in 7.5–9.0
            </span>
          {:else}
            <span class="status-badge is-after num">
              Full 1–10 spread · 0 ranks changed
            </span>
          {/if}
        </div>

        <div class="mode-switch" role="group" aria-label="Preview state">
          <button
            type="button"
            class="mode-btn"
            class:active={mode === 'before'}
            aria-pressed={mode === 'before'}
            onclick={() => selectMode('before')}
          >
            Today on Beli
          </button>
          <button
            type="button"
            class="mode-btn"
            class:active={mode === 'after'}
            aria-pressed={mode === 'after'}
            onclick={() => selectMode('after')}
          >
            Calibrated
          </button>
        </div>
      </div>

      <div class="spectrum-wrap" aria-hidden="true">
        <div class="spectrum-track">
          <div class="spectrum-zones">
            {#each FOOD_TIERS as tier (tier.id)}
              <div
                class="spectrum-zone"
                style={`width: ${((tier.max - tier.min) / 9.0) * 100}%; background: ${tier.bandBg};`}
              ></div>
            {/each}
          </div>

          {#each tierBoundaries as boundary (boundary.id)}
            <span class="tier-divider" style={`left: ${boundary.pct}%;`}></span>
          {/each}

          <div class="spectrum-dots">
            {#each heroData.dots as dot (dot.id)}
              <span
                class="spectrum-dot"
                class:featured={dot.isFeatured}
                style={`left: ${mode === 'after' ? dot.afterPct : dot.beforePct}%; top: calc(50% + ${dot.jitterY}px); background-color: ${mode === 'after' ? dot.afterColor : dot.beforeColor};`}
              ></span>
            {/each}
          </div>
        </div>

        <div class="spectrum-axis">
          <span class="axis-num num">1.0</span>
          <span class="axis-tier">Don't Like</span>
          <span class="axis-num num">3.3</span>
          <span class="axis-tier">Okay</span>
          <span class="axis-num num">6.6</span>
          <span class="axis-tier">I Like</span>
          <span class="axis-num num">10.0</span>
        </div>
      </div>

      <div class="landmark-grid">
        {#each heroData.landmarks as spot (spot.id)}
          {@const activeScore = mode === 'after' ? spot.afterScore : spot.beforeScore}
          {@const activeTier = mode === 'after' ? spot.afterTier : spot.beforeTier}
          <div class="landmark-card">
            <div class="landmark-top">
              <span class="landmark-rank num">#{spot.rank}</span>
              <span
                class="landmark-score num"
                style={`color: ${activeTier.textColor}; background: ${activeTier.softBg}; border-color: ${activeTier.border};`}
              >
                {activeScore.toFixed(1)}
              </span>
            </div>
            <div class="landmark-name" title={spot.name}>{spot.name}</div>
            <div class="landmark-meta num">
              {#if mode === 'after'}
                was {spot.beforeScore.toFixed(1)} · rank locked
              {:else}
                raw Beli score
              {/if}
            </div>
          </div>
        {/each}
      </div>
    </div>

    <div class="proof-strip" aria-label="Core guarantees">
      <div class="proof-item">
        <strong>100% Order Locked</strong>
        <span>Your #1 stays #1, every comparison untouched.</span>
      </div>
      <div class="proof-item">
        <strong>Apples-to-Apples Friends</strong>
        <span>Generous raters and tough critics on one scale.</span>
      </div>
      <div class="proof-item">
        <strong>Zero Extra Taps</strong>
        <span>Runs quietly behind the scenes.</span>
      </div>
    </div>

    <a class="scroll-cue" href="#problem">Explore the 2-minute pitch ↓</a>
  </div>
</section>

<style>
  .hero-stage {
    position: relative;
    overflow: hidden;
    width: 100%;
    min-height: calc(100svh - 56px);
    display: flex;
    flex-direction: column;
    justify-content: center;
    background: linear-gradient(180deg, #fffdf9 0%, #faf6ee 58%, var(--bg) 100%);
    border-bottom: 1px solid var(--border);
  }

  .hero-glow {
    position: absolute;
    inset: -12% -10% auto;
    height: 75%;
    background: radial-gradient(
      ellipse 62% 58% at 50% 38%,
      rgba(200, 90, 23, 0.11) 0%,
      rgba(234, 179, 8, 0.05) 45%,
      transparent 75%
    );
    pointer-events: none;
  }

  .hero-inner {
    position: relative;
    z-index: 1;
    max-width: 1140px;
    width: 100%;
    margin: 0 auto;
    padding: clamp(24px, 3.6vh, 44px) 20px clamp(20px, 3vh, 32px);
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: clamp(16px, 2.4vh, 26px);
  }

  .hero-header {
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
    max-width: 780px;
    gap: 12px;
  }

  .hero-eyebrow {
    display: inline-flex;
    align-items: center;
    font-size: 0.72rem;
    font-weight: 800;
    text-transform: uppercase;
    letter-spacing: 0.1em;
    color: var(--accent);
    background: var(--accent-soft);
    border: 1px solid rgba(200, 90, 23, 0.22);
    padding: 4px 12px;
    border-radius: 999px;
  }

  h1 {
    margin: 0;
    font-family: var(--font-display);
    font-size: clamp(2.15rem, 4.9vw, 3.9rem);
    line-height: 1.06;
    letter-spacing: -0.03em;
    color: var(--ink);
  }

  .headline-accent {
    display: block;
    color: var(--accent);
  }

  .hero-lead {
    margin: 0;
    max-width: 600px;
    font-size: clamp(0.96rem, 1.3vw, 1.1rem);
    line-height: 1.52;
    color: var(--ink-muted);
  }

  .hero-actions {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    align-items: center;
    gap: 10px;
    margin-top: 2px;
  }

  .cta-primary {
    display: inline-flex;
    align-items: center;
    text-decoration: none;
    background: var(--accent);
    color: #ffffff;
    font-size: 0.9rem;
    font-weight: 700;
    padding: 10px 20px;
    border-radius: 999px;
    box-shadow: 0 4px 14px rgba(200, 90, 23, 0.24);
    transition: background-color 0.14s ease, transform 0.14s ease, box-shadow 0.14s ease;
  }

  .cta-primary:hover {
    background: var(--accent-hover);
    transform: translateY(-1px);
    box-shadow: 0 6px 18px rgba(200, 90, 23, 0.28);
  }

  .cta-secondary {
    display: inline-flex;
    align-items: center;
    text-decoration: none;
    background: rgba(255, 255, 255, 0.85);
    color: var(--ink);
    border: 1px solid var(--border-strong);
    font-size: 0.88rem;
    font-weight: 600;
    padding: 9px 18px;
    border-radius: 999px;
    transition: background-color 0.14s ease, border-color 0.14s ease;
  }

  .cta-secondary:hover {
    background: var(--surface);
    border-color: var(--ink-soft);
  }

  .hero-showcase {
    width: 100%;
    max-width: 840px;
    background: rgba(255, 255, 255, 0.94);
    border: 1px solid var(--border);
    border-radius: 20px;
    padding: 16px 20px 18px;
    box-shadow:
      0 2px 6px rgba(31, 27, 22, 0.04),
      0 18px 44px rgba(31, 27, 22, 0.07);
    display: grid;
    gap: 14px;
  }

  .showcase-bar {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
  }

  .showcase-status {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 8px;
  }

  .status-title {
    font-size: 0.84rem;
    font-weight: 700;
    color: var(--ink);
  }

  .status-badge {
    font-size: 0.74rem;
    font-weight: 700;
    padding: 3px 10px;
    border-radius: 999px;
    transition: background-color 0.35s ease, color 0.35s ease;
  }

  .status-badge.is-before {
    color: var(--accent);
    background: var(--accent-soft);
  }

  .status-badge.is-after {
    color: #15803d;
    background: #dcfce7;
  }

  .mode-switch {
    display: inline-flex;
    align-items: center;
    background: var(--surface-subtle);
    border: 1px solid var(--border);
    border-radius: 999px;
    padding: 3px;
    gap: 2px;
  }

  .mode-btn {
    border: 0;
    background: transparent;
    color: var(--ink-muted);
    font-size: 0.78rem;
    font-weight: 600;
    padding: 5px 12px;
    border-radius: 999px;
    transition: background-color 0.16s ease, color 0.16s ease, box-shadow 0.16s ease;
  }

  .mode-btn:hover {
    color: var(--ink);
  }

  .mode-btn.active {
    background: var(--surface);
    color: var(--ink);
    font-weight: 700;
    box-shadow: 0 1px 3px rgba(31, 27, 22, 0.1);
  }

  .spectrum-wrap {
    display: grid;
    gap: 6px;
  }

  .spectrum-track {
    position: relative;
    height: 44px;
    border-radius: 12px;
    border: 1px solid var(--border);
    background: var(--surface);
    overflow: hidden;
  }

  .spectrum-zones {
    position: absolute;
    inset: 0;
    display: flex;
  }

  .spectrum-zone {
    height: 100%;
  }

  .tier-divider {
    position: absolute;
    top: 4px;
    bottom: 4px;
    width: 1px;
    border-left: 1px dashed rgba(31, 27, 22, 0.16);
    pointer-events: none;
  }

  .spectrum-dots {
    position: absolute;
    inset: 0;
  }

  .spectrum-dot {
    position: absolute;
    width: 7px;
    height: 7px;
    border-radius: 999px;
    transform: translate(-50%, -50%);
    opacity: 0.72;
    transition:
      left 850ms cubic-bezier(0.22, 1, 0.36, 1),
      background-color 500ms ease;
    will-change: left;
  }

  .spectrum-dot.featured {
    width: 11px;
    height: 11px;
    opacity: 1;
    z-index: 2;
    border: 2px solid #ffffff;
    box-shadow: 0 1px 4px rgba(31, 27, 22, 0.3);
  }

  .spectrum-axis {
    display: grid;
    grid-template-columns: auto 1fr auto 1fr auto 1fr auto;
    align-items: center;
    font-size: 0.7rem;
    color: var(--ink-soft);
    padding: 0 2px;
  }

  .axis-num {
    font-weight: 600;
  }

  .axis-tier {
    text-align: center;
    font-weight: 600;
    color: var(--ink-muted);
  }

  .landmark-grid {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: 10px;
  }

  .landmark-card {
    background: var(--surface-subtle);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 9px 11px;
    display: grid;
    gap: 4px;
    min-width: 0;
  }

  .landmark-top {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 6px;
  }

  .landmark-rank {
    font-size: 0.74rem;
    font-weight: 800;
    color: var(--ink-muted);
  }

  .landmark-score {
    font-size: 0.78rem;
    font-weight: 800;
    padding: 1px 8px;
    border-radius: 999px;
    border: 1px solid;
    transition: color 350ms ease, background-color 350ms ease, border-color 350ms ease;
  }

  .landmark-name {
    font-size: 0.81rem;
    font-weight: 700;
    color: var(--ink);
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  .landmark-meta {
    font-size: 0.7rem;
    line-height: 1.3;
    min-height: 1.3em;
    color: var(--ink-soft);
  }

  .proof-strip {
    width: 100%;
    max-width: 820px;
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    padding-top: 4px;
  }

  .proof-item {
    padding: 2px 16px;
    display: grid;
    gap: 2px;
    text-align: center;
    border-right: 1px solid var(--border);
  }

  .proof-item:last-child {
    border-right: 0;
  }

  .proof-item strong {
    font-size: 0.83rem;
    font-weight: 700;
    color: var(--ink);
  }

  .proof-item span {
    font-size: 0.76rem;
    line-height: 1.4;
    color: var(--ink-muted);
  }

  .scroll-cue {
    font-size: 0.78rem;
    font-weight: 600;
    color: var(--ink-soft);
    text-decoration: none;
    padding: 2px 8px;
    transition: color 0.14s ease, transform 0.14s ease;
  }

  .scroll-cue:hover {
    color: var(--accent);
    transform: translateY(1px);
  }

  @media (max-width: 760px) {
    .landmark-grid {
      grid-template-columns: repeat(2, minmax(0, 1fr));
    }

    .proof-strip {
      grid-template-columns: minmax(0, 1fr);
      gap: 10px;
      border-top: 1px solid var(--border);
      padding-top: 14px;
    }

    .proof-item {
      border-right: 0;
      padding: 0;
    }
  }

  @media (max-width: 640px) {
    .hero-stage {
      min-height: auto;
    }

    .hero-inner {
      padding: 22px 12px 24px;
      gap: 18px;
    }

    .hero-showcase {
      padding: 14px 12px 15px;
      border-radius: 16px;
      gap: 12px;
    }

    .mode-switch {
      width: 100%;
      justify-content: space-between;
    }

    .mode-btn {
      flex: 1;
      text-align: center;
    }
  }

  @media (prefers-reduced-motion: reduce) {
    .spectrum-dot,
    .status-badge,
    .landmark-score,
    .mode-btn,
    .cta-primary {
      transition: none;
    }
  }
</style>
