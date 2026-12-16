<script lang="ts">
  import { STRATEGY_LIST } from '../lib/foodInsights';

  type Props = {
    onBackToPitch: () => void;
  };

  let { onBackToPitch }: Props = $props();

  const pythonSnippet = `from ranknorm import redistribute, Strategy

items = [
    {"name": "A", "score": 8.1},
    {"name": "B", "score": 8.2},
    {"name": "C", "score": 8.2},
]

# Default strategy: quantile_map
normalized = redistribute(items, score_getter=lambda x: x["score"])

# Explicit strategy with options
normalized_piecewise = redistribute(
    items,
    score_getter=lambda x: x["score"],
    strategy=Strategy.PIECEWISE_BUCKET,
    options={"bucket_count": 5},
)`;

  const goSnippet = `package main

import (
\t"fmt"
\t"github.com/rohanvarshney/beli-ranking-normalization/go/ranknorm"
)

type Item struct {
\tName  string
\tScore float64
}

func main() {
\titems := []Item{
\t\t{Name: "A", Score: 8.1},
\t\t{Name: "B", Score: 8.2},
\t\t{Name: "C", Score: 8.2},
\t}

\tout, err := ranknorm.Redistribute(
\t\titems,
\t\tfunc(i Item) float64 { return i.Score },
\t\tfunc(i *Item, v float64) { i.Score = v },
\t\tranknorm.StrategyQuantileMap,
\t\tnil,
\t)
\tif err != nil {
\t\tpanic(err)
\t}
\tfmt.Println(out)
}`;
</script>

