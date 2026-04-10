<script lang="ts">
	import { base } from '$app/paths';
</script>

<svelte:head>
	<title>Terms and Conditions | Joules to Calories Converter</title>
	<meta name="description" content="Terms and Conditions for using the Joules to Calories Converter – a free, accurate, client-side energy unit conversion tool." />
	<meta property="og:title" content="Terms and Conditions | Joules to Calories Converter" />
	<meta property="og:description" content="Terms and Conditions for using the Joules to Calories Converter – a free, accurate, client-side energy unit conversion tool." />
	<meta property="og:url" content="{base}/terms" />
	<meta property="og:type" content="article" />
	<meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
	<div class="breadcrumbs">
		<a href="{base}">Home</a>
		<span>/</span>
		<p>Terms and Conditions</p>
	</div>

	<article class="prose">
		<h1>Terms and Conditions</h1>

		<p class="post-meta">Effective Date: April 10, 2026</p>

		<h2>1. Introduction</h2>
		<p>These Terms and Conditions govern your access to and use of the <strong>Joules to Calories Converter</strong>, a free, stateless, client-side web utility. By using this tool, you agree to be bound by these terms. If you do not agree, please do not use the converter.</p>

		<h2>2. Description of Service</h2>
		<p>The Joules to Calories Converter is a simple online utility that provides <strong>live bidirectional conversion</strong> between joules and thermochemical calories using the exact factor of 4.184. All calculations occur in your browser with results displayed to five decimal places. The tool is provided <strong>free of charge</strong> and requires no account or registration.</p>

		<h2>3. Acceptable Use</h2>
		<p>You agree to use the converter only for lawful purposes and in accordance with these terms. You must not attempt to interfere with the proper functioning of the tool, introduce malicious code, or use it in any way that could damage its availability or performance for other users.</p>

		<h2>4. Accuracy and Limitations</h2>
		<p>While we strive for high accuracy using the exact conversion factor and full internal precision, the tool is provided <strong>as is</strong> without any warranties. Results are intended for informational and educational purposes. You are responsible for verifying critical calculations independently. We are not liable for any errors, omissions, or damages arising from the use of this converter.</p>

		<h2>5. Privacy and Data</h2>
		<p>As detailed in our <strong>Privacy Policy</strong>, this tool collects no personal data. All processing happens locally in your browser. By using the converter, you acknowledge and accept our no-data-collection approach.</p>

		<h2>6. Intellectual Property</h2>
		<p>The design, layout, and code of the converter are protected by copyright. You may use the tool freely for personal, educational, or professional purposes, but you may not copy, modify, distribute, or create derivative versions of the underlying application without permission.</p>

		<h2>7. Termination</h2>
		<p>We reserve the right to modify or discontinue the tool at any time without notice. We may also block access if we believe these terms have been violated.</p>

		<h2>8. Limitation of Liability</h2>
		<p>To the fullest extent permitted by law, we shall not be liable for any indirect, incidental, special, or consequential damages arising from your use of the converter. Our total liability shall not exceed the amount you paid to use the tool, which is zero.</p>

		<h2>9. Changes to Terms</h2>
		<p>We may update these Terms and Conditions from time to time. Continued use of the converter after changes are posted constitutes your acceptance of the new terms.</p>

		<h2>10. Governing Law</h2>
		<p>These terms are governed by the laws of the jurisdiction where the user resides, without regard to conflict of law principles.</p>

		<p class="italic-note">Thank you for using the <strong>Joules to Calories Converter</strong>. We hope it provides accurate and convenient energy unit conversions with complete respect for your privacy.</p>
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

	.prose .italic-note {
		font-style: italic;
		color: var(--text-secondary);
		text-align: center;
		margin-top: 3rem;
	}
</style>