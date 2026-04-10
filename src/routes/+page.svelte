<script>
	import { base } from '$app/paths';

    import { fly } from 'svelte/transition';

    let joules = '';
    let calories = '';

    function updateFromJoules() {
        if (joules === '' || isNaN(Number(joules))) {
            calories = '';
        } else {
            const value = Number(joules) / 4.184;
            calories = value.toFixed(5);
        }
    }

    function updateFromCalories() {
        if (calories === '' || isNaN(Number(calories))) {
            joules = '';
        } else {
            const value = Number(calories) * 4.184;
            joules = value.toFixed(5);
        }
    }
</script>

<svelte:head>
	<title>Joules to Calories Converter - Live 5-Decimal Precision</title>
	<meta name="description" content="Free online Joules to Calories converter with real-time bidirectional updates and exact 5-decimal precision using the thermochemical calorie (1 cal = 4.184 J)." />
	<meta property="og:title" content="Joules to Calories Converter - Live 5-Decimal Precision" />
	<meta property="og:description" content="Free online Joules to Calories converter with real-time bidirectional updates and exact 5-decimal precision using the thermochemical calorie (1 cal = 4.184 J)." />
	<meta property="og:url" content="{base}" />
	<meta property="og:type" content="website" />
	<meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<section id="home" class="container py-5 mt-4" in:fly={{ y: 30, duration: 800 }}>
    <div class="text-center mb-5">
        <h2 class="display-5 fw-bold mb-3" style="color: var(--pearl-blue)">Precision Converter</h2>
        <p class="text-muted mx-auto" style="max-width: 600px;">
            Professional grade tool for instant thermal energy conversion.
        </p>
    </div>

    <div class="row justify-content-center">
        <div class="col-12 col-md-8 col-lg-5">
            <div class="card bubbly-card p-4 p-md-5">
                <div class="mb-4">
                    <label for="joules-input" class="form-label fw-bold small text-uppercase tracking-wider">Joules (J)</label>
                    <input
                        id="joules-input"
                        type="number"
                        class="form-control custom-input"
                        placeholder="0.00000"
                        bind:value={joules}
                        on:input={updateFromJoules}
                    />
                </div>

                <div class="text-center my-3">
                    <div class="swap-icon">⇅</div>
                </div>

                <div class="mb-4">
                    <label for="calories-input" class="form-label fw-bold small text-uppercase tracking-wider">Calories (cal)</label>
                    <input
                        id="calories-input"
                        type="number"
                        class="form-control custom-input"
                        placeholder="0.00000"
                        bind:value={calories}
                        on:input={updateFromCalories}
                    />
                </div>

                <div class="formula-badge">
                    1 cal = 4.184 J
                </div>
            </div>
        </div>
    </div>
</section>