<article class="tech-page">
  <header class="tech-hero card">
    <div class="tech-hero-top">
      <span class="section-eyebrow">Technical Architecture &amp; SDK</span>
      <button type="button" class="back-pill" onclick={onBackToPitch}>
        ← Back to Product Pitch
      </button>
    </div>

    <h1>Algorithms, Guarantees &amp; Cross-Language SDK</h1>
    <p class="tech-lead">
      A deterministic, stateless normalization layer that maps crowded ratings on
      <code class="tech-term">(1.0, 10.0]</code> to a calibrated distribution while strictly
      preserving relative rank order. Implemented identically in Python, Go, and TypeScript.
    </p>

    <div class="spec-strip">
      <div class="spec-item">
        <span class="spec-label">Domain &amp; Range</span>
        <strong class="num"><code>(1.0, 10.0]</code></strong>
      </div>
      <div class="spec-item">
        <span class="spec-label">Time Complexity</span>
        <strong class="num"><code>O(n log n)</code></strong>
      </div>
      <div class="spec-item">
        <span class="spec-label">Space Complexity</span>
        <strong class="num"><code>O(n)</code></strong>
      </div>
      <div class="spec-item">
        <span class="spec-label">Runtimes</span>
        <strong>Python · Go · TypeScript</strong>
      </div>
    </div>
  </header>

  <section class="pitch-section" aria-labelledby="tech-contract-title">
    <div class="section-head">
      <span class="section-eyebrow">01 · Mathematical Contract</span>
      <h2 id="tech-contract-title" class="section-title">Input/Output Guarantees</h2>
      <p class="section-lead">
        Every strategy enforces the same invariants so downstream ranking, sorting, and display
        layers can swap curves without risking order inversions.
      </p>
    </div>

    <div class="contract-grid">
      <div class="contract-card card">
        <h3>Strict Order Preservation</h3>
        <p>
          For every pair of items <code class="tech-term">(a, b)</code> in a user's list,
          <code class="tech-term">raw_a &lt; raw_b ⇒ new_a ≤ new_b</code>. Head-to-head
          rankings are never inverted.
        </p>
      </div>

      <div class="contract-card card">
        <h3>Deterministic Tie Handling</h3>
        <p>
          Stable sorting preserves original relative order on equal scores, and identical raw
          vectors always produce bit-for-bit reproducible outputs.
        </p>
      </div>

      <div class="contract-card card">
        <h3>Bounded &amp; Clamped Output</h3>
        <p>
          Inputs are validated against <code class="tech-term">(1.0, 10.0]</code>; outputs are
          clamped to <code class="tech-term">(1.0 + ε, 10.0]</code> with item count and identity
          preserved.
        </p>
      </div>

      <div class="contract-card card">
        <h3>Graceful Edge Cases</h3>
        <p>
          Lists with <code class="tech-term">n ≤ 1</code> or zero variance (all scores identical)
          are handled cleanly without division-by-zero or NaN propagation.
        </p>
      </div>
    </div>
  </section>

  <section class="pitch-section" aria-labelledby="tech-algos-title">
    <div class="section-head">
      <span class="section-eyebrow">02 · Statistical Strategies</span>
      <h2 id="tech-algos-title" class="section-title">Three Redistribution Algorithms</h2>
      <p class="section-lead">
        Each strategy trades off uniform separation against preserving raw distribution shape.
      </p>
    </div>

    <div class="algo-list">
      {#each STRATEGY_LIST as item (item.id)}
        <article class="algo-card card">
          <div class="algo-head">
            <div>
              <span class="algo-product-name">{item.title}</span>
              <h3>{item.techTitle}</h3>
            </div>
            <code class="algo-code">{item.code}</code>
          </div>
          <p class="algo-detail">{item.techDetail}</p>
          <div class="algo-meta">
            <span class="algo-tag">{item.bestFor}</span>
            {#if item.id === 'piecewise_bucket'}
              <span class="algo-option">
                Option: <code class="tech-term">bucket_count</code> (default <code class="tech-term">4</code>, tested <code class="tech-term">2–12</code>)
              </span>
            {/if}
          </div>
        </article>
      {/each}
    </div>
  </section>

  <section class="pitch-section" aria-labelledby="tech-sdk-title">
    <div class="section-head">
      <span class="section-eyebrow">03 · Production SDKs</span>
      <h2 id="tech-sdk-title" class="section-title">Python &amp; Go Packages</h2>
      <p class="section-lead">
        Generic, zero-dependency implementations with matching order-preservation test suites in
        both languages.
      </p>
    </div>

    <div class="sdk-grid">
      <div class="sdk-card card">
        <div class="sdk-head">
          <h3>Python SDK</h3>
          <code class="tech-term">python/ranknorm</code>
        </div>
        <pre class="code-block"><code>{pythonSnippet}</code></pre>
        <p class="sdk-test-cmd">
          Test suite: <code class="tech-term">PYTHONPATH=python python -m pytest python/tests</code>
        </p>
      </div>

      <div class="sdk-card card">
        <div class="sdk-head">
          <h3>Go SDK</h3>
          <code class="tech-term">go/ranknorm</code>
        </div>
        <pre class="code-block"><code>{goSnippet}</code></pre>
        <p class="sdk-test-cmd">
          Test suite: <code class="tech-term">cd go &amp;&amp; go test ./...</code>
        </p>
      </div>
    </div>
  </section>

  <section class="pitch-section" aria-labelledby="tech-caveats-title">
    <div class="section-head">
      <span class="section-eyebrow">04 · Integration Notes</span>
      <h2 id="tech-caveats-title" class="section-title">Operational Caveats</h2>
    </div>

    <div class="caveat-card card">
      <ul>
        <li>
          <strong>Retune hard-coded thresholds:</strong> Because redistribution stretches score
          calibration, downstream consumers relying on fixed raw cutoffs (e.g.,
          <code class="tech-term">score &gt;= 8.5</code>) should retune thresholds or read raw
          scores alongside calibrated scores.
        </li>
        <li>
          <strong>Layer separation:</strong> Keep raw scores as the source of truth in storage and
          apply normalization purely in the ranking, recommendation, or display layer so experiments
          remain 100% reversible.
        </li>
      </ul>
    </div>
  </section>

  <footer class="tech-footer">
    <button type="button" class="footer-btn secondary" onclick={onBackToPitch}>
      ← Back to Product Pitch
    </button>
    <a
      class="footer-btn primary"
      href="https://github.com/rohanvarshney/beli-ranking-normalization"
      target="_blank"
      rel="noopener noreferrer"
    >
      Explore Python &amp; Go SDK on GitHub ↗
    </a>
  </footer>
</article>

<style>
  .tech-page {
    display: grid;
    gap: 40px;
  }

  .tech-hero {
    padding: 28px 30px 24px;
    display: grid;
    gap: 14px;
    background: linear-gradient(180deg, #ffffff 0%, #fcf9f4 100%);
  }

  .tech-hero-top {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
  }

  .back-pill {
    border: 1px solid var(--border-strong);
    background: var(--surface);
    color: var(--ink);
    font-size: 0.82rem;
    font-weight: 700;
    padding: 6px 13px;
    border-radius: 999px;
    cursor: pointer;
    transition: background-color 0.12s ease, border-color 0.12s ease;
  }

  .back-pill:hover {
    background: var(--accent-soft);
    border-color: var(--accent);
    color: var(--accent);
  }

  h1 {
    margin: 0;
    font-family: var(--font-display);
    font-size: clamp(1.65rem, 3vw, 2.3rem);
    line-height: 1.15;
    letter-spacing: -0.02em;
    color: var(--ink);
  }

  .tech-lead {
    margin: 0;
    max-width: 780px;
    font-size: 0.98rem;
    line-height: 1.56;
    color: var(--ink-muted);
  }

  .spec-strip {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: 12px;
    padding-top: 14px;
    border-top: 1px dashed var(--border);
  }

  .spec-item {
    background: var(--surface-subtle);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 10px 12px;
    display: grid;
    gap: 3px;
  }

  .spec-label {
    font-size: 0.72rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.05em;
    color: var(--ink-soft);
  }

  .spec-item strong {
    font-size: 0.88rem;
    color: var(--ink);
  }

  .spec-item code {
    font-family: var(--font-mono);
    font-size: 0.82rem;
  }

  .contract-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 14px;
  }

  .contract-card {
    padding: 18px 20px;
    display: grid;
    gap: 6px;
    align-content: start;
  }

  .contract-card h3 {
    margin: 0;
    font-size: 0.98rem;
    font-weight: 700;
    color: var(--ink);
  }

  .contract-card p {
    margin: 0;
    font-size: 0.86rem;
    line-height: 1.52;
    color: var(--ink-muted);
  }

  .algo-list {
    display: grid;
    gap: 14px;
  }

  .algo-card {
    padding: 18px 20px;
    display: grid;
    gap: 10px;
  }

  .algo-head {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    align-items: flex-start;
    gap: 10px;
  }

  .algo-product-name {
    display: block;
    font-size: 0.74rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.05em;
    color: var(--accent);
    margin-bottom: 2px;
  }

  .algo-head h3 {
    margin: 0;
    font-size: 1.04rem;
    font-weight: 700;
    color: var(--ink);
  }

  .algo-code {
    font-family: var(--font-mono);
    font-size: 0.78rem;
    font-weight: 700;
    color: var(--ink);
    background: var(--surface-subtle);
    border: 1px solid var(--border);
    padding: 3px 9px;
    border-radius: 999px;
  }

  .algo-detail {
    margin: 0;
    font-size: 0.88rem;
    line-height: 1.55;
    color: var(--ink-muted);
  }

  .algo-meta {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 10px;
  }

  .algo-tag {
    font-size: 0.74rem;
    font-weight: 600;
    color: var(--ink-muted);
    background: var(--surface-subtle);
    padding: 3px 9px;
    border-radius: 999px;
  }

  .algo-option {
    font-size: 0.8rem;
    color: var(--ink-muted);
  }

  .sdk-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 16px;
  }

  .sdk-card {
    padding: 18px 20px;
    display: grid;
    gap: 12px;
    align-content: start;
    min-width: 0;
  }

  .sdk-head {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
  }

  .sdk-head h3 {
    margin: 0;
    font-size: 0.98rem;
    font-weight: 700;
    color: var(--ink);
  }

  .code-block {
    margin: 0;
    padding: 12px 14px;
    background: #1f1b16;
    color: #f8f4ed;
    border-radius: 10px;
    font-family: var(--font-mono);
    font-size: 0.76rem;
    line-height: 1.5;
    overflow-x: auto;
  }

  .sdk-test-cmd {
    margin: 0;
    font-size: 0.8rem;
    color: var(--ink-muted);
  }

  .caveat-card {
    padding: 18px 22px;
  }

  .caveat-card ul {
    margin: 0;
    padding-left: 18px;
    display: grid;
    gap: 10px;
    font-size: 0.88rem;
    line-height: 1.55;
    color: var(--ink-muted);
  }

  .caveat-card strong {
    color: var(--ink);
  }

  .tech-footer {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
    padding-top: 8px;
  }

  .footer-btn {
    display: inline-flex;
    align-items: center;
    text-decoration: none;
    font-size: 0.88rem;
    font-weight: 700;
    padding: 10px 18px;
    border-radius: 999px;
    cursor: pointer;
    transition: background-color 0.14s ease, border-color 0.14s ease;
  }

  .footer-btn.secondary {
    background: var(--surface);
    color: var(--ink);
    border: 1px solid var(--border-strong);
  }

  .footer-btn.secondary:hover {
    background: var(--surface-subtle);
  }

  .footer-btn.primary {
    background: var(--accent);
    color: #ffffff;
    border: 1px solid var(--accent);
  }

  .footer-btn.primary:hover {
    background: var(--accent-hover);
  }

  @media (max-width: 860px) {
    .spec-strip,
    .contract-grid,
    .sdk-grid {
      grid-template-columns: minmax(0, 1fr);
    }
  }

  @media (max-width: 640px) {
    .tech-hero {
      padding: 20px 16px 18px;
    }

    .contract-card,
    .algo-card,
    .sdk-card,
    .caveat-card {
      padding: 15px 14px;
    }
  }
</style>
