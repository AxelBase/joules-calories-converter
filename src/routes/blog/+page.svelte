<script lang="ts">
  import { base } from '$app/paths';
  import { fly } from 'svelte/transition';

  const posts = [
    { href: '/blog/posts/post1', title: 'Understanding Blockchain Reward Simulation', description: 'An introduction to how reward simulators model staking returns using mathematical compounding.' },
    { href: '/blog/posts/post2', title: 'The Math Behind Monthly Compounding', description: 'Deep dive into the formula used and how it accumulates over time.' },
    { href: '/blog/posts/post3', title: 'Why APY Matters in Staking', description: 'Explaining Annual Percentage Yield and its role in projecting long-term blockchain rewards.' },
    { href: '/blog/posts/post4', title: 'Interpreting Cumulative Reward Tables', description: 'How to read period-by-period reward growth and understand total returns over time.' },
    { href: '/blog/posts/post5', title: 'Limitations of Reward Projections', description: 'Key assumptions: constant APY, no fees, no slashing — and why real-world results may vary.' },
    { href: '/blog/posts/post6', title: 'Comparing Different Staking Durations', description: 'Analyzing short-term vs. long-term staking and the power of extended compounding periods.' },
    { href: '/blog/posts/post7', title: 'Using the Simulator for Planning', description: 'Practical tips on using this tool to estimate returns across various networks and strategies.' },
  ];
</script>

<svelte:head>
  <title>Blog | AxelBase Insights</title>
  <meta name="description" content="Technical insights on blockchain reward calculation and compounding mechanics." />
</svelte:head>

<div class="container py-5 mt-5">
  <header class="blog-header text-center mb-5" in:fly={{ y: -20, duration: 600 }}>
    <h1 class="display-4 fw-bold mb-3">Blockchain Reward Insights</h1>
    <p class="subtitle mx-auto">
      In-depth articles explaining the mechanics of staking rewards, 
      compounding calculations, and financial modeling.
    </p>
  </header>

  <div class="posts-grid">
    {#each posts as post, i}
      <div in:fly={{ y: 20, duration: 600, delay: i * 100 }}>
        <a href="{base}{post.href}" class="post-card text-decoration-none">
          <div class="card-body">
            <h2 class="post-title">{post.title}</h2>
            <p class="post-description">{post.description}</p>
            <div class="read-more">
              <span>Read Article</span>
              <span class="arrow">→</span>
            </div>
          </div>
        </a>
      </div>
    {/each}
  </div>
</div>

<style>
  .blog-header h1 {
    color: var(--pearl-blue);
  }

  .subtitle {
    font-size: 1.15rem;
    color: #6c757d;
    max-width: 750px;
    line-height: 1.6;
  }

  .posts-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
    gap: 2rem;
    padding-bottom: 5rem;
  }

  .post-card {
    display: block;
    position: relative;
    height: 100%;
    background: white;
    border-radius: 24px;
    border: 1px solid rgba(16, 44, 84, 0.05);
    box-shadow: 0 10px 30px rgba(16, 44, 84, 0.08);
    transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
    overflow: hidden;
  }

  .post-card:hover {
    transform: translateY(-10px) scale(1.02);
    box-shadow: 0 20px 40px rgba(16, 44, 84, 0.15);
    background: #fafbfc;
  }

  .card-body {
    padding: 2rem;
    display: flex;
    flex-direction: column;
    height: 100%;
  }

  .post-title {
    font-size: 1.35rem;
    color: var(--pearl-blue);
    margin-bottom: 1rem;
    font-weight: 700;
    line-height: 1.3;
  }

  .post-description {
    color: #555;
    font-size: 0.95rem;
    line-height: 1.6;
    margin-bottom: 2rem;
    flex-grow: 1;
  }

  .read-more {
    display: flex;
    align-items: center;
    gap: 8px;
    color: var(--pearl-blue);
    font-weight: 700;
    font-size: 0.9rem;
    /* FIXED LINE BELOW: Added text-transform: */
    text-transform: uppercase;
    letter-spacing: 0.5px;
  }

  .arrow {
    transition: transform 0.3s ease;
  }

  .post-card:hover .arrow {
    transform: translateX(5px);
  }

  .post-card::before {
    content: "";
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 5px;
    background: var(--pearl-blue);
    opacity: 0;
    transition: opacity 0.3s ease;
  }

  .post-card:hover::before {
    opacity: 1;
  }
</style>