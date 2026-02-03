<script>
  import { fade, fly } from 'svelte/transition';
  import { validateMnemonic, getEntropy, detectPatterns, calculateScore } from '$lib/mnemonic/strength';
  import { base } from '$app/paths';

  let mnemonic = '';
  let result = null;

  function analyzePatterns(words) {
    const uniqueCount = new Set(words).size;
    const repetitionRatio = uniqueCount / words.length;

    const indices = words.map((_, i) => i);
    const isRepeatedHeavy = repetitionRatio < 0.5;

    return {
      wordCount: words.length,
      uniqueCount,
      repetitionRatio,
      heavyRepetition: isRepeatedHeavy
    };
  }

  async function calculate() {
    result = null;

    const validation = await validateMnemonic(mnemonic);
    if (!validation.valid) {
      result = { valid: false, error: validation.error };
      return;
    }

    const words = mnemonic.trim().toLowerCase().split(/\s+/);
    const entropy = getEntropy(words.length);
    const penalty = detectPatterns(words);
    const scoreInfo = calculateScore(entropy, penalty);
    const patterns = analyzePatterns(words);

    result = {
      valid: true,
      entropy,
      penalty,
      ...scoreInfo,
      patterns
    };
  }
</script>

<svelte:head>
  <title>Mnemonic Strength Estimator – Check BIP-39 Seed Phrase Security</title>
  <meta name="description" content="Free, 100% client-side tool to evaluate BIP-39 mnemonic strength. Instant entropy calculation, checksum validation, pattern detection and realistic security scoring — no data ever leaves your browser." />
  <meta name="keywords" content="BIP-39, mnemonic strength, seed phrase checker, entropy calculator, crypto wallet security, checksum validation, pattern detection, offline tool" />
  
  <!-- Open Graph / Facebook, LinkedIn, etc. -->
  <meta property="og:title" content="Mnemonic Strength Estimator – Evaluate Your Seed Phrase Security" />
  <meta property="og:description" content="Privacy-first, browser-only utility that analyzes BIP-39 mnemonics for entropy, checksum validity and dangerous patterns. Get an instant 0–100 strength score." />
  <meta property="og:type" content="website" />
  <meta property="og:url" content="{base}/" />
  <meta property="og:image" content="{base}/AxelLab-Logo1.jpg" /> <!-- add a real 1200×630 image later -->

  <!-- Twitter / X Cards -->
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="Mnemonic Strength Estimator – Check BIP-39 Seed Security" />
  <meta name="twitter:description" content="Client-side BIP-39 mnemonic analyzer. Entropy, checksum, pattern penalties — all processed locally. Never enter real wallet seeds." />
  <meta name="twitter:image" content="{base}/AxelLab-Logo1.jpg" />
</svelte:head>