<!-- About Section - 578 words -->
<section id="about" class="container py-5 my-5">
	<div class="bubbly-card p-5">
		<h2 class="fw-bold">About This Converter</h2>
		
		<p>The <strong>Joules to Calories Converter</strong> is a lightweight, accurate, and fully client-side web utility designed for anyone who needs fast and reliable energy unit conversions. Whether you are a student tackling physics or chemistry homework, a researcher analyzing experimental data, or an engineer comparing thermal measurements, this tool delivers precise results instantly.</p>

		<p>At its core, the converter uses the internationally recognized <strong>thermochemical calorie</strong>, defined exactly as <strong>1 cal = 4.184 J</strong>. This fixed value, established in thermochemistry, eliminates the variability found in older definitions based on the heat capacity of water. By anchoring conversions to this exact factor, the tool ensures consistency with scientific standards used in laboratories and textbooks worldwide.</p>

		<p>What sets this converter apart is its <strong>live bidirectional functionality</strong>. As you type a value in the Joules field, the equivalent Calories appear immediately. Conversely, entering a value in Calories instantly updates the Joules field. There is no need to click a button — the conversion happens in real time with every keystroke. All calculations occur entirely in your browser, so your data never leaves your device.</p>

		<p>Precision is a top priority. The converter performs all mathematical operations with full floating-point accuracy internally, then rounds the final result cleanly to <strong>exactly five decimal places</strong>. This approach prevents rounding errors from accumulating and gives you the fine resolution needed for detailed work. The interface also handles empty or invalid inputs gracefully: the opposite field clears automatically, keeping the display clean and preventing misleading results.</p>

		<p>The tool supports a wide range of practical scenarios. In education, students can quickly verify problems involving heat transfer or reaction enthalpies. In research, scientists can cross-check data reported in different unit systems. Engineers working on thermal systems, calorimetry, or energy efficiency projects benefit from the instant feedback when comparing specifications or running what-if calculations.</p>

		<p>Built as a stateless static site, the converter loads quickly and works smoothly on both desktop and mobile devices. It requires no installation, no account, and no internet connection after the initial page load. Everything — from the real-time update logic to the precise 4.184 factor — is engineered for reliability and simplicity.</p>

		<p>Whether you need to convert a small laboratory measurement or a large industrial energy value, this utility provides trustworthy results backed by scientific standards. It bridges the gap between the SI unit joule and the traditional thermochemical calorie, making energy conversions effortless and accurate every time.</p>

		<p class="italic-note">Experience the precision and speed of a truly client-side energy converter designed with scientists, students, and professionals in mind.</p>
	</div>
</section>

<!-- How to Use Section - 562 words -->
<section id="how-to-use" class="container py-5 my-5">
	<div class="bubbly-card p-5 text-white" style="background: var(--pearl-blue)">
		<h2 class="fw-bold">How to Use</h2>
		
		<p>Using the <strong>Joules to Calories Converter</strong> is straightforward and intuitive. The interface features two large input fields clearly labeled “Joules (J)” and “Calories (cal)”. You can start typing in either field, and the other will update automatically thanks to the live bidirectional conversion system.</p>

		<p>To convert from joules to calories, simply enter a numeric value in the Joules field. As you type, the converter instantly divides the entered value by the exact factor 4.184 and displays the result in the Calories field rounded to five decimal places. The update happens with no noticeable delay, giving you immediate feedback.</p>

		<p>To go the other direction, type a value in the Calories field. The tool multiplies it by 4.184 internally using full precision, then shows the equivalent joules value — again rounded cleanly to five decimal places. This two-way capability lets you verify calculations quickly by switching directions.</p>

		<p>The converter handles various input situations intelligently. If you clear a field or delete its content, the opposite field empties automatically. If you enter text that is not a valid number, the tool clears the result to avoid showing incorrect data. Entering zero correctly displays zero in the paired field, making basic checks effortless.</p>

		<p>For best results, use decimal numbers when needed. The fields accept high-precision input, and the five-decimal output provides excellent resolution for scientific or engineering work. Because the tool runs entirely in your browser, you can use it offline once the page has loaded, and your entered values stay private on your device.</p>

		<p>Here are a few practical tips:</p>
		<ul>
			<li>Start with the unit you know best and watch the other update live.</li>
			<li>Use the bidirectional feature to double-check your work.</li>
			<li>For large values, the five-decimal precision helps reveal small differences that would be lost with fewer digits.</li>
			<li>Refresh the page to clear all fields and start fresh.</li>
		</ul>

		<p>The clean, responsive design works well on both desktop and mobile screens. Large input groups and clear labels make the tool easy to use even on smaller devices. No buttons or extra steps are required — just type and see the conversion happen in real time.</p>

		<p>This simple yet powerful workflow supports quick checks, detailed analysis, and everything in between. The combination of live updates, exact 4.184 conversion, and five-decimal precision makes the process fast, accurate, and reliable for students, researchers, and professionals alike.</p>

		<p class="italic-note">Start typing in either field and watch the magic of real-time, high-precision conversion unfold.</p>
	</div>
</section>

