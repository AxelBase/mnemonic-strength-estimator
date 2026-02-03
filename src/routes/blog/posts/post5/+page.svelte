<script>
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Understanding the Strength Score and Category Labels</title>
  <meta name="description" content="Learn how the estimator computes the 0-100 strength score, what the Weak, Moderate, and Strong categories actually mean, and how to interpret the final rating." />
  <meta property="og:title" content="Understanding the Strength Score and Category Labels" />
  <meta property="og:description" content="Learn how the estimator computes the 0-100 strength score, what the Weak, Moderate, and Strong categories actually mean, and how to interpret the final rating." />
  <meta property="og:url" content="{base}/blog/posts/post5" />
  <meta property="og:type" content="article" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}/blog">Blog</a>
    <span>/</span>
    <p>Understanding the Strength Score</p>
  </div>

  <article class="prose">
    <h1>Understanding the Strength Score and Category Labels</h1>
    
    <p class="post-meta">Published: February 20, 2026</p>

    <p>The core output of the Mnemonic Strength Estimator is a single number between zero and one hundred, accompanied by one of three category labels: Weak, Moderate, or Strong. This score condenses complex cryptographic concepts into something easy to understand at a glance while still reflecting real security properties.</p>

    <h2>How the Base Score Is Calculated</h2>
    <p>The starting point is the raw entropy in bits divided by two hundred fifty-six, then multiplied by one hundred. A full two hundred fifty-six-bit phrase scores one hundred percent before any adjustments. A standard twelve-word phrase with one hundred twenty-eight bits begins at fifty percent. This gives a theoretical maximum that assumes perfect randomness and no patterns.</p>

    <h2>Pattern Penalties Reduce the Final Score</h2>
    <p>After calculating the base, the tool scans for predictable structures. Repeating words, sequential ordering, and alphabetical sorting each trigger fixed penalties that subtract points from the base score. The more severe or numerous the patterns, the larger the reduction. A phrase with high entropy but obvious repetition can easily drop from Strong into Moderate or even Weak territory. The final number therefore represents effective strength after accounting for human biases that reduce randomness.</p>

    <h2>What Each Category Really Means</h2>
    <p>Scores below fifty fall into the Weak category. These phrases are vulnerable to practical attacks today using consumer hardware or cloud resources. They should never be used for meaningful value. Scores between fifty and eighty are Moderate. They offer reasonable protection against casual threats but may not withstand determined, well-resourced attackers over time. Scores above eighty are Strong. These provide excellent long-term security assuming the phrase remains secret.</p>

    <h2>Interpreting Results in Practice</h2>
    <p>A twenty-four-word phrase that scores ninety-five or higher is excellent and suitable for high-value storage. A twelve-word phrase scoring around forty after penalties is a clear signal to regenerate it. The color-coded progress bar reinforces the message visually: red for danger, yellow-orange for caution, green for confidence. Always aim for the green zone when protecting important assets.</p>

    <p>The score is deliberately conservative. It errs on the side of caution so you are never misled into overestimating security.</p>

    <p class="italic-note">Treat anything below Strong as a prompt to improve your seed generation process immediately.</p>
  </article>
</div>

<style>
  .post-layout {
    max-width: 800px;
    padding-top: 2rem;
    padding-bottom: 4rem;
  }

  .breadcrumbs {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    margin-bottom: 1.5rem;
    font-size: 0.9rem;
    color: var(--text-secondary);
  }
  .breadcrumbs a {
    color: var(--accent-red);
  }
  .breadcrumbs a:hover {
    text-decoration: underline;
  }
  .breadcrumbs p {
    margin: 0;
  }

  .prose {
    line-height: 1.8;
  }

  .prose .post-meta {
    color: var(--text-secondary);
    font-size: 0.9rem;
    margin-bottom: 2rem;
    border-bottom: 1px solid var(--glass-border);
    padding-bottom: 1rem;
  }

  .prose h1, .prose h2 {
    color: var(--accent-red);
  }

  .prose h1 {
    font-size: 2.5rem;
    margin-bottom: 0.5rem;
  }

  .prose h2 {
    margin-top: 2.5rem;
    border-bottom: 1px solid var(--glass-border);
    padding-bottom: 0.5rem;
  }

  .prose p {
    color: var(--text-main);
  }

  .prose .italic-note {
    font-style: italic;
    color: var(--text-secondary);
    text-align: center;
    margin-top: 3rem;
  }
</style>