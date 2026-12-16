<section id="pitch" class="hero-cover card">
  <div class="hero-content">
    <span class="section-eyebrow">Product Proposal for Beli</span>
    <h1>Make Every Point on Beli Mean Something Again</h1>
    <p class="hero-lead">
      Beli's head-to-head ranking is the best way to build a restaurant list. But once a diner logs
      50+ spots, almost everything crowds into the low 8s—blurring all-time favorites and average
      weeknight meals together. Automatic score calibration unlocks the full 1–10 scale so every
      number feels earned, without changing a single rank.
    </p>

    <div class="hero-actions">
      <a class="cta-primary" href="#demo">See It in Action ↓</a>
      <a class="cta-secondary" href="#problem">Read the 2-Minute Pitch ↓</a>
      <a class="cta-link" href="#technical">Technical Deep-Dive →</a>
    </div>
  </div>

  <div class="pillar-grid">
    <div class="pillar-card">
      <div class="pillar-title">100% Order Locked</div>
      <p class="pillar-copy">
        Your #1 spot stays #1, and every head-to-head comparison stays untouched.
      </p>
    </div>

    <div class="pillar-card">
      <div class="pillar-title">Apples-to-Apples Friends</div>
      <p class="pillar-copy">
        Generous raters and tough critics finally speak the same 1–10 language.
      </p>
    </div>

    <div class="pillar-card">
      <div class="pillar-title">Zero Extra Taps</div>
      <p class="pillar-copy">
        Runs quietly in the background—no re-ranking, no new prompts for diners.
      </p>
    </div>
  </div>
</section>

<style>
  .hero-cover {
    padding: 32px 30px 28px;
    display: grid;
    gap: 24px;
    background: linear-gradient(180deg, #ffffff 0%, #fcf9f4 100%);
  }

  .hero-content {
    display: grid;
    gap: 12px;
    max-width: 780px;
  }

  h1 {
    margin: 0;
    font-family: var(--font-display);
    font-size: clamp(1.75rem, 3.4vw, 2.55rem);
    line-height: 1.12;
    letter-spacing: -0.025em;
    color: var(--ink);
  }

  .hero-lead {
    margin: 0;
    font-size: 1.03rem;
    line-height: 1.58;
    color: var(--ink-muted);
  }

  .hero-actions {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 12px;
    margin-top: 4px;
  }

  .cta-primary {
    display: inline-flex;
    align-items: center;
    text-decoration: none;
    background: var(--accent);
    color: #ffffff;
    font-size: 0.9rem;
    font-weight: 700;
    padding: 10px 18px;
    border-radius: 999px;
    transition: background-color 0.14s ease, transform 0.14s ease;
  }

  .cta-primary:hover {
    background: var(--accent-hover);
    transform: translateY(-1px);
  }

  .cta-secondary {
    display: inline-flex;
    align-items: center;
    text-decoration: none;
    background: var(--surface);
    color: var(--ink);
    border: 1px solid var(--border-strong);
    font-size: 0.88rem;
    font-weight: 600;
    padding: 9px 16px;
    border-radius: 999px;
    transition: background-color 0.14s ease, border-color 0.14s ease;
  }

  .cta-secondary:hover {
    background: var(--surface-subtle);
  }

  .cta-link {
    display: inline-flex;
    align-items: center;
    text-decoration: none;
    color: var(--accent);
    font-size: 0.86rem;
    font-weight: 700;
    padding: 6px 4px;
    transition: opacity 0.14s ease;
  }

  .cta-link:hover {
    opacity: 0.78;
    text-decoration: underline;
    text-underline-offset: 3px;
  }

  .pillar-grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 14px;
    padding-top: 18px;
    border-top: 1px dashed var(--border);
  }

  .pillar-card {
    background: var(--surface-subtle);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 13px 15px;
    display: grid;
    gap: 4px;
  }

  .pillar-title {
    font-size: 0.9rem;
    font-weight: 700;
    color: var(--ink);
  }

  .pillar-copy {
    margin: 0;
    font-size: 0.82rem;
    line-height: 1.45;
    color: var(--ink-muted);
  }

  @media (max-width: 820px) {
    .hero-cover {
      padding: 22px 18px 20px;
      gap: 18px;
    }

    .pillar-grid {
      grid-template-columns: minmax(0, 1fr);
      gap: 10px;
    }
  }

  @media (max-width: 640px) {
    .hero-cover {
      padding: 18px 14px 16px;
      gap: 16px;
    }

    .hero-lead {
      font-size: 0.94rem;
    }

    .pillar-card {
      padding: 12px 13px;
    }
  }
</style>