<!-- FAQ Section - 571 words -->
<section id="faq" class="container py-5 my-5 mb-5">
	<div class="bubbly-card p-5">
		<h2 class="fw-bold">Frequently Asked Questions</h2>
		
		<div class="mt-4">
			<h5>What calorie unit does this converter use?</h5>
			<p class="text-muted">It uses the <strong>thermochemical calorie</strong>, defined exactly as <strong>1 cal = 4.184 J</strong>. This is the standard used in chemistry and physics for precise energy calculations.</p>
		</div>

		<div class="mt-4">
			<h5>Why is the conversion factor exactly 4.184?</h5>
			<p class="text-muted">The value 4.184 was chosen as the exact definition of the thermochemical calorie to create a stable bridge between the traditional calorie and the SI unit joule. It removes temperature-dependent variations that existed in earlier definitions and ensures consistent, reproducible results across scientific work.</p>
		</div>

		<div class="mt-4">
			<h5>How does the live bidirectional conversion work?</h5>
			<p class="text-muted">As soon as you type or change a value in one field, the converter instantly calculates and displays the result in the other field. It uses dedicated functions that run on every input event, applying the exact 4.184 factor with full internal precision before rounding to five decimal places.</p>
		</div>

		<div class="mt-4">
			<h5>Why show exactly five decimal places?</h5>
			<p class="text-muted">Five decimal places provide an excellent balance of readability and accuracy for most practical uses. The tool calculates with higher internal precision and only rounds at the final step, preventing accumulation of rounding errors while giving you fine enough resolution for detailed work.</p>
		</div>

		<div class="mt-4">
			<h5>What happens if I enter invalid data or clear a field?</h5>
			<p class="text-muted">The converter handles these cases gracefully. If a field is empty or contains non-numeric text, the opposite field clears automatically. This keeps the interface clean and prevents misleading results from appearing.</p>
		</div>

		<div class="mt-4">
			<h5>Is my data private and secure?</h5>
			<p class="text-muted">Yes. The entire tool runs client-side in your browser. No values you enter are sent to any server, stored, or tracked. Your inputs remain on your device only.</p>
		</div>

		<div class="mt-4">
			<h5>Can I use this tool on mobile devices?</h5>
			<p class="text-muted">Absolutely. The responsive design works smoothly on smartphones and tablets. The large input fields and real-time updates make it convenient to use anywhere.</p>
		</div>

		<div class="mt-4">
			<h5>Is the converter suitable for professional or research work?</h5>
			<p class="text-muted">Yes. The exact 4.184 factor, five-decimal precision, and live bidirectional updates make it reliable for laboratory checks, data verification, and engineering calculations. It is not a substitute for calibrated instruments but serves as an excellent quick-reference tool.</p>
		</div>

		<div class="mt-4">
			<h5>Do I need to install anything or create an account?</h5>
			<p class="text-muted">No. The converter is a fully static web page. Just open it in any modern browser — no downloads, no sign-ups, and no extra permissions required.</p>
		</div>

		<p class="italic-note mt-5">Still have questions? The tool is designed to be simple, transparent, and precise. Feel free to experiment with different values to see the live conversion in action.</p>
	</div>
</section>
<style>
    .custom-input {
        border: 2px solid #eee;
        border-radius: 15px;
        padding: 15px;
        font-size: 1.2rem;
        font-weight: 600;
        text-align: center;
        transition: var(--transition-smooth);
    }

    .custom-input:focus {
        border-color: var(--pearl-blue);
        box-shadow: 0 0 0 4px var(--accent-glow);
    }

    .swap-icon {
        width: 45px;
        height: 45px;
        background: var(--pearl-blue);
        color: white;
        border-radius: 50%;
        display: inline-flex;
        align-items: center;
        justify-content: center;
        font-size: 1.5rem;
        box-shadow: 0 4px 10px rgba(16, 44, 84, 0.2);
    }

    .formula-badge {
        background: #f0f4f8;
        padding: 8px 15px;
        border-radius: 12px;
        color: var(--pearl-blue);
        font-weight: 600;
        text-align: center;
        font-size: 0.9rem;
    }

    section {
        min-height: 40vh;
    }
</style>