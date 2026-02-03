<script>
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Common Predictable Patterns That Weaken Your Seed</title>
  <meta name="description" content="Explore the most frequent human-introduced patterns that reduce mnemonic strength and how the estimator identifies them to help you avoid dangerous choices." />
  <meta property="og:title" content="Common Predictable Patterns That Weaken Your Seed" />
  <meta property="og:description" content="Explore the most frequent human-introduced patterns that reduce mnemonic strength and how the estimator identifies them to help you avoid dangerous choices." />
  <meta property="og:url" content="{base}/blog/posts/post4" />
  <meta property="og:type" content="article" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}/blog">Blog</a>
    <span>/</span>
    <p>Common Predictable Patterns</p>
  </div>

  <article class="prose">
    <h1>Common Predictable Patterns That Weaken Your Seed</h1>
    
    <p class="post-meta">Published: February 18, 2026</p>

    <p>Even when people use the full twenty-four words from the BIP-39 list, the phrase can still be dramatically weaker than it appears if it contains patterns that humans tend to create. These patterns shrink the number of possible combinations an attacker needs to test, sometimes by orders of magnitude. The estimator detects several of the most common ones and applies penalties to reflect their real impact on security.</p>

    <h2>Repeating Words or Short Word Sets</h2>
    <p>Using the same word multiple times or drawing from only a small subset of the two thousand forty-eight possible words is one of the easiest mistakes. Each repeated word removes possibilities from the keyspace. If half the phrase repeats the same few terms the effective strength can drop far below the nominal entropy level. The tool measures uniqueness and reduces the score accordingly when repetition is detected.</p>

    <h2>Sequential Ordering from the Word List</h2>
    <p>Some users pick words that appear consecutively in the official BIP-39 word list, such as abandon, ability, able, about, and so on. Because the list is sorted, this creates a very narrow and guessable path. The estimator checks for strict ascending sequences and applies a significant penalty when it finds them, as these phrases are among the fastest to crack.</p>

    <h2>Alphabetical or Reverse Alphabetical Sorting</h2>
    <p>Arranging words in alphabetical order or reverse order is another frequent human habit when trying to remember or organize a phrase. While it may feel logical to the owner, it is trivial for software to test every possible sorted permutation. The tool identifies this structure and lowers the strength rating to warn that the phrase is far less random than its word count suggests.</p>

    <h2>Other Subtle Weaknesses</h2>
    <p>Less obvious patterns include choosing words that start with the same letter, follow a theme such as animals or colors, or match a personal mnemonic device like a sentence or song lyric. These reduce randomness in ways that are harder to quantify but still meaningful. The estimator focuses on the most exploitable and measurable cases while reminding users that any non-random generation method carries risk.</p>

    <p>Whenever the tool applies a pattern penalty it shows the adjustment clearly. This transparency helps you understand exactly why a high word-count phrase still receives a low or moderate rating and motivates you to generate a truly random replacement.</p>

    <p class="italic-note">The best seed phrases have no detectable structure at all. If a pattern is obvious to you, it is likely obvious to an attacker as well.</p>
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