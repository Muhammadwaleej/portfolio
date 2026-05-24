**<!DOCTYPE html>**

**<html lang="en">**

**<head>**

&#x20;   **<meta charset="UTF-8">**

&#x20;   **<meta name="viewport" content="width=device-width, initial-scale=1.0">**

&#x20;   **<title>Dr Pepper Digital Strategy Blueprint</title>**

&#x20;   **<script src="https://cdn.tailwindcss.com"></script>**

&#x20;   **<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>**

&#x20;   **<style>**

&#x20;       **@import url('https://fonts.googleapis.com/css2?family=Gothic+A1:wght@400;700;900\&family=Inter:wght@300;400;600\&display=swap');**

&#x20;       

&#x20;       **:root {**

&#x20;           **--pepper-burgundy: #711F2E;**

&#x20;           **--pepper-crimson: #9A1B2F;**

&#x20;           **--pepper-cream: #FDFBF7;**

&#x20;           **--pepper-charcoal: #1A1112;**

&#x20;           **--pepper-gold: #D4AF37;**

&#x20;       **}**



&#x20;       **body {**

&#x20;           **font-family: 'Inter', sans-serif;**

&#x20;           **background-color: var(--pepper-cream);**

&#x20;           **color: var(--pepper-charcoal);**

&#x20;       **}**



&#x20;       **.heading-font {**

&#x20;           **font-family: 'Gothic A1', sans-serif;**

&#x20;       **}**



&#x20;       **.chart-container {**

&#x20;           **position: relative;**

&#x20;           **width: 100%;**

&#x20;           **max-width: 700px;**

&#x20;           **margin-left: auto;**

&#x20;           **margin-right: auto;**

&#x20;           **height: 350px;**

&#x20;           **max-height: 400px;**

&#x20;       **}**



&#x20;       **.nav-link {**

&#x20;           **transition: all 0.3s ease;**

&#x20;           **border-bottom: 2px solid transparent;**

&#x20;       **}**



&#x20;       **.nav-link:hover, .nav-link.active {**

&#x20;           **color: var(--pepper-burgundy);**

&#x20;           **border-bottom: 2px solid var(--pepper-burgundy);**

&#x20;       **}**



&#x20;       **.card-interaction {**

&#x20;           **transition: transform 0.2s ease, box-shadow 0.2s ease;**

&#x20;       **}**



&#x20;       **.card-interaction:hover {**

&#x20;           **transform: translateY(-4px);**

&#x20;           **box-shadow: 0 10px 25px -5px rgba(113, 31, 46, 0.1);**

&#x20;       **}**



&#x20;       **.step-active {**

&#x20;           **background-color: var(--pepper-burgundy);**

&#x20;           **color: white;**

&#x20;       **}**



&#x20;       **/\* Custom scrollbar \*/**

&#x20;       **::-webkit-scrollbar {**

&#x20;           **width: 8px;**

&#x20;       **}**

&#x20;       **::-webkit-scrollbar-track {**

&#x20;           **background: var(--pepper-cream);**

&#x20;       **}**

&#x20;       **::-webkit-scrollbar-thumb {**

&#x20;           **background: var(--pepper-burgundy);**

&#x20;           **border-radius: 4px;**

&#x20;       **}**

&#x20;   **</style>**

**</head>**

**<body class="antialiased">**

&#x20;   **<!-- Chosen Palette: Pepper Heritage (Burgundy, Cream, Crimson, Gold) -->**

&#x20;   

&#x20;   **<!-- Application Structure Plan:** 

&#x20;        **The SPA is structured as a strategic dashboard rather than a linear report.** 

&#x20;        **1. 'Executive Summary' (Hero): Immediate context of the conversion goal.**

&#x20;        **2. 'Brand \& Audience': Interactive visualization of brand pillars and persona needs.**

&#x20;        **3. 'Interactive Wireframe': A logical walk-through of the conversion funnel elements.**

&#x20;        **4. 'Technical Architecture': Visualizing the headless stack and performance goals.**

&#x20;        **5. 'Growth Engine': Roadmap and A/B testing interactive matrices.**

&#x20;        **This layout prioritizes high-level strategic decision-making by grouping technical specs separately from creative direction.**

&#x20;   **-->**



&#x20;   **<!-- Visualization \& Content Choices:** 

&#x20;        **1. Radar Chart (Chart.js): Visualizes Brand Pillar balance (Heritage vs Innovation).**

&#x20;        **2. Funnel Visual (Custom CSS/HTML): Shows the CRO traffic flow described in the blueprint.**

&#x20;        **3. Performance Metrics (Bar Chart): Visualizes Core Web Vitals targets.**

&#x20;        **4. Flavor Matchmaker Demo (JS Logic): A micro-interaction simulating the 'What's Your 23?' quiz.**

&#x20;        **5. Roadmap Timeline (HTML/CSS): Vertical interactive progression.**

&#x20;        **CONFIRMATION: NO SVG graphics used. NO Mermaid JS used.**

&#x20;   **-->**



&#x20;   **<nav class="fixed top-0 w-full bg-\[#FDFBF7]/90 backdrop-blur-md z-50 border-b border-gray-200">**

&#x20;       **<div class="max-w-7xl mx-auto px-4 h-20 flex items-center justify-between">**

&#x20;           **<div class="flex items-center space-x-2">**

&#x20;               **<div class="w-10 h-10 rounded-full bg-\[#711F2E] flex items-center justify-center text-\[#FDFBF7] font-black italic">DP</div>**

&#x20;               **<span class="heading-font font-black text-xl uppercase tracking-tighter text-\[#711F2E]">Blueprint</span>**

&#x20;           **</div>**

&#x20;           **<div class="hidden md:flex space-x-8 text-sm font-semibold uppercase tracking-widest text-gray-500">**

&#x20;               **<a href="#strategy" class="nav-link py-2">Strategy</a>**

&#x20;               **<a href="#experience" class="nav-link py-2">Experience</a>**

&#x20;               **<a href="#ai-hub" class="nav-link py-2 text-\[#9A1B2F] font-bold">AI Innovation</a>**

&#x20;               **<a href="#technology" class="nav-link py-2">Tech Stack</a>**

&#x20;               **<a href="#growth" class="nav-link py-2">Growth</a>**

&#x20;           **</div>**

&#x20;           **<button class="bg-\[#711F2E] text-white px-6 py-2 rounded-full font-bold text-sm hover:bg-\[#9A1B2F] transition-colors">**

&#x20;               **DOWNLOAD PDF**

&#x20;           **</button>**

&#x20;       **</div>**

&#x20;   **</nav>**



&#x20;   **<main class="pt-24 pb-12">**

&#x20;       **<!-- Hero Section -->**

&#x20;       **<section class="max-w-7xl mx-auto px-4 py-16 text-center">**

&#x20;           **<span class="text-\[#D4AF37] font-bold tracking-\[0.3em] uppercase text-sm block mb-4">Digital Product Strategy</span>**

&#x20;           **<h1 class="heading-font text-5xl md:text-7xl font-black text-\[#711F2E] mb-6 leading-none">THE ONE YOU <br><span class="text-\[#9A1B2F]">DESERVE.</span></h1>**

&#x20;           **<p class="max-w-2xl mx-auto text-lg text-gray-600 leading-relaxed">**

&#x20;               **A high-velocity conversion framework designed to unite the "Pepper Perks" loyalty program with physical and digital purchase points through playful non-conformity.**

&#x20;           **</p>**

&#x20;       **</section>**



&#x20;       **<!-- Strategy \& Brand Section -->**

&#x20;       **<section id="strategy" class="max-w-7xl mx-auto px-4 py-16 border-t border-gray-100">**

&#x20;           **<div class="grid md:grid-cols-2 gap-12 items-center">**

&#x20;               **<div>**

