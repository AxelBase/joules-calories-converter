<script lang="ts">
	import { base } from '$app/paths';
</script>

<svelte:head>
	<title>Privacy Policy | Joules to Calories Converter</title>
	<meta name="description" content="This Joules to Calories Converter is a fully client-side tool that collects no personal data and processes everything in your browser." />
	<meta property="og:title" content="Privacy Policy | Joules to Calories Converter" />
	<meta property="og:description" content="This Joules to Calories Converter is a fully client-side tool that collects no personal data and processes everything in your browser." />
	<meta property="og:url" content="{base}/privacy" />
	<meta property="og:type" content="article" />
	<meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
	<div class="breadcrumbs">
		<a href="{base}">Home</a>
		<span>/</span>
		<p>Privacy Policy</p>
	</div>

	<article class="prose">
		<h1>Privacy Policy</h1>

		<p class="post-meta">Effective Date: April 10, 2026</p>

		<h2>1. Introduction</h2>
		<p>Welcome to the <strong>Joules to Calories Converter</strong>, a simple, accurate, and fully client-side web utility. This Privacy Policy explains our practices regarding any information related to your use of the tool. We are committed to protecting your privacy and operate on a strict <strong>no-data-collection principle</strong>. Because the entire application runs locally in your browser, <strong>we do not collect, store, transmit, or process any personal data</strong>.</p>

		<h2>2. Information We Do Not Collect</h2>
		<p>The converter performs all calculations directly on your device. We do not collect:</p>
		<ul>
			<li><strong>Personal Identifiable Information</strong> such as names, email addresses, or any other details that could identify you.</li>
			<li><strong>Usage or Technical Data</strong> including IP addresses, browser type, device information, or location.</li>
			<li><strong>Input Data</strong> — any joules or calories values you enter are processed temporarily in your browser and never sent to any server.</li>
			<li><strong>Analytics or Tracking Data</strong> — we use no analytics tools, cookies, pixels, or tracking technologies of any kind.</li>
		</ul>
		<p>All operations are <strong>stateless and client-side only</strong>. Your inputs remain on your device and are cleared when you close or refresh the page.</p>

		<h2>3. How the Tool Works</h2>
		<p>When you type a value in either the joules or calories field, the conversion happens instantly using JavaScript running in your browser. The exact factor of 4.184 is applied with full internal precision before rounding to five decimal places. No data leaves your device at any point. Features such as real-time updates and bidirectional conversion occur entirely locally.</p>

		<h2>4. Third-Party Services and CDNs</h2>
		<p>The site may load Bootstrap styles via a public CDN for better performance. These CDNs do not collect personal information from our tool’s functionality. We do not integrate any advertising, analytics, or data-collection services. Any interaction with external resources is limited to static asset loading required for the interface.</p>

		<h2>5. Cookies and Local Storage</h2>
		<p>This tool <strong>does not use cookies</strong> or any form of persistent tracking. The browser may temporarily hold your current input values during the session for normal operation, but these are not saved and are discarded when you leave the page.</p>

		<h2>6. Data Security</h2>
		<p>Since we collect no data, there is no risk of data breach from our side. We recommend that you use a secure and up-to-date browser. Any security of the values you enter depends entirely on your own device and browsing practices.</p>

		<h2>7. Children’s Privacy</h2>
		<p>The converter is suitable for general audiences including students and is not directed at children under 13. We do not knowingly process data from children.</p>

		<h2>8. International Users</h2>
		<p>Because no personal data is collected, the tool is compliant by design with major privacy regulations including GDPR, CCPA, and similar laws worldwide.</p>

		<h2>9. Changes to This Policy</h2>
		<p>We may update this Privacy Policy occasionally. Any changes will be posted here with a new effective date. Continued use of the tool after changes constitutes acceptance of the updated policy.</p>

		<h2>10. Contact Us</h2>
		<p>If you have questions about this Privacy Policy, please reach out via the contact information available on the site.</p>

		<p class="italic-note">This Privacy Policy highlights our strong commitment to <strong>user privacy</strong> and <strong>zero data collection</strong>. By using the Joules to Calories Converter, you agree to the practices described here.</p>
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
		color: var(--accent-secondary);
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
		border-bottom: 1px solid var(--border-color);
		padding-bottom: 1rem;
	}

	.prose h1, .prose h2 {
		color: var(--accent-secondary);
	}

	.prose h1 {
		font-size: 2.5rem;
		margin-bottom: 0.5rem;
	}

	.prose h2 {
		margin-top: 2.5rem;
		border-bottom: 1px solid var(--secondary-bg);
		padding-bottom: 0.5rem;
	}

	.prose p {
		color: var(--text-primary);
	}

	.prose ul {
		padding-left: 1.5rem;
		color: var(--text-primary);
	}

	.prose ul li {
		padding-left: 0.5rem;
		margin-bottom: 0.5rem;
	}

	.prose .italic-note {
		font-style: italic;
		color: var(--text-secondary);
		text-align: center;
		margin-top: 3rem;
	}
</style>