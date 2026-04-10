<script lang="ts">
	import "../app.css";
	import { base } from '$app/paths';
	import { fly } from 'svelte/transition';

	const currentYear = new Date().getFullYear();
	let isDropdownOpen = false;

	function toggleDropdown() { isDropdownOpen = !isDropdownOpen; }
	function closeDropdown() { isDropdownOpen = false; }

	function clickOutside(node: HTMLElement) {
		const handleClick = (event: MouseEvent) => {
			if (node && !node.contains(event.target as Node)) {
				node.dispatchEvent(new CustomEvent('click_outside'));
			}
		};
		document.addEventListener('click', handleClick, true);
		return {
			destroy() { document.removeEventListener('click', handleClick, true); }
		};
	}
</script>

<header class="custom-navbar sticky-top shadow-sm">
	<nav class="container d-flex justify-content-between align-items-center py-2">
		<div class="d-flex align-items-center gap-4">
			<a href="{base}/" class="d-flex align-items-center text-decoration-none brand-group">
				<img src="{base}/AxelLab-Logo.ico" alt="Logo" class="logo-img me-3" style="height: 40px;" />
				<span class="brand-name fw-bold fs-3">AxelBase</span>
			</a>

			<div class="position-relative" use:clickOutside on:click_outside={closeDropdown}>
				<button 
					class="bmac-button d-flex align-items-center gap-2 text-white border-0 px-4 py-2 rounded-pill shadow-sm"
					on:click={toggleDropdown}
					aria-label="Support options"
				>
					<svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
						<path d="M2,21V19H20V21H2M20,8V5H4V8H20M20,10H4V13C4,14.38 4.5,15.63 5.31,16.58L11.64,19H12.36L18.69,16.58C19.5,15.63 20,14.38 20,13V10M16,2H8V4H16V2Z" />
					</svg>
					<span class="d-none d-sm-inline fw-semibold">Buy me a Coffee</span>
					<span class="d-sm-none fw-semibold">Coffee</span>
				</button>

				{#if isDropdownOpen}
					<div class="bmac-dropdown mt-2" transition:fly={{ y: -10, duration: 250 }}>
						<a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener" on:click={closeDropdown}>
							<span class="amount">$3</span> One Coffee
						</a>
						<a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener" on:click={closeDropdown}>
							<span class="amount">$5</span> Two Coffees
						</a>
						<a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener" on:click={closeDropdown}>
							<span class="amount">$10</span> Three Coffees
						</a>

						<a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener" on:click={closeDropdown} class="custom-amount">
							Custom Amount
						</a>

						<a
							href="bitcoin:bc1q3p0e6vt492m4w4fpz5m2cl4zcfuqqkgaj6myc9?label=AxelBase&message=Buy%20me%20a%20coffee"
							on:click={closeDropdown}
							class="custom-amount"
						>
							Buy via Crypto (Bitcoin)
						</a>
					</div>
				{/if}
			</div>
		</div>

		<ul class="d-none d-lg-flex align-items-center gap-5 m-0 list-unstyled">
			<li><a class="nav-link-custom" href="{base}/">Home</a></li>
			<li><a class="nav-link-custom" href="{base}/#about">About</a></li>
			<li><a class="nav-link-custom" href="{base}/#how-to-use">How to Use</a></li>
			<li><a class="nav-link-custom" href="{base}/#faq">FAQ</a></li>
			<li><a class="nav-link-custom" href="{base}/blog">Blog</a></li>
		</ul>
	</nav>
</header>

<main class="flex-grow-1 pb-5 mb-5">
	<slot />
</main>

<footer class="relative custom-footer py-4 border-top mt-5">
	<div class="container d-flex flex-column flex-md-row justify-content-between align-items-center small">
		<p class="m-0 text-white-50">© {currentYear} AxelBase Joules to Calories Converter</p>
		<div class="d-flex gap-4 mt-3 mt-md-0">
			<a href="{base}/privacy" class="footer-link">Privacy Policy</a>
			<a href="{base}/terms" class="footer-link">Terms & Conditions</a>
		</div>
	</div>
</footer>

<style>
	.custom-navbar {
		background: rgba(255, 255, 255, 0.9);
		backdrop-filter: blur(10px);
		border-bottom: 1px solid rgba(16, 44, 84, 0.1);
		z-index: 1050;
	}

	.logo-img {
		transition: transform 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
	}

	.brand-group:hover .logo-img {
		transform: rotate(15deg) scale(1.1);
	}

	.brand-name {
		color: var(--pearl-blue);
		font-family: 'Poppins', sans-serif;
	}

	.nav-link-custom {
		color: var(--pearl-blue);
		font-weight: 600;
		font-size: 1rem;
		text-decoration: none;
		transition: opacity 0.3s ease;
		position: relative;
	}

	.nav-link-custom:hover {
		opacity: 0.7;
	}

	.bmac-button {
		background: var(--pearl-blue);
		font-size: 0.95rem;
		transition: all 0.3s ease;
	}

	.bmac-button:hover {
		background: var(--pearl-blue-light);
		transform: translateY(-2px);
		box-shadow: 0 6px 20px rgba(16, 44, 84, 0.3) !important;
	}

	.bmac-dropdown {
		position: absolute;
		top: 100%;
		left: 50%;
		transform: translateX(-50%);
		width: 250px;
		background: white;
		border-radius: 16px;
		box-shadow: 0 12px 32px rgba(16, 44, 84, 0.15);
		overflow: hidden;
		border: 1px solid rgba(16, 44, 84, 0.1);
		z-index: 1000;
	}

	.bmac-dropdown a {
		display: flex;
		align-items: center;
		justify-content: space-between;
		padding: 12px 20px;
		color: #333;
		text-decoration: none;
		font-size: 0.98rem;
		transition: all 0.2s ease;
	}

	.bmac-dropdown a:hover {
		background: #f0f4f8;
		color: var(--pearl-blue);
		padding-left: 28px;
	}

	.bmac-dropdown .amount {
		font-weight: 700;
		color: #28a745;
		font-size: 1.1rem;
	}

	.bmac-dropdown .custom-amount {
		font-weight: 600;
		color: var(--pearl-blue);
		border-top: 1px solid #eee;
		justify-content: center !important;
	}

	.custom-footer {
		background: var(--pearl-blue);
		color: white;
		z-index: 1000;
	}

	.footer-link {
		color: rgba(255, 255, 255, 0.8);
		text-decoration: none;
		transition: color 0.3s ease;
	}

	.footer-link:hover {
		color: white;
	}
</style>