&#x20;                   **<h2 class="heading-font text-3xl font-black text-\[#711F2E] mb-4">Brand Strategy \& Pillars</h2>**

&#x20;                   **<p class="text-gray-600 mb-8 italic">**

&#x20;                       **This section defines the core identity of the digital experience. We shift Dr Pepper from a commodity beverage to a cultural ritual through three primary pillars.**

&#x20;                   **</p>**

&#x20;                   **<div class="space-y-6">**

&#x20;                       **<div class="bg-white p-6 rounded-2xl shadow-sm border border-gray-100 card-interaction">**

&#x20;                           **<h3 class="font-bold text-\[#711F2E] text-lg mb-2">Flavor Heritage</h3>**

&#x20;                           **<p class="text-sm text-gray-500">Celebrating the proprietary blend of 23 flavors. Not a cola, not a root beer—uniquely Dr Pepper.</p>**

&#x20;                       **</div>**

&#x20;                       **<div class="bg-white p-6 rounded-2xl shadow-sm border border-gray-100 card-interaction">**

&#x20;                           **<h3 class="font-bold text-\[#711F2E] text-lg mb-2">Playful Non-Conformity</h3>**

&#x20;                           **<p class="text-sm text-gray-500">Embracing the quirky, bold personality that appeals to Gen Z individualists and pop-culture fans.</p>**

&#x20;                       **</div>**

&#x20;                   **</div>**

&#x20;               **</div>**

&#x20;               **<div class="bg-white p-8 rounded-3xl shadow-xl">**

&#x20;                   **<h4 class="text-center font-bold uppercase tracking-widest text-xs text-gray-400 mb-6">Strategic Alignment Matrix</h4>**

&#x20;                   **<div class="chart-container">**

&#x20;                       **<canvas id="pillarChart"></canvas>**

&#x20;                   **</div>**

&#x20;               **</div>**

&#x20;           **</div>**

&#x20;       **</section>**



&#x20;       **<!-- Conversational Wireframe Logic -->**

&#x20;       **<section id="experience" class="bg-\[#711F2E] text-white py-20 my-16 overflow-hidden">**

&#x20;           **<div class="max-w-7xl mx-auto px-4">**

&#x20;               **<div class="mb-12">**

&#x20;                   **<h2 class="heading-font text-4xl font-black mb-4">Conversion Architecture</h2>**

&#x20;                   **<p class="text-gray-300 max-w-xl">**

&#x20;                       **Our homepage is not a brochure; it is a funnel. Each component is engineered to drive users toward a store locator or loyalty sign-up.**

&#x20;                   **</p>**

&#x20;               **</div>**



&#x20;               **<div class="grid lg:grid-cols-3 gap-8">**

&#x20;                   **<div class="p-8 border border-white/20 rounded-2xl bg-white/5">**

&#x20;                       **<div class="text-\[#D4AF37] font-black text-3xl mb-4">01</div>**

&#x20;                       **<h3 class="heading-font text-xl font-bold mb-3">Hero Engagement</h3>**

&#x20;                       **<p class="text-sm text-gray-300 mb-6">Interactive 3D can rotation (WebGL) providing immediate sensory satisfaction. Geotargeted retail CTAs based on IP data.</p>**

&#x20;                       **<div class="h-2 w-full bg-white/10 rounded-full overflow-hidden">**

&#x20;                           **<div class="h-full bg-\[#D4AF37]" style="width: 85%"></div>**

&#x20;                       **</div>**

&#x20;                       **<span class="text-\[10px] uppercase font-bold mt-2 block tracking-widest">Conversion Weight: High</span>**

&#x20;                   **</div>**

&#x20;                   **<div class="p-8 border border-white/20 rounded-2xl bg-white/5">**

&#x20;                       **<div class="text-\[#D4AF37] font-black text-3xl mb-4">02</div>**

&#x20;                       **<h3 class="heading-font text-xl font-bold mb-3">Social Validation</h3>**

&#x20;                       **<p class="text-sm text-gray-300 mb-6">Live UGC Hub using the TikTok #DrPepperDirtySoda hashtag. Direct "Tap to shop ingredients" API integration.</p>**

&#x20;                       **<div class="h-2 w-full bg-white/10 rounded-full overflow-hidden">**

&#x20;                           **<div class="h-full bg-\[#D4AF37]" style="width: 60%"></div>**

&#x20;                       **</div>**

&#x20;                       **<span class="text-\[10px] uppercase font-bold mt-2 block tracking-widest">Viral Weight: Medium</span>**

&#x20;                   **</div>**

&#x20;                   **<div class="p-8 border border-white/20 rounded-2xl bg-white/5">**

&#x20;                       **<div class="text-\[#D4AF37] font-black text-3xl mb-4">03</div>**

&#x20;                       **<h3 class="heading-font text-xl font-bold mb-3">Gamified Quiz</h3>**

&#x20;                       **<p class="text-sm text-gray-300 mb-6">The "What's Your 23?" matchmaking tool. Captures user preferences and email leads in exchange for rewards.</p>**

&#x20;                       **<div class="h-2 w-full bg-white/10 rounded-full overflow-hidden">**

&#x20;                           **<div class="h-full bg-\[#D4AF37]" style="width: 95%"></div>**

&#x20;                       **</div>**

&#x20;                       **<span class="text-\[10px] uppercase font-bold mt-2 block tracking-widest">Engagement Weight: Critical</span>**

&#x20;                   **</div>**

&#x20;               **</div>**

&#x20;           **</div>**

&#x20;       **</section>**



&#x20;       **<!-- Interactive Feature Demo -->**

&#x20;       **<section class="max-w-7xl mx-auto px-4 py-16">**

&#x20;           **<div class="grid md:grid-cols-2 gap-16 items-center">**

&#x20;               **<div class="order-2 md:order-1">**

&#x20;                   **<div id="quiz-container" class="bg-white p-10 rounded-\[40px] shadow-2xl border border-gray-100 min-h-\[400px] flex flex-col justify-center">**

&#x20;                       **<div id="quiz-content">**

&#x20;                           **<h3 class="heading-font text-2xl font-black text-\[#711F2E] mb-6">Find Your Flavor Persona</h3>**

&#x20;                           **<p id="quiz-text" class="text-gray-500 mb-8">Ready to discover your unique Dr Pepper mix? Let's start with your vibe.</p>**

&#x20;                           **<div id="quiz-options" class="grid grid-cols-1 gap-4">**

&#x20;                               **<button onclick="nextQuizStep(1)" class="w-full text-left p-4 rounded-xl border border-gray-200 hover:border-\[#711F2E] hover:bg-\[#FDFBF7] transition-all font-semibold text-gray-700">The Bold Risk-Taker</button>**

&#x20;                               **<button onclick="nextQuizStep(1)" class="w-full text-left p-4 rounded-xl border border-gray-200 hover:border-\[#711F2E] hover:bg-\[#FDFBF7] transition-all font-semibold text-gray-700">The Classic Sophisticate</button>**

&#x20;                               **<button onclick="nextQuizStep(1)" class="w-full text-left p-4 rounded-xl border border-gray-200 hover:border-\[#711F2E] hover:bg-\[#FDFBF7] transition-all font-semibold text-gray-700">The Sweet Explorer</button>**

&#x20;                           **</div>**

&#x20;                       **</div>**

&#x20;                   **</div>**

&#x20;               **</div>**

&#x20;               **<div class="order-1 md:order-2">**

&#x20;                   **<h2 class="heading-font text-3xl font-black text-\[#711F2E] mb-4">Interactive Engagement</h2>**

&#x20;                   **<p class="text-gray-600 mb-6 leading-relaxed">**

&#x20;                       **The <strong>"What's Your 23?"</strong> quiz serves as our primary lead magnet. By gamifying the flavor selection process, we reduce choice paralysis and create a data-rich profile for each customer.**

