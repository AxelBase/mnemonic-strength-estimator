<script>
  import { base } from '$app/paths';

  const posts = [
    {
      href: '/blog/posts/post1',
      title: 'Why Mnemonic Seed Strength Matters for Crypto Security',
      description: 'Explains why low-entropy or predictable seed phrases are vulnerable to brute-force and dictionary attacks — and how this tool helps identify those risks in seconds.'
    },
    {
      href: '/blog/posts/post2',
      title: 'How Entropy is Calculated from Word Count in BIP-39',
      description: 'Detailed breakdown of how 12–24 words translate to 128–256 bits of entropy, including the exact formula used by the estimator and what each level really means for security.'
    },
    {
      href: '/blog/posts/post3',
      title: 'The Role of the BIP-39 Checksum in Preventing Errors',
      description: 'How the last few bits act as a cryptographic checksum, why the tool rejects phrases with typos or reordering, and what “Invalid checksum” actually tells you.'
    },
    {
      href: '/blog/posts/post4',
      title: 'Common Predictable Patterns That Weaken Your Seed',
      description: 'Repeating words, sequential indices, alphabetical sorting, short word lists — how these patterns are detected and how much effective entropy they destroy.'
    },
    {
      href: '/blog/posts/post5',
      title: 'Understanding the Strength Score and Category Labels',
      description: 'How the 0–100 score is computed, what the Weak / Moderate / Strong thresholds represent, and how pattern penalties influence the final rating you see.'
    },
    {
      href: '/blog/posts/post6',
      title: 'Best Practices for Creating and Handling Strong Mnemonics',
      description: 'Recommendations for secure offline generation, never reusing phrases, avoiding brainwallets, using passphrases, and storing seeds safely offline.'
    },
    {
      href: '/blog/posts/post7',
      title: 'Limitations of Mnemonics and Additional Security Layers',
      description: 'Risks that remain even with high-entropy seeds (physical theft, partial exposure, coercion), and how passphrases, multisig wallets and shamir backups add meaningful protection.'
    }
  ];
</script>

<svelte:head>
  <title>Mnemonic Strength Insights</title>
  <meta
    name="description"
    content="Guides and explanations about BIP-39 mnemonic strength, entropy calculation, checksum validation, pattern risks, scoring logic, and seed phrase security best practices."
  />
</svelte:head>

<div class="container py-5 position-relative">
  <!-- Optional subtle heading accent -->
  <div class="text-center mb-5">
    <h1 class="display-4 fw-bold" style="color: var(--brand-red);">
      Mnemonic Strength Insights
    </h1>
    <p class="lead text-muted mt-3" style="max-width: 720px; margin: 0 auto;">
      Understand how this client-side tool evaluates BIP-39 seed phrases — from entropy and checksum mechanics
      to pattern detection and real security implications.
      <br />
      <small class="text-muted">All processing happens in your browser — zero data leaves your device.</small>
    </p>
  </div>

  <div class="row row-cols-1 row-cols-md-2 row-cols-lg-3 g-4">
    {#each posts as post}
      <div class="col">
        <a
          href="{base}{post.href}"
          class="text-decoration-none h-100 d-block"
        >
          <div class="glass-card h-100 d-flex flex-column p-4">
            <h5
              class="fw-semibold mb-3"
              style="color: var(--accent-red); line-height: 1.4;"
            >
              {post.title}
            </h5>
            <p class="flex-grow-1 mb-4" style="color: var(--text-main); opacity: 0.92;">
              {post.description}
            </p>
            <div class="mt-auto">
              <span
                class="btn-red d-inline-block px-4 py-2"
                style="font-size: 0.95rem;"
              >
                Read more →
              </span>
            </div>
          </div>
        </a>
      </div>
    {/each}
  </div>
</div>

<style>
  /* Optional local overrides / enhancements */
  .glass-card {
    transition: transform 0.35s cubic-bezier(0.34, 1.56, 0.64, 1), box-shadow 0.35s ease;
  }

  .glass-card:hover {
    transform: translateY(-12px) scale(1.02);
    box-shadow: 0 20px 50px rgba(65, 34, 39, 0.18) !important;
  }

  @media (max-width: 576px) {
    h1.display-4 {
      font-size: 2.4rem;
    }
    .lead {
      font-size: 1.1rem;
    }
  }
</style>