<div class="row justify-content-center" in:fade={{ duration: 1000 }}>
  <div class="col-lg-8">
    <div class="glass-card p-5 mb-5 text-center">
      <h1 class="display-5 fw-bold mb-3" style="color: var(--brand-red)">Secure Estimator</h1>
      <p class="text-muted">Analyze your mnemonic strength with privacy-first calculations.</p>

      <div class="my-4">
        <textarea
          bind:value={mnemonic}
          class="form-control"
          rows="3"
          placeholder="Paste mnemonic here..."
        ></textarea>
      </div>

      <button class="btn-red w-100 py-3 shadow" on:click={calculate}>
        Check Strength
      </button>

      {#if result}
        <div class="mt-4 p-4 rounded-4" in:fly={{ y: 20 }} style="background: rgba(0,0,0,0.1)">
          {#if result.error}
            <div class="text-danger fw-semibold">{result.error}</div>
          {:else}
            <!-- SUMMARY -->
            <div class="d-flex justify-content-between mb-2">
              <span>Score: <b>{result.score}%</b></span>
              <span class="text-uppercase fw-bold">{result.category}</span>
            </div>

            <div class="progress rounded-pill mb-4" style="height: 10px;">
              <div
                class="progress-bar {result.category === 'Weak'
                  ? 'bg-danger'
                  : result.category === 'Moderate'
                  ? 'bg-warning'
                  : 'bg-success'}"
                style="width: {result.score}%"
              ></div>
            </div>

            <!-- STRENGTH ANALYSIS TABLE -->
            <div class="table-responsive">
              <table class="table table-sm align-middle mb-0">
                <thead>
                  <tr>
                    <th>Factor</th>
                    <th>Description</th>
                    <th class="text-center">Status</th>
                  </tr>
                </thead>
                <tbody>
                  <tr>
                    <td>Checksum</td>
                    <td>Valid BIP39 checksum</td>
                    <td class="text-center text-success fw-bold">✔</td>
                  </tr>

                  <tr>
                    <td>Word Count</td>
                    <td>{result.patterns.wordCount} words ({result.entropy} bits theoretical)</td>
                    <td class="text-center text-success fw-bold">✔</td>
                  </tr>

                  <tr>
                    <td>Unique Words</td>
                    <td>
                      {result.patterns.uniqueCount} unique
                      ({Math.round(result.patterns.repetitionRatio * 100)}%)
                    </td>
                    <td class="text-center">
                      {#if result.patterns.heavyRepetition}
                        <span class="text-danger fw-bold">✖</span>
                      {:else}
                        <span class="text-success fw-bold">✔</span>
                      {/if}
                    </td>
                  </tr>

                  <tr>
                    <td>Pattern Penalty</td>
                    <td>Detected repetition / structure</td>
                    <td class="text-center">
                      {#if result.penalty > 40}
                        <span class="text-danger fw-bold">High</span>
                      {:else if result.penalty > 20}
                        <span class="text-warning fw-bold">Medium</span>
                      {:else}
                        <span class="text-success fw-bold">Low</span>
                      {/if}
                    </td>
                  </tr>

                  <tr>
                    <td>Effective Strength</td>
                    <td>Entropy after pattern penalties</td>
                    <td class="text-center fw-bold text-danger">
                      {result.category}
                    </td>
                  </tr>
                </tbody>
              </table>
            </div>

            {#if result.category === 'Weak'}
              <div class="alert alert-danger mt-4 mb-0 small">
                This mnemonic is structurally valid but cryptographically weak.
                Heavy repetition or known example patterns drastically reduce real entropy.
              </div>
            {/if}
          {/if}
        </div>
      {/if}
    </div>
  </div>
</div>

<section id="about" class="py-5" in:fade={{ delay: 200 }}>
  <div class="glass-card p-5">
    <h3 class="mb-4 fw-bold" style="color: var(--accent-red);">About This Tool</h3>
    
    <p>The <strong>Mnemonic Strength Estimator</strong> is a 100% client-side web utility designed to help cryptocurrency users, security researchers and wallet holders quickly and privately evaluate the cryptographic strength of BIP-39 mnemonic seed phrases.</p>

    <p>Most modern cryptocurrency wallets use the BIP-39 standard to convert 128–256 bits of random entropy into 12–24 human-readable words selected from a fixed 2048-word English list. These words become the master key that can regenerate your private keys and recover your funds. Because the mnemonic is the single most critical piece of secret information, understanding its real security properties — beyond just word count — is essential.</p>

    <p>This tool performs five core checks entirely inside your browser:</p>
    <ul>
      <li>Confirms all words are valid members of the official BIP-39 English word list</li>
      <li>Verifies the correct number of words (only 12, 15, 18, 21 or 24 are accepted)</li>
      <li>Validates the embedded SHA-256 checksum that protects against transcription errors, word reordering and tampering</li>
      <li>Calculates the exact entropy in bits (32 bits of entropy per three words after checksum deduction)</li>
      <li>Detects and penalizes common human-introduced patterns that drastically reduce effective randomness (repeating words, sequential ordering, alphabetical sorting)</li>
    </ul>

    <p>After analysis you receive a clear 0–100 strength score and one of three category labels:</p>
    <ul>
      <li><strong>Strong</strong> (Greater than 80) — excellent long-term protection</li>
      <li><strong>Moderate</strong> (50–80) — reasonable but with noticeable weaknesses</li>
      <li><strong>Weak</strong> (Less than 50) — vulnerable to practical attacks today</li>
    </ul>

    <p>Because <strong>every calculation happens locally</strong>, your mnemonic phrase never leaves your device. There are no servers, no APIs, no logging, no analytics, and no persistent storage of your input. The tool is deliberately designed for <strong>educational and testing purposes only</strong>. Under no circumstances should you enter a real, active wallet seed phrase into any online interface — even one that claims to be offline.</p>

    <p class="mt-4 fw-semibold">Our mission is simple: give users objective, transparent insight into mnemonic quality so they can make informed decisions about seed generation, backup strategy and overall wallet security — without compromising privacy.</p>

    <p class="italic-note mt-4">Strong cryptography starts with strong randomness. Use this estimator to verify that your foundation is as solid as it needs to be.</p>
  </div>
</section>

<section id="how-to-use" class="py-5" in:fade={{ delay: 400 }}>
  <div class="glass-card p-5">
    <h3 class="mb-4 fw-bold" style="color: var(--accent-red);">How It Works</h3>
    
    <p>The Mnemonic Strength Estimator is intentionally simple to use yet cryptographically rigorous. Everything is processed in your browser using standard JavaScript — no account, no upload, no connection to any server.</p>

    <h5 class="mt-4 fw-semibold">Step-by-step process</h5>
    <ol class="ms-3">
      <li class="mb-3"><strong>Enter your mnemonic phrase</strong><br>Type or paste the 12–24 words into the large text area. The field is case-insensitive; upper-case, lower-case or mixed-case words are normalized automatically. Extra spaces are ignored.</li>
      
      <li class="mb-3"><strong>Click “Calculate Strength”</strong><br>The tool immediately begins validation and analysis. No “submit” is sent anywhere — the button simply triggers local JavaScript functions.</li>
      
      <li class="mb-3"><strong>Validation phase</strong><br>First the phrase is split into words and checked against these rules:
        <ul class="mt-2">
          <li>Word count must be 12, 15, 18, 21 or 24 (multiples of 3)</li>
          <li>Every word must exist in the official 2048-word BIP-39 English list</li>
          <li>The internal checksum (derived from SHA-256 hashing the entropy portion) must match the last few bits encoded in the phrase</li>
        </ul>
        If any check fails you will see a clear red error message and scoring will not proceed.
      </li>
      
      <li class="mb-3"><strong>Entropy calculation</strong><br>If validation passes, the tool counts the entropy bits: 32 bits per three words after subtracting the checksum overhead (4 bits for 12 words, 8 bits for 24 words, etc.). This produces the raw entropy value displayed prominently (128, 160, 192, 224 or 256 bits).</li>
      
      <li class="mb-3"><strong>Pattern detection & penalty</strong><br>The estimator then scans for common predictability issues:
        <ul class="mt-2">
          <li>Repeating words or very low unique-word count</li>
          <li>Strict sequential order from the word list</li>
          <li>Alphabetical or reverse-alphabetical sorting</li>
        </ul>
        Each detected pattern applies a fixed penalty that lowers the final score from the theoretical maximum.
      </li>
      
      <li class="mb-3"><strong>Final score & category</strong><br>The adjusted score (0–100) is shown in a color-coded progress bar:
        <ul class="mt-2">
          <li>Green (Greater than 80) = Strong</li>
          <li>Yellow/Orange (50–80) = Moderate</li>
          <li>Red (Less than 50) = Weak</li>
        </ul>
        A short explanation accompanies the rating so you understand exactly why the score landed where it did.
      </li>
    </ol>

    <p class="mt-4"><strong>Important reminder</strong>: this tool is for <strong>educational and test-phrase evaluation only</strong>. Entering a real wallet recovery phrase — even into a supposedly offline tool — carries unnecessary risk. Always generate and verify seeds on trusted, offline hardware or air-gapped devices.</p>

    <p class="italic-note mt-4">Privacy guarantee: your phrase is never transmitted, logged, stored or analyzed by anyone except the JavaScript running on your own device — and only for the few milliseconds it takes to compute the result.</p>
  </div>
</section>

<section id="faq" class="py-5" in:fade={{ delay: 600 }}>
  <div class="glass-card p-5">
    <h3 class="mb-4 fw-bold" style="color: var(--accent-red);">Frequently Asked Questions</h3>

    <div class="accordion accordion-flush" id="faqAccordion">

      <div class="accordion-item border-0 glass-card mb-3">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed fw-semibold" type="button" data-bs-toggle="collapse" data-bs-target="#faq1">
            Is my mnemonic phrase sent to a server or logged anywhere?
          </button>
        </h2>
        <div id="faq1" class="accordion-collapse collapse">
          <div class="accordion-body">
            No — never. Every validation, checksum check, entropy calculation and pattern analysis happens <strong>exclusively in your browser</strong> using JavaScript. No phrase, no partial phrase, no hash of the phrase, and no usage metadata is ever transmitted to us or any third party. The tool is deliberately stateless and leaves no persistent trace after you close or refresh the page.
          </div>
        </div>
      </div>

      <div class="accordion-item border-0 glass-card mb-3">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed fw-semibold" type="button" data-bs-toggle="collapse" data-bs-target="#faq2">
            Can I safely enter my real wallet seed phrase?
          </button>
        </h2>
        <div id="faq2" class="accordion-collapse collapse">
          <div class="accordion-body">
            <strong>No — you should never do this.</strong> Even though the tool is fully client-side, any online interface carries inherent risks (clipboard hijacking, malicious browser extensions, compromised devices, future supply-chain attacks on CDNs, etc.). Use the estimator <strong>only with test phrases or dummy mnemonics</strong> created specifically for evaluation. Real seeds should only be generated and verified on air-gapped hardware or trusted offline software.
          </div>
        </div>
      </div>

      <div class="accordion-item border-0 glass-card mb-3">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed fw-semibold" type="button" data-bs-toggle="collapse" data-bs-target="#faq3">
            Why was my phrase marked “Invalid checksum”?
          </button>
        </h2>
        <div id="faq3" class="accordion-collapse collapse">
          <div class="accordion-body">
            The checksum is a small but critical integrity check built into every legitimate BIP-39 mnemonic. It fails when:
            <ul class="mt-2 mb-0">
              <li>One or more words were mistyped</li>
              <li>Words are in the wrong order</li>
              <li>There are missing or extra words</li>
              <li>The phrase was not generated according to the BIP-39 standard</li>
            </ul>
            <p class="mt-3 mb-0">Double-check your transcription carefully. A single letter difference is enough to break the checksum.</p>
          </div>
        </div>
      </div>

      <div class="accordion-item border-0 glass-card mb-3">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed fw-semibold" type="button" data-bs-toggle="collapse" data-bs-target="#faq4">
            What do the Weak / Moderate / Strong categories actually mean?
          </button>
        </h2>
        <div id="faq4" class="accordion-collapse collapse">
          <div class="accordion-body">
            <ul class="mb-0">
              <li><strong>Strong (Greater than 80)</strong> — excellent long-term resistance to brute-force and guessing attacks; suitable for high-value holdings</li>
              <li><strong>Moderate (50–80)</strong> — reasonable protection against casual threats but may become vulnerable in the future or against well-resourced attackers</li>
              <li><strong>Weak (Less than 50)</strong> — practically attackable today with consumer hardware or cloud resources; should not be used for real funds</li>
            </ul>
            <p class="mt-3 mb-0">The score includes penalties for detected patterns, so even a 24-word phrase can score poorly if it contains repetition or sequencing.</p>
          </div>
        </div>
      </div>

      <div class="accordion-item border-0 glass-card mb-3">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed fw-semibold" type="button" data-bs-toggle="collapse" data-bs-target="#faq5">
            Does the tool work offline after the first load?
          </button>
        </h2>
        <div id="faq5" class="accordion-collapse collapse">
          <div class="accordion-body">
            Yes — once the page and its assets (including the word list) are cached by your browser, the tool functions fully offline. You can even save the page as a single HTML file and open it later without internet (though some browsers may restrict certain features in file:// context).
          </div>
        </div>
      </div>

      <div class="accordion-item border-0 glass-card">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed fw-semibold" type="button" data-bs-toggle="collapse" data-bs-target="#faq6">
            Why does a 24-word phrase sometimes score lower than expected?
          </button>
        </h2>
        <div id="faq6" class="accordion-collapse collapse">
          <div class="accordion-body">
            Raw entropy for 24 words is 256 bits, but the final score is reduced when the tool detects predictable patterns (repeating words, alphabetical order, sequential indices, etc.). These patterns shrink the effective search space dramatically, so the estimator conservatively lowers the rating to reflect real-world attack feasibility.
          </div>
        </div>
      </div>

    </div>

    <p class="italic-note mt-5 text-center">Have more questions? Feel free to reach out — we’re here to help clarify anything about mnemonic security.</p>
  </div>
</section>