&#x20;                   **</p>**

&#x20;                   **<ul class="space-y-4">**

&#x20;                       **<li class="flex items-start space-x-3">**

&#x20;                           **<span class="mt-1 w-5 h-5 rounded-full bg-\[#D4AF37] flex items-center justify-center text-\[10px] text-white">✓</span>**

&#x20;                           **<span class="text-sm text-gray-700"><strong>Data Collection:</strong> Maps flavor notes to user demographics.</span>**

&#x20;                       **</li>**

&#x20;                       **<li class="flex items-start space-x-3">**

&#x20;                           **<span class="mt-1 w-5 h-5 rounded-full bg-\[#D4AF37] flex items-center justify-center text-\[10px] text-white">✓</span>**

&#x20;                           **<span class="text-sm text-gray-700"><strong>Social Loop:</strong> Personalized results encourage TikTok/IG sharing.</span>**

&#x20;                       **</li>**

&#x20;                       **<li class="flex items-start space-x-3">**

&#x20;                           **<span class="mt-1 w-5 h-5 rounded-full bg-\[#D4AF37] flex items-center justify-center text-\[10px] text-white">✓</span>**

&#x20;                           **<span class="text-sm text-gray-700"><strong>Direct Conversion:</strong> Final step links to local inventory for that specific flavor.</span>**

&#x20;                       **</li>**

&#x20;                   **</ul>**

&#x20;               **</div>**

&#x20;           **</div>**

&#x20;       **</section>**



&#x20;       **<!-- Gemini AI Innovation Hub Section -->**

&#x20;       **<section id="ai-hub" class="max-w-7xl mx-auto px-4 py-20 border-t border-gray-100">**

&#x20;           **<div class="text-center mb-12">**

&#x20;               **<span class="text-\[#D4AF37] font-bold tracking-\[0.2em] uppercase text-xs block mb-3">Live Digital sandbox</span>**

&#x20;               **<h2 class="heading-font text-4xl font-black text-\[#711F2E] mb-4">Gemini AI Innovation Lab</h2>**

&#x20;               **<p class="text-gray-500 max-w-2xl mx-auto">**

&#x20;                   **Experiment with live AI capabilities powering our digital strategy. Generate custom flavor concepts, visualize can designs with Imagen, and run our automated ad copy engine.**

&#x20;               **</p>**

&#x20;           **</div>**



&#x20;           **<!-- AI Sandbox Tabs -->**

&#x20;           **<div class="bg-white rounded-3xl shadow-xl border border-gray-100 overflow-hidden max-w-5xl mx-auto">**

&#x20;               **<div class="flex border-b border-gray-100 bg-gray-50/50">**

&#x20;                   **<button onclick="switchAITab('flavor-lab')" id="tab-flavor-lab" class="flex-1 py-5 px-6 font-bold text-sm tracking-wide uppercase transition-colors text-center border-b-2 border-\[#711F2E] text-\[#711F2E]">**

&#x20;                       **🥤 AI Flavor Fusion Lab \& Visualizer**

&#x20;                   **</button>**

&#x20;                   **<button onclick="switchAITab('copy-suite')" id="tab-copy-suite" class="flex-1 py-5 px-6 font-bold text-sm tracking-wide uppercase transition-colors text-center border-b-2 border-transparent text-gray-400 hover:text-\[#711F2E]">**

&#x20;                       **✍️ AI Ad Copywriter Engine**

&#x20;                   **</button>**

&#x20;               **</div>**



&#x20;               **<!-- Tab content 1: AI Flavor Fusion Lab -->**

&#x20;               **<div id="ai-tab-content-flavor-lab" class="p-8 md:p-12 space-y-8">**

&#x20;                   **<div class="bg-\[#FDFBF7] border border-\[#711F2E]/10 rounded-2xl p-6 text-sm text-\[#711F2E] flex items-start space-x-3">**

&#x20;                       **<span class="text-lg">💡</span>**

&#x20;                       **<p>**

&#x20;                           **<strong>How it works:</strong> Type your target concept vibe (e.g. <em>"Cyberpunk Energy Drink"</em> or <em>"Cozy Cinnamon Campfire"</em>). Gemini generates a custom ingredient formula + ad pitch. Then, \*\*Imagen 4.0\*\* automatically visualizes a high-fidelity can design mockup in real-time!**

&#x20;                       **</p>**

&#x20;                   **</div>**



&#x20;                   **<div class="grid md:grid-cols-5 gap-8">**

&#x20;                       **<div class="md:col-span-2 space-y-6">**

&#x20;                           **<div>**

&#x20;                               **<label class="block text-xs font-bold uppercase tracking-wider text-gray-400 mb-2">Vibe / Concept Prompt</label>**

&#x20;                               **<input id="ai-flavor-vibe" type="text" placeholder="e.g. Tropical Neon Sunset, Midnight gamer elixir..."** 

&#x20;                                      **class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:border-\[#711F2E] focus:outline-none font-semibold text-gray-700">**

&#x20;                           **</div>**



&#x20;                           **<div>**

&#x20;                               **<label class="block text-xs font-bold uppercase tracking-wider text-gray-400 mb-2">Core Modifier Theme</label>**

&#x20;                               **<select id="ai-flavor-modifier" class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:border-\[#711F2E] focus:outline-none font-semibold text-gray-700">**

&#x20;                                   **<option value="Hyper playful and energetic">Playful Non-Conformity (Gen Z)</option>**

&#x20;                                   **<option value="Deep heritage, premium soda fountain classic">Vintage \& Heritage (Nostalgic)</option>**

&#x20;                                   **<option value="Sleek, futuristic, high-tech carbonation">Cyberpunk \& Esports (Gamers)</option>**

&#x20;                                   **<option value="Sweet, rich, experimental fusion">Exotic Culinary \& Dessert Fusion</option>**

&#x20;                               **</select>**

&#x20;                           **</div>**



&#x20;                           **<button onclick="generateCustomFlavor()" id="btn-generate-flavor" class="w-full bg-\[#711F2E] hover:bg-\[#9A1B2F] text-white py-4 rounded-xl font-bold uppercase tracking-widest text-sm shadow-lg transition-colors flex items-center justify-center space-x-2">**

&#x20;                               **<span>🚀 FUSE \& VISUALIZE</span>**

&#x20;                           **</button>**



&#x20;                           **<div id="flavor-error" class="hidden text-xs text-red-600 font-semibold bg-red-50 p-4 rounded-xl border border-red-100"></div>**

&#x20;                       **</div>**



&#x20;                       **<!-- Result display area -->**

&#x20;                       **<div class="md:col-span-3 bg-gray-50 rounded-2xl p-6 border border-gray-200 min-h-\[350px] flex flex-col justify-between">**

&#x20;                           **<div id="flavor-loading" class="hidden flex-1 flex-col items-center justify-center py-12 text-center space-y-4">**

&#x20;                               **<div class="w-12 h-12 border-4 border-\[#711F2E] border-t-transparent rounded-full animate-spin"></div>**

&#x20;                               **<p class="text-sm font-semibold text-gray-500 animate-pulse" id="flavor-loading-text">Gemini is mixing the 23 secret ingredients...</p>**

&#x20;                           **</div>**



&#x20;                           **<div id="flavor-placeholder" class="flex-1 flex flex-col items-center justify-center py-12 text-center">**

&#x20;                               **<span class="text-5xl mb-4">🧪</span>**

&#x20;                               **<h4 class="font-bold text-\[#711F2E] text-lg mb-1">Concept Lab Ready</h4>**

&#x20;                               **<p class="text-xs text-gray-400 max-w-xs">Input your custom vibe on the left to activate Gemini and Imagen 4.0 can generation!</p>**

&#x20;                           **</div>**



&#x20;                           **<!-- Generated Content Container -->**

&#x20;                           **<div id="flavor-result-container" class="hidden space-y-6">**

&#x20;                               **<div class="flex flex-col sm:flex-row gap-6">**

&#x20;                                   **<div class="flex-1 space-y-4">**

&#x20;                                       **<div>**

&#x20;                                           **<span class="text-\[10px] font-bold uppercase tracking-widest text-\[#D4AF37] block mb-1">GENERATED CONCEPT</span>**

&#x20;                                           **<h3 id="res-flavor-name" class="heading-font text-2xl font-black text-\[#711F2E]">Flavor Name</h3>**

&#x20;                                           **<p id="res-flavor-tagline" class="text-sm italic font-semibold text-gray-600">Flavor tagline here</p>**

&#x20;                                       **</div>**

&#x20;                                       **<div>**

&#x20;                                           **<span class="text-\[10px] font-bold uppercase tracking-widest text-gray-400 block mb-1">THE SENSORY PROFILE</span>**

&#x20;                                           **<p id="res-flavor-desc" class="text-xs text-gray-500 leading-relaxed">Description goes here</p>**

&#x20;                                       **</div>**

&#x20;                                       **<div>**

&#x20;                                           **<span class="text-\[10px] font-bold uppercase tracking-widest text-gray-400 block mb-1">SECRET KEY INGREDIENTS</span>**

&#x20;                                           **<div id="res-flavor-ingredients" class="flex flex-wrap gap-2 mt-1">**

&#x20;                                               **<!-- Dyn tags -->**

&#x20;                                           **</div>**

&#x20;                                       **</div>**

&#x20;                                   **</div>**



&#x20;                                   **<!-- Imagen Render Frame -->**

&#x20;                                   **<div class="w-full sm:w-44 h-56 bg-white border border-gray-100 rounded-2xl overflow-hidden shadow-inner flex flex-col items-center justify-center relative">**

&#x20;                                       **<div id="imagen-loading" class="absolute inset-0 bg-white/85 flex flex-col items-center justify-center space-y-2 hidden">**

&#x20;                                           **<div class="w-8 h-8 border-3 border-\[#D4AF37] border-t-transparent rounded-full animate-spin"></div>**

&#x20;                                           **<span class="text-\[10px] font-bold text-gray-500 animate-pulse uppercase tracking-wider">Designing Can...</span>**

&#x20;                                       **</div>**

&#x20;                                       **<img id="res-can-img" class="w-full h-full object-cover hidden" alt="AI Generated Can Design" src="">**

&#x20;                                       **<div id="res-can-placeholder" class="text-center p-3">**

&#x20;                                           **<span class="text-3xl block mb-1">🥫</span>**

&#x20;                                           **<span class="text-\[10px] uppercase font-bold text-gray-400 tracking-wider">Visualizer Frame</span>**

&#x20;                                       **</div>**

&#x20;                                   **</div>**

&#x20;                               **</div>**

&#x20;                           **</div>**

&#x20;                       **</div>**

&#x20;                   **</div>**

&#x20;               **</div>**



&#x20;               **<!-- Tab content 2: AI Ad Copy Suite -->**

&#x20;               **<div id="ai-tab-content-copy-suite" class="p-8 md:p-12 space-y-8 hidden">**

&#x20;                   **<div class="grid md:grid-cols-5 gap-8">**

&#x20;                       **<div class="md:col-span-2 space-y-6">**

&#x20;                           **<div>**

&#x20;                               **<label class="block text-xs font-bold uppercase tracking-wider text-gray-400 mb-2">Target Demographics</label>**

&#x20;                               **<select id="ai-copy-audience" class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:border-\[#711F2E] focus:outline-none font-semibold text-gray-700">**

&#x20;                                   **<option value="Gen-Z Esports Gamers using hyper-modern gaming slang">Gen-Z Gamers (Hyper-Modern Slang)</option>**

&#x20;                                   **<option value="Millennial Culinary Enthusiasts focused on mixology, aesthetic vibes and organic recipes">Millennials (Aesthetic \& Culinary)</option>**

&#x20;                                   **<option value="College Football fans obsessed with tailgates, team loyalty and high energy rituals">Sports Fans (High-Energy Rituals)</option>**

&#x20;                               **</select>**

&#x20;                           **</div>**



&#x20;                           **<div>**

&#x20;                               **<label class="block text-xs font-bold uppercase tracking-wider text-gray-400 mb-2">Campaign Angle</label>**

&#x20;                               **<select id="ai-copy-pillar" class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:border-\[#711F2E] focus:outline-none font-semibold text-gray-700">**

&#x20;                                   **<option value="Uniquely Non-Conformist (celebrate being weird, proprietary, different)">Quirky Non-Conformity</option>**

&#x20;                                   **<option value="Rich Flavor Heritage (built upon the legendary 23-flavor recipe secret)">The 23 Flavor Heritage</option>**

&#x20;                                   **<option value="Exclusive Pepper Perks Rewards (FOMO, scanning receipts to win extreme custom drops)">Loyalty \& VIP Drops (Pepper Perks)</option>**

&#x20;                               **</select>**

&#x20;                           **</div>**



&#x20;                           **<button onclick="generateAdCopy()" id="btn-generate-copy" class="w-full bg-\[#711F2E] hover:bg-\[#9A1B2F] text-white py-4 rounded-xl font-bold uppercase tracking-widest text-sm shadow-lg transition-colors flex items-center justify-center space-x-2">**

&#x20;                               **<span>⚡ GENERATE CAMPAIGN</span>**

&#x20;                           **</button>**



&#x20;                           **<div id="copy-error" class="hidden text-xs text-red-600 font-semibold bg-red-50 p-4 rounded-xl border border-red-100"></div>**

&#x20;                       **</div>**



&#x20;                       **<!-- Result Copy Display -->**

&#x20;                       **<div class="md:col-span-3 bg-gray-50 rounded-2xl p-6 border border-gray-200 min-h-\[350px] flex flex-col justify-between">**

&#x20;                           **<div id="copy-loading" class="hidden flex-1 flex-col items-center justify-center py-12 text-center space-y-4">**

&#x20;                               **<div class="w-12 h-12 border-4 border-\[#711F2E] border-t-transparent rounded-full animate-spin"></div>**

&#x20;                               **<p class="text-sm font-semibold text-gray-500 animate-pulse">Gemini copywriting team is brainstorming campaigns...</p>**

&#x20;                           **</div>**



&#x20;                           **<div id="copy-placeholder" class="flex-1 flex flex-col items-center justify-center py-12 text-center">**

&#x20;                               **<span class="text-5xl mb-4">✍️</span>**

&#x20;                               **<h4 class="font-bold text-\[#711F2E] text-lg mb-1">Copy Engine Ready</h4>**

&#x20;                               **<p class="text-xs text-gray-400 max-w-xs">Select target demographic specs on the left to fire up Gemini copywriting mockups!</p>**

&#x20;                           **</div>**



&#x20;                           **<div id="copy-result-container" class="hidden space-y-6">**

&#x20;                               **<div class="flex justify-between items-center border-b border-gray-200 pb-3">**

&#x20;                                   **<span class="text-xs font-black uppercase tracking-widest text-\[#711F2E]">Generated Ad Suite</span>**

&#x20;                                   **<span class="bg-\[#D4AF37] text-white text-\[10px] font-bold uppercase px-2 py-0.5 rounded">Targeted</span>**

&#x20;                               **</div>**

&#x20;                               

&#x20;                               **<div class="space-y-4">**

&#x20;                                   **<div>**

&#x20;                                       **<span class="text-\[10px] font-bold uppercase tracking-widest text-gray-400 block mb-1">⚡ TikTok Hooks \& Video Concept</span>**

&#x20;                                       **<p id="res-copy-tiktok" class="text-xs text-gray-700 bg-white p-3 rounded-lg border border-gray-200 font-medium italic"></p>**

&#x20;                                   **</div>**

&#x20;                                   **<div>**

&#x20;                                       **<span class="text-\[10px] font-bold uppercase tracking-widest text-gray-400 block mb-1">📢 Punchy Billboard Header</span>**

&#x20;                                       **<p id="res-copy-hero" class="text-sm font-black text-\[#711F2E] bg-white p-3 rounded-lg border border-gray-200"></p>**

&#x20;                                   **</div>**

&#x20;                                   **<div>**

&#x20;                                       **<span class="text-\[10px] font-bold uppercase tracking-widest text-gray-400 block mb-1">📧 Email Blast Subject \& Hook</span>**

&#x20;                                       **<p id="res-copy-email" class="text-xs text-gray-600 bg-white p-3 rounded-lg border border-gray-200"></p>**

&#x20;                                   **</div>**

&#x20;                               **</div>**

&#x20;                           **</div>**

&#x20;                       **</div>**

&#x20;                   **</div>**

&#x20;               **</div>**

&#x20;           **</div>**

&#x20;       **</section>**



&#x20;       **<!-- Technical Stack -->**

&#x20;       **<section id="technology" class="max-w-7xl mx-auto px-4 py-20 border-t border-gray-100">**

&#x20;           **<div class="text-center mb-16">**

&#x20;               **<h2 class="heading-font text-3xl font-black text-\[#711F2E] mb-4">Modern Headless Stack</h2>**

&#x20;               **<p class="text-gray-500 max-w-2xl mx-auto italic">Engineered for sub-second performance and massive traffic spikes during College Football season.</p>**

&#x20;           **</div>**



&#x20;           **<div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6 text-center">**

&#x20;               **<div class="p-8 bg-gray-50 rounded-2xl border border-gray-200">**

&#x20;                   **<div class="w-12 h-12 bg-\[#1A1112] text-white rounded-xl flex items-center justify-center mx-auto mb-6 font-bold">NJS</div>**

&#x20;                   **<h4 class="font-bold mb-2">Next.js</h4>**

&#x20;                   **<p class="text-xs text-gray-500">Edge-rendered frontend for SEO and lightning-fast LCP.</p>**

&#x20;               **</div>**

&#x20;               **<div class="p-8 bg-gray-50 rounded-2xl border border-gray-200">**

&#x20;                   **<div class="w-12 h-12 bg-\[#9A1B2F] text-white rounded-xl flex items-center justify-center mx-auto mb-6 font-bold">SNY</div>**

&#x20;                   **<h4 class="font-bold mb-2">Sanity.io</h4>**

&#x20;                   **<h4 class="font-bold mb-2">Sanity.io</h4>**

&#x20;                   **<p class="text-xs text-gray-500">Headless CMS for real-time marketing content orchestration.</p>**

&#x20;               **</div>**

&#x20;               **<div class="p-8 bg-gray-50 rounded-2xl border border-gray-200">**

&#x20;                   **<div class="w-12 h-12 bg-\[#000] text-white rounded-xl flex items-center justify-center mx-auto mb-6 font-bold">SHP</div>**

&#x20;                   **<h4 class="font-bold mb-2">Shopify Plus</h4>**

&#x20;                   **<p class="text-xs text-gray-500">Headless API handling merchandise and loyalty transactions.</p>**

&#x20;               **</div>**

&#x20;               **<div class="p-8 bg-gray-50 rounded-2xl border border-gray-200">**

&#x20;                   **<div class="w-12 h-12 bg-\[#711F2E] text-white rounded-xl flex items-center justify-center mx-auto mb-6 font-bold">VRC</div>**

&#x20;                   **<h4 class="font-bold mb-2">Vercel Edge</h4>**

&#x20;                   **<p class="text-xs text-gray-500">Global distribution ensuring zero latency on all devices.</p>**

&#x20;               **</div>**

&#x20;           **</div>**



&#x20;           **<div class="mt-16 bg-white p-8 rounded-3xl shadow-lg border border-gray-100">**

&#x20;               **<h4 class="text-center font-bold uppercase tracking-widest text-xs text-gray-400 mb-8">Core Web Vitals Target Performance</h4>**

&#x20;               **<div class="chart-container">**

&#x20;                   **<canvas id="performanceChart"></canvas>**

&#x20;               **</div>**

&#x20;           **</div>**

&#x20;       **</section>**



&#x20;       **<!-- Roadmap \& Growth -->**

&#x20;       **<section id="growth" class="max-w-7xl mx-auto px-4 py-20 bg-\[#FDFBF7]">**

&#x20;           **<div class="grid md:grid-cols-2 gap-16">**

&#x20;               **<div>**

&#x20;                   **<h2 class="heading-font text-3xl font-black text-\[#711F2E] mb-6">Launch Roadmap</h2>**

&#x20;                   **<div class="space-y-8 relative">**

&#x20;                       **<div class="absolute left-\[11px] top-2 bottom-2 w-0.5 bg-\[#711F2E]/10"></div>**

&#x20;                       

&#x20;                       **<div class="relative pl-10">**

&#x20;                           **<div class="absolute left-0 top-1.5 w-6 h-6 rounded-full border-4 border-\[#711F2E] bg-white"></div>**

&#x20;                           **<h4 class="font-bold text-\[#711F2E]">Phase 1: Discovery (Weeks 1-4)</h4>**

&#x20;                           **<p class="text-sm text-gray-500">Personas, UX wireframing, and accessibility compliance audit.</p>**

&#x20;                       **</div>**

&#x20;                       **<div class="relative pl-10">**

&#x20;                           **<div class="absolute left-0 top-1.5 w-6 h-6 rounded-full border-4 border-gray-200 bg-white"></div>**

&#x20;                           **<h4 class="font-bold text-gray-400">Phase 2: UI/UX Design (Weeks 5-8)</h4>**

&#x20;                           **<p class="text-sm text-gray-500">3D asset modeling and Tailwind design token configuration.</p>**

&#x20;                       **</div>**

&#x20;                       **<div class="relative pl-10">**

&#x20;                           **<div class="absolute left-0 top-1.5 w-6 h-6 rounded-full border-4 border-gray-200 bg-white"></div>**

&#x20;                           **<h4 class="font-bold text-gray-400">Phase 3: Development (Weeks 9-14)</h4>**

&#x20;                           **<p class="text-sm text-gray-500">Next.js construction and API orchestration.</p>**

&#x20;                       **</div>**

&#x20;                       **<div class="relative pl-10">**

&#x20;                           **<div class="absolute left-0 top-1.5 w-6 h-6 rounded-full border-4 border-gray-200 bg-white"></div>**

&#x20;                           **<h4 class="font-bold text-gray-400">Phase 4: Launch (Weeks 15-16)</h4>**

&#x20;                           **<p class="text-sm text-gray-500">Edge deployment and SEO schema validation.</p>**

&#x20;                       **</div>**

&#x20;                   **</div>**

&#x20;               **</div>**

&#x20;               **<div class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100">**

&#x20;                   **<h3 class="heading-font text-xl font-bold text-\[#711F2E] mb-6">A/B Testing Framework</h3>**

&#x20;                   **<div class="space-y-4">**

&#x20;                       **<div class="p-4 bg-gray-50 rounded-xl">**

&#x20;                           **<div class="flex justify-between items-center mb-2">**

&#x20;                               **<span class="font-bold text-sm">Hero CTA Priority</span>**

&#x20;                               **<span class="bg-\[#D4AF37] text-white px-2 py-0.5 rounded text-\[10px] font-bold">PRIORITY</span>**

&#x20;                           **</div>**

&#x20;                           **<p class="text-xs text-gray-500">Testing "Join Pepper Perks" vs "Find Near Me" as the primary action button to measure offline intent.</p>**

&#x20;                       **</div>**

&#x20;                       **<div class="p-4 bg-gray-50 rounded-xl">**

&#x20;                           **<div class="flex justify-between items-center mb-2">**

&#x20;                               **<span class="font-bold text-sm">Interactive Quiz vs Static</span>**

&#x20;                               **<span class="bg-gray-200 text-gray-500 px-2 py-0.5 rounded text-\[10px] font-bold">SECONDARY</span>**

&#x20;                           **</div>**

&#x20;                           **<p class="text-xs text-gray-500">Measuring time-on-site and lead capture rates between the gamified quiz and standard SKU grid.</p>**

&#x20;                       **</div>**

&#x20;                       **<div class="p-4 bg-gray-50 rounded-xl">**

&#x20;                           **<div class="flex justify-between items-center mb-2">**

&#x20;                               **<span class="font-bold text-sm">Social Proof Placement</span>**

&#x20;                               **<span class="bg-gray-200 text-gray-500 px-2 py-0.5 rounded text-\[10px] font-bold">LOW</span>**

&#x20;                           **</div>**

&#x20;                           **<p class="text-xs text-gray-500">Impact of UGC hub placement above vs below the fold on mobile scrolling behavior.</p>**

&#x20;                       **</div>**

&#x20;                   **</div>**

&#x20;               **</div>**

&#x20;           **</div>**

&#x20;       **</section>**

&#x20;   **</main>**



&#x20;   **<footer class="bg-\[#1A1112] text-white py-12">**

&#x20;       **<div class="max-w-7xl mx-auto px-4 flex flex-col md:flex-row justify-between items-center">**

&#x20;           **<div class="mb-8 md:mb-0">**

&#x20;               **<div class="w-12 h-12 rounded-full bg-\[#711F2E] flex items-center justify-center text-\[#FDFBF7] font-black italic mb-4">DP</div>**

&#x20;               **<p class="text-sm text-gray-500 max-w-xs">The Digital Product Strategy Blueprint for the next generation of Peppers.</p>**

&#x20;           **</div>**

&#x20;           **<div class="flex space-x-12">**

&#x20;               **<div>**

&#x20;                   **<h5 class="text-\[#D4AF37] font-bold uppercase text-xs mb-4 tracking-widest">Resources</h5>**

&#x20;                   **<ul class="text-sm text-gray-400 space-y-2">**

&#x20;                       **<li>Brand Guidelines</li>**

&#x20;                       **<li>Tech Stack Docs</li>**

&#x20;                       **<li>API Documentation</li>**

&#x20;                   **</ul>**

&#x20;               **</div>**

&#x20;               **<div>**

&#x20;                   **<h5 class="text-\[#D4AF37] font-bold uppercase text-xs mb-4 tracking-widest">Contact</h5>**

&#x20;                   **<ul class="text-sm text-gray-400 space-y-2">**

&#x20;                       **<li>Agency Partner</li>**

&#x20;                       **<li>Development Team</li>**

&#x20;                       **<li>Support</li>**

&#x20;                   **</ul>**

&#x20;               **</div>**

&#x20;           **</div>**

&#x20;       **</div>**

&#x20;       **<div class="max-w-7xl mx-auto px-4 pt-12 mt-12 border-t border-white/10 text-center text-\[10px] text-gray-600 tracking-widest uppercase">**

&#x20;           **\&copy; 2024 Dr Pepper Strategy Blueprint | All Rights Reserved**

&#x20;       **</div>**

&#x20;   **</footer>**



&#x20;   **<script>**

&#x20;       **// Data derived from the Source Report Strategy**

&#x20;       **const brandPillars = {**

&#x20;           **labels: \['Heritage', 'Non-Conformity', 'Ritual', 'Flavor Complexity', 'Fandom'],**

&#x20;           **datasets: \[{**

&#x20;               **label: 'Brand Strategy Focus',**

&#x20;               **data: \[95, 90, 85, 98, 88],**

&#x20;               **backgroundColor: 'rgba(113, 31, 46, 0.2)',**

&#x20;               **borderColor: '#711F2E',**

&#x20;               **pointBackgroundColor: '#D4AF37',**

&#x20;               **borderWidth: 2**

&#x20;           **}]**

&#x20;       **};**



&#x20;       **const performanceData = {**

&#x20;           **labels: \['LCP (Loading)', 'INP (Interaction)', 'CLS (Stability)', 'First Content Paint'],**

&#x20;           **datasets: \[{**

&#x20;               **label: 'Performance Target (ms)',**

&#x20;               **data: \[1500, 100, 0.1, 800],**

&#x20;               **backgroundColor: \['#711F2E', '#9A1B2F', '#D4AF37', '#1A1112'],**

&#x20;               **borderRadius: 8**

&#x20;           **}]**

&#x20;       **};**



&#x20;       **// Initialize Charts**

&#x20;       **window.onload = function() {**

&#x20;           **const ctxPillar = document.getElementById('pillarChart').getContext('2d');**

&#x20;           **new Chart(ctxPillar, {**

&#x20;               **type: 'radar',**

&#x20;               **data: brandPillars,**

&#x20;               **options: {**

&#x20;                   **maintainAspectRatio: false,**

&#x20;                   **scales: {**

&#x20;                       **r: {**

&#x20;                           **beginAtZero: true,**

&#x20;                           **max: 100,**

&#x20;                           **ticks: { display: false }**

&#x20;                       **}**

&#x20;                   **},**

&#x20;                   **plugins: {**

&#x20;                       **legend: { display: false }**

&#x20;                   **}**

&#x20;               **}**

&#x20;           **});**



&#x20;           **const ctxPerf = document.getElementById('performanceChart').getContext('2d');**

&#x20;           **new Chart(ctxPerf, {**

&#x20;               **type: 'bar',**

&#x20;               **data: performanceData,**

&#x20;               **options: {**

&#x20;                   **maintainAspectRatio: false,**

&#x20;                   **plugins: {**

&#x20;                       **legend: { display: false }**

&#x20;                   **},**

&#x20;                   **scales: {**

&#x20;                       **y: {**

&#x20;                           **beginAtZero: true,**

&#x20;                           **grid: { color: '#f0f0f0' }**

&#x20;                       **}**

&#x20;                   **}**

&#x20;               **}**

&#x20;           **});**

&#x20;       **};**



&#x20;       **// Interactive Quiz Logic**

&#x20;       **let currentStep = 0;**

&#x20;       **const quizData = \[**

&#x20;           **{ text: "What's your primary flavor profile?", options: \["Spicy \& Bold", "Sweet \& Creamy", "Dark \& Fruity"] },**

&#x20;           **{ text: "When do you need your Pepper?", options: \["Game Day Energy", "Chill Relaxation", "Late Night Focus"] },**

&#x20;           **{ text: "Finding your perfect 23...", options: \[] }**

&#x20;       **];**



&#x20;       **function nextQuizStep(choice) {**

&#x20;           **currentStep++;**

&#x20;           **const content = document.getElementById('quiz-content');**

&#x20;           

&#x20;           **if (currentStep < 2) {**

&#x20;               **document.getElementById('quiz-text').innerText = quizData\[currentStep].text;**

&#x20;               **const optionsHtml = quizData\[currentStep].options.map(opt =>** 

&#x20;                   **`<button onclick="nextQuizStep()" class="w-full text-left p-4 rounded-xl border border-gray-200 hover:border-\[#711F2E] hover:bg-\[#FDFBF7] transition-all font-semibold text-gray-700">${opt}</button>`**

&#x20;               **).join('');**

&#x20;               **document.getElementById('quiz-options').innerHTML = optionsHtml;**

&#x20;           **} else {**

&#x20;               **content.innerHTML = `**

&#x20;                   **<div class="text-center">**

&#x20;                       **<div class="w-20 h-20 bg-\[#D4AF37] rounded-full flex items-center justify-center mx-auto mb-6">**

&#x20;                           **<span class="text-white text-3xl">✓</span>**

&#x20;                       **</div>**

&#x20;                       **<h3 class="heading-font text-2xl font-black text-\[#711F2E] mb-2">The Spicy Rebel</h3>**

&#x20;                       **<p class="text-gray-500 mb-8 text-sm">Your profile matches <strong>Dr Pepper Cherry</strong>. We found 3 stores near you with stock!</p>**

&#x20;                       **<button onclick="location.reload()" class="bg-\[#711F2E] text-white px-8 py-3 rounded-full font-bold hover:bg-\[#9A1B2F]">Get Coupon</button>**

&#x20;                   **</div>**

&#x20;               **`;**

&#x20;           **}**

&#x20;       **}**



&#x20;       **// Simple Nav Scroll Spy**

&#x20;       **window.addEventListener('scroll', () => {**

&#x20;           **const sections = document.querySelectorAll('section');**

&#x20;           **const navLinks = document.querySelectorAll('.nav-link');**

&#x20;           

&#x20;           **let current = '';**

&#x20;           **sections.forEach(section => {**

&#x20;               **const sectionTop = section.offsetTop;**

&#x20;               **if (pageYOffset >= sectionTop - 120) {**

&#x20;                   **current = section.getAttribute('id');**

&#x20;               **}**

&#x20;           **});**



&#x20;           **navLinks.forEach(link => {**

&#x20;               **link.classList.remove('active');**

&#x20;               **if (link.getAttribute('href').includes(current)) {**

&#x20;                   **link.classList.add('active');**

&#x20;               **}**

&#x20;           **});**

&#x20;       **});**



&#x20;       **// Gemini API configuration**

&#x20;       **// Leave apiKey as-is (empty string). Canvas runtime environment handles API keys safely on-the-fly.**

&#x20;       **const apiKey = "";**

&#x20;       

&#x20;       **// Tab switching utility**

&#x20;       **function switchAITab(tabId) {**

&#x20;           **document.getElementById('ai-tab-content-flavor-lab').classList.add('hidden');**

&#x20;           **document.getElementById('ai-tab-content-copy-suite').classList.add('hidden');**

&#x20;           

&#x20;           **document.getElementById('tab-flavor-lab').className = "flex-1 py-5 px-6 font-bold text-sm tracking-wide uppercase transition-colors text-center border-b-2 border-transparent text-gray-400 hover:text-\[#711F2E]";**

&#x20;           **document.getElementById('tab-copy-suite').className = "flex-1 py-5 px-6 font-bold text-sm tracking-wide uppercase transition-colors text-center border-b-2 border-transparent text-gray-400 hover:text-\[#711F2E]";**

&#x20;           

&#x20;           **if (tabId === 'flavor-lab') {**

&#x20;               **document.getElementById('ai-tab-content-flavor-lab').classList.remove('hidden');**

&#x20;               **document.getElementById('tab-flavor-lab').className = "flex-1 py-5 px-6 font-bold text-sm tracking-wide uppercase transition-colors text-center border-b-2 border-\[#711F2E] text-\[#711F2E]";**

&#x20;           **} else {**

&#x20;               **document.getElementById('ai-tab-content-copy-suite').classList.remove('hidden');**

&#x20;               **document.getElementById('tab-copy-suite').className = "flex-1 py-5 px-6 font-bold text-sm tracking-wide uppercase transition-colors text-center border-b-2 border-\[#711F2E] text-\[#711F2E]";**

&#x20;           **}**

&#x20;       **}**



&#x20;       **// Utility to fetch with exponential backoff if throttled**

&#x20;       **async function fetchWithRetry(url, options, maxRetries = 3) {**

&#x20;           **let delay = 1000;**

&#x20;           **for (let i = 0; i < maxRetries; i++) {**

&#x20;               **try {**

&#x20;                   **const response = await fetch(url, options);**

&#x20;                   **if (response.ok) return await response.json();**

&#x20;                   **if (response.status === 429) {**

&#x20;                       **// Throttling: Exponential Backoff**

&#x20;                       **await new Promise(res => setTimeout(res, delay));**

&#x20;                       **delay \*= 2;**

&#x20;                       **continue;**

&#x20;                   **}**

&#x20;                   **throw new Error(`API returned error state: ${response.statusText}`);**

&#x20;               **} catch (err) {**

&#x20;                   **if (i === maxRetries - 1) throw err;**

&#x20;                   **await new Promise(res => setTimeout(res, delay));**

&#x20;                   **delay \*= 2;**

&#x20;               **}**

&#x20;           **}**

&#x20;       **}**



&#x20;       **// AI Flavor Concept Lab Main Controller**

&#x20;       **async function generateCustomFlavor() {**

&#x20;           **const vibe = document.getElementById('ai-flavor-vibe').value.trim() || "Retro Galactic Gamer";**

&#x20;           **const theme = document.getElementById('ai-flavor-modifier').value;**

&#x20;           

&#x20;           **// Show loaders, hide layouts**

&#x20;           **document.getElementById('flavor-placeholder').classList.add('hidden');**

&#x20;           **document.getElementById('flavor-result-container').classList.add('hidden');**

&#x20;           **document.getElementById('flavor-loading').classList.remove('hidden');**

&#x20;           **document.getElementById('flavor-error').classList.add('hidden');**

&#x20;           

&#x20;           **const systemPrompt = "You are a world-class creative beverage development agent for Dr Pepper. Generate custom, highly engaging, tasty, and futuristic Dr Pepper 23-flavor concept formulas. Provide results strictly matching the requested JSON Schema.";**

&#x20;           **const userQuery = `Create a completely new experimental custom Dr Pepper beverage flavor based on the user's vibe: "${vibe}" using the brand style: "${theme}". Suggest 3 unique ingredients that pair beautifully with the classic Dr Pepper base. Make the tagline punchy and the can visualizer description detailed for Imagen production.`;**

&#x20;           

&#x20;           **const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;**

&#x20;           

&#x20;           **const payload = {**

&#x20;               **contents: \[{ parts: \[{ text: userQuery }] }],**

&#x20;               **generationConfig: {**

&#x20;                   **responseMimeType: "application/json",**

&#x20;                   **responseSchema: {**

&#x20;                       **type: "OBJECT",**

&#x20;                       **properties: {**

&#x20;                           **"flavorName": { "type": "STRING" },**

&#x20;                           **"tagline": { "type": "STRING" },**

&#x20;                           **"description": { "type": "STRING" },**

&#x20;                           **"keyIngredients": {**

&#x20;                               **"type": "ARRAY",**

&#x20;                               **"items": { "type": "STRING" }**

&#x20;                           **},**

&#x20;                           **"imagePrompt": { "type": "STRING", "description": "Highly descriptive image prompt detailing a stunning minimalist aluminum beverage can mock-up design featuring modern labels matching this flavor. Front centered perspective, professional studio lighting, clean background, appetizing water droplets." }**

&#x20;                       **},**

&#x20;                       **required: \["flavorName", "tagline", "description", "keyIngredients", "imagePrompt"]**

&#x20;                   **}**

&#x20;               **},**

&#x20;               **systemInstruction: { parts: \[{ text: systemPrompt }] }**

&#x20;           **};**



&#x20;           **try {**

&#x20;               **// Fetch structured copy from Gemini**

&#x20;               **const result = await fetchWithRetry(apiUrl, {**

&#x20;                   **method: 'POST',**

&#x20;                   **headers: { 'Content-Type': 'application/json' },**

&#x20;                   **body: JSON.stringify(payload)**

&#x20;               **});**



&#x20;               **const contentPart = result.candidates?.\[0]?.content?.parts?.\[0]?.text;**

&#x20;               **if (!contentPart) throw new Error("Invalid format received from Gemini.");**

&#x20;               

&#x20;               **const data = JSON.parse(contentPart);**

&#x20;               

&#x20;               **// Populate content UI fields**

&#x20;               **document.getElementById('res-flavor-name').innerText = data.flavorName;**

&#x20;               **document.getElementById('res-flavor-tagline').innerText = data.tagline;**

&#x20;               **document.getElementById('res-flavor-desc').innerText = data.description;**

&#x20;               

&#x20;               **const ingredientsContainer = document.getElementById('res-flavor-ingredients');**

&#x20;               **ingredientsContainer.innerHTML = '';**

&#x20;               **data.keyIngredients.forEach(ingredient => {**

&#x20;                   **const el = document.createElement('span');**

&#x20;                   **el.className = "bg-\[#711F2E]/10 text-\[#711F2E] text-\[10px] font-black uppercase px-2 py-1 rounded-full border border-\[#711F2E]/20";**

&#x20;                   **el.innerText = ingredient;**

&#x20;                   **ingredientsContainer.appendChild(el);**

&#x20;               **});**



&#x20;               **// Display UI Text**

&#x20;               **document.getElementById('flavor-loading').classList.add('hidden');**

&#x20;               **document.getElementById('flavor-result-container').classList.remove('hidden');**



&#x20;               **// Trigger Imagen 4.0 Visual Generation**

&#x20;               **await generateCanMockup(data.imagePrompt);**



&#x20;           **} catch (err) {**

&#x20;               **console.error(err);**

&#x20;               **document.getElementById('flavor-loading').classList.add('hidden');**

&#x20;               **document.getElementById('flavor-placeholder').classList.remove('hidden');**

&#x20;               **const errorBox = document.getElementById('flavor-error');**

&#x20;               **errorBox.innerText = `Error: ${err.message}. Please verify connectivity.`;**

&#x20;               **errorBox.classList.remove('hidden');**

&#x20;           **}**

&#x20;       **}**



&#x20;       **// Can design generator using Imagen-4.0**

&#x20;       **async function generateCanMockup(imagePrompt) {**

&#x20;           **const imagenLoading = document.getElementById('imagen-loading');**

&#x20;           **const canImg = document.getElementById('res-can-img');**

&#x20;           **const canPlaceholder = document.getElementById('res-can-placeholder');**

&#x20;           

&#x20;           **imagenLoading.classList.remove('hidden');**

&#x20;           **canImg.classList.add('hidden');**

&#x20;           **canPlaceholder.classList.add('hidden');**



&#x20;           **const optimizedPrompt = `A high fidelity, sleek commercial product shot of: ${imagePrompt}. Modern styled canned beverage art, 3D render look, flawless lighting, commercial drink advertisement photography.`;**

&#x20;           **const imagenUrl = `https://generativelanguage.googleapis.com/v1beta/models/imagen-4.0-generate-001:predict?key=${apiKey}`;**

&#x20;           

&#x20;           **const payload = {** 

&#x20;               **instances: { prompt: optimizedPrompt },** 

&#x20;               **parameters: { "sampleCount": 1 }** 

&#x20;           **};**



&#x20;           **try {**

&#x20;               **const response = await fetch(imagenUrl, {**

&#x20;                   **method: 'POST',**

&#x20;                   **headers: { 'Content-Type': 'application/json' },**

&#x20;                   **body: JSON.stringify(payload)**

&#x20;               **});**

&#x20;               

&#x20;               **const result = await response.json();**

&#x20;               

&#x20;               **if (result.predictions \&\& result.predictions.length > 0 \&\& result.predictions\[0].bytesBase64Encoded) {**

&#x20;                   **const base64Data = result.predictions\[0].bytesBase64Encoded;**

&#x20;                   **canImg.src = `data:image/png;base64,${base64Data}`;**

&#x20;                   **canImg.classList.remove('hidden');**

&#x20;               **} else {**

&#x20;                   **throw new Error("Imagen generation did not return valid bytes.");**

&#x20;               **}**

&#x20;           **} catch (err) {**

&#x20;               **console.error("Imagen image failed, rendering fallback emoji can style: ", err);**

&#x20;               **canPlaceholder.classList.remove('hidden');**

&#x20;           **} finally {**

&#x20;               **imagenLoading.classList.add('hidden');**

&#x20;           **}**

&#x20;       **}**



&#x20;       **// AI Ad Copy Suite Main Controller**

&#x20;       **async function generateAdCopy() {**

&#x20;           **const audience = document.getElementById('ai-copy-audience').value;**

&#x20;           **const pillar = document.getElementById('ai-copy-pillar').value;**

&#x20;           

&#x20;           **document.getElementById('copy-placeholder').classList.add('hidden');**

&#x20;           **document.getElementById('copy-result-container').classList.add('hidden');**

&#x20;           **document.getElementById('copy-loading').classList.remove('hidden');**

&#x20;           **document.getElementById('copy-error').classList.add('hidden');**



&#x20;           **const systemPrompt = "You are a professional ad agency copywriter. Output structured advertising campaigns strictly in the specified JSON schema format.";**

&#x20;           **const userQuery = `Write high-converting ad copy targeting: "${audience}" promoting the core campaign concept: "${pillar}". Produce creative, energetic copy matching the legendary playful flavor of Dr Pepper. Include a TikTok video script prompt/hook, a billboard title, and a targeted email campaign starter.`;**

&#x20;           

&#x20;           **const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;**

&#x20;           

&#x20;           **const payload = {**

&#x20;               **contents: \[{ parts: \[{ text: userQuery }] }],**

&#x20;               **generationConfig: {**

&#x20;                   **responseMimeType: "application/json",**

&#x20;                   **responseSchema: {**

&#x20;                       **type: "OBJECT",**

&#x20;                       **properties: {**

&#x20;                           **"tiktokHook": { "type": "STRING" },**

&#x20;                           **"billboardHeader": { "type": "STRING" },**

&#x20;                           **"emailSubjectAndBody": { "type": "STRING" }**

&#x20;                       **},**

&#x20;                       **required: \["tiktokHook", "billboardHeader", "emailSubjectAndBody"]**

&#x20;                   **}**

&#x20;               **},**

&#x20;               **systemInstruction: { parts: \[{ text: systemPrompt }] }**

&#x20;           **};**



&#x20;           **try {**

&#x20;               **const result = await fetchWithRetry(apiUrl, {**

&#x20;                   **method: 'POST',**

&#x20;                   **headers: { 'Content-Type': 'application/json' },**

&#x20;                   **body: JSON.stringify(payload)**

&#x20;               **});**



&#x20;               **const contentPart = result.candidates?.\[0]?.content?.parts?.\[0]?.text;**

&#x20;               **if (!contentPart) throw new Error("Invalid structure from copywriting engine.");**

&#x20;               

&#x20;               **const data = JSON.parse(contentPart);**

&#x20;               

&#x20;               **document.getElementById('res-copy-tiktok').innerText = data.tiktokHook;**

&#x20;               **document.getElementById('res-copy-hero').innerText = data.billboardHeader;**

&#x20;               **document.getElementById('res-copy-email').innerText = data.emailSubjectAndBody;**



&#x20;               **document.getElementById('copy-loading').classList.add('hidden');**

&#x20;               **document.getElementById('copy-result-container').classList.remove('hidden');**



&#x20;           **} catch (err) {**

&#x20;               **console.error(err);**

&#x20;               **document.getElementById('copy-loading').classList.add('hidden');**

&#x20;               **document.getElementById('copy-placeholder').classList.remove('hidden');**

&#x20;               **const errorBox = document.getElementById('copy-error');**

&#x20;               **errorBox.innerText = `Error generating copywriting mockups: ${err.message}`;**

&#x20;               **errorBox.classList.remove('hidden');**

&#x20;           **}**

&#x20;       **}**

&#x20;   **</script>**

**</body>**

**</html>**

