<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Shivani Panchal | Strategy, Business & Storytelling</title>
    <!-- Tailwind CSS for clean, rapid, modern layout styling -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Playfair Display for editorial elegance, Inter for clean execution -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&family=Playfair+Display:ital,wght@0,400;0,600;1,400&display=swap" rel="stylesheet">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        serif: ['Playfair Display', 'serif'],
                    },
                    colors: {
                        slate: {
                            900: '#111827',
                            800: '#1F2937',
                            100: '#F3F4F6',
                            500: '#6B7280'
                        }
                    }
                }
            }
        }
    </script>
    <style>
        body { font-family: 'Inter', sans-serif; background-color: #FAFAFA; color: #1F2937; }
        .font-serif { font-family: 'Playfair Display', serif; }
    </style>
</head>
<body class="antialiased selection:bg-neutral-200">

    <!-- Navigation Header -->
    <header class="sticky top-0 z-50 bg-[#FAFAFA]/80 backdrop-blur-md border-b border-neutral-200/60 transition-all duration-300">
        <div class="max-w-6xl mx-auto px-6 h-20 flex items-center justify-between">
            <a href="#" class="font-serif text-xl tracking-tight font-semibold text-neutral-900">S. Panchal</a>
            <nav class="hidden md:flex items-center space-x-8 text-sm tracking-wide text-neutral-500 font-medium">
                <a href="#about" class="hover:text-neutral-900 transition-colors">About</a>
                <a href="#experience" class="hover:text-neutral-900 transition-colors">Experience</a>
                <a href="#projects" class="hover:text-neutral-900 transition-colors">Projects</a>
                <a href="#insights" class="hover:text-neutral-900 transition-colors">Insights</a>
                <a href="#now" class="hover:text-neutral-900 transition-colors flex items-center gap-1.5">Now <span class="h-1.5 w-1.5 rounded-full bg-emerald-500 inline-block animate-pulse"></span></a>
                <a href="#connect" class="px-4 py-2 border border-neutral-900 text-neutral-900 hover:bg-neutral-900 hover:text-white transition-all duration-200 rounded-none text-xs uppercase tracking-widest">Connect</a>
            </nav>
        </div>
    </header>

    <main class="max-w-4xl mx-auto px-6 py-12 space-y-32">

        <!-- Hero Section -->
        <section id="hero" class="pt-12 md:pt-20 border-b border-neutral-200 pb-20">
            <h1 class="font-serif text-5xl md:text-6xl text-neutral-900 tracking-tight mb-4">Hi, I'm Shivani Panchal.</h1>
            <p class="text-lg md:text-xl text-neutral-500 font-light font-serif italic mb-8 max-w-2xl">
                MBA Student | Aspiring Strategy Consultant | Writer | Lifelong Learner
            </p>
            <div class="max-w-2xl text-neutral-600 space-y-6 text-base leading-relaxed font-light">
                <p>
                    I study businesses, industries, and human behavior not just to find data points, but to uncover the underlying narratives that drive growth. My interest lies at the intersection of rigorous corporate strategy, consumer behavior, and media storytelling.
                </p>
                <p>
                    Whether deconstructing a complex industry disruption or writing an analytical essay on shifting market paradigms, I aim to combine structure with creativity. I thrive on translating ambiguity into structured, actionable intent.
                </p>
            </div>
        </section>

        <!-- Section 1: About Me -->
        <section id="about" class="scroll-mt-24">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
                <div class="md:col-span-1">
                    <h2 class="text-xs uppercase tracking-widest text-neutral-400 font-semibold sticky top-28">01 / About Me</h2>
                </div>
                <div class="md:col-span-3 space-y-6 text-neutral-600 font-light leading-relaxed">
                    <h3 class="font-serif text-2xl text-neutral-900 mb-4 font-normal">Navigating ambiguity through structured thinking.</h3>
                    <p>
                        My academic journey in business management has been less about memorizing frameworks and more about developing a mental operating system for problem-solving. I view strategy not as a static plan, but as a dynamic narrative a company writes in response to an ever-evolving market.
                    </p>
                    <p>
                        Outside the lecture hall, you can find me exploring media landscapes, evaluating digital transformation trends, or deeply analytical non-fiction. I am driven by an insatiable curiosity regarding how legacy frameworks adapt to digital-first ecosystems.
                    </p>
                    <div class="pt-4 border-t border-neutral-200 grid grid-cols-2 gap-4 text-sm">
                        <div>
                            <span class="block font-medium text-neutral-800">Core Values</span>
                            <span class="text-neutral-500">Intellectual honesty, structured curiosity, continuous iteration.</span>
                        </div>
                        <div>
                            <span class="block font-medium text-neutral-800">Aspirations</span>
                            <span class="text-neutral-500">Solving high-stakes problems at top-tier consulting firms.</span>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Section 2: Resume & Experience -->
        <section id="experience" class="scroll-mt-24 border-t border-neutral-200 pt-16">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
                <div class="md:col-span-1">
                    <h2 class="text-xs uppercase tracking-widest text-neutral-400 font-semibold sticky top-28">02 / Experience</h2>
                    <a href="#" class="inline-flex items-center text-xs text-neutral-900 uppercase tracking-wider font-semibold group mt-6 hover:underline">
                        Download CV 
                        <svg class="w-3 h-3 ml-1 transform group-hover:translate-y-0.5 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 14l-7 7m0 0l-7-7m7 7V3"></path></svg>
                    </a>
                </div>
                <div class="md:col-span-3 space-y-12">
                    <!-- Education Group -->
                    <div>
                        <h4 class="text-xs uppercase tracking-wider font-semibold text-neutral-400 mb-4">Education</h4>
                        <div class="border-l border-neutral-200 pl-4 space-y-6">
                            <div>
                                <div class="flex justify-between items-baseline">
                                    <h5 class="font-medium text-neutral-900">Master of Business Administration (MBA)</h5>
                                    <span class="text-xs text-neutral-400">2025 — Present</span>
                                </div>
                                <p class="text-sm text-neutral-500 italic">Focus on Strategic Management & Marketing</p>
                            </div>
                        </div>
                    </div>
                    
                    <!-- Professional Experience Group -->
                    <div>
                        <h4 class="text-xs uppercase tracking-wider font-semibold text-neutral-400 mb-4">Professional Experience</h4>
                        <div class="border-l border-neutral-200 pl-4 space-y-8">
                            <div>
                                <div class="flex justify-between items-baseline">
                                    <h5 class="font-medium text-neutral-900">Strategy & Operations Intern</h5>
                                    <span class="text-xs text-neutral-400">Summer 2026</span>
                                </div>
                                <p class="text-sm text-neutral-500 italic mb-2">Consulting Corporate Practice Group</p>
                                <ul class="text-sm text-neutral-600 space-y-1 font-light list-disc list-inside">
                                    <li>Conducted market sizing and competitive analysis for an evolving market segment.</li>
                                    <li>Synthesized qualitative interview data into 5 key strategic pillars for client presentations.</li>
                                </ul>
                            </div>
                        </div>
                    </div>

                    <!-- Skills & Certs -->
                    <div class="grid grid-cols-2 gap-4 text-sm pt-4">
                        <div>
                            <span class="block font-medium text-neutral-800 mb-1">Analytical Frameworks</span>
                            <span class="text-neutral-500 font-light">MECE, SWOT, Porter's Five Forces, Financial Modeling, Market Sizing</span>
                        </div>
                        <div>
                            <span class="block font-medium text-neutral-800 mb-1">Certifications</span>
                            <span class="text-neutral-500 font-light">Advanced Competitive Strategy (Coursera), McKinsey Forward Program</span>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Section 3: Projects -->
        <section id="projects" class="scroll-mt-24 border-t border-neutral-200 pt-16">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
                <div class="md:col-span-1">
                    <h2 class="text-xs uppercase tracking-widest text-neutral-400 font-semibold sticky top-28">03 / Selected Case Studies</h2>
                </div>
                <div class="md:col-span-3 space-y-16">
                    
                    <!-- Project Item -->
                    <div class="group border-b border-neutral-100 pb-12">
                        <span class="text-xs font-mono text-neutral-400 block mb-2">MBA CAPSTONE PROJECT</span>
                        <h3 class="font-serif text-2xl text-neutral-900 group-hover:text-neutral-600 transition-colors mb-4">Streaming Ecosystems: Monetizing the Attention Economy</h3>
                        
                        <div class="space-y-4 my-6 text-sm text-neutral-600 font-light">
                            <p><strong>Objective:</strong> To address decelerating subscriber growth for a legacy media company migrating to premium streaming.</p>
                            <p><strong>Approach:</strong> Built a comprehensive matrix balancing customer acquisition costs (CAC) against dynamic ad-supported tiering structures.</p>
                            <p><strong>Key Insights & Outcomes:</strong> Identified that bundling niche content micro-networks reduced churn by 14%. The final strategic model was awarded 'Best Analysis' by an executive judging panel.</p>
                            <p><strong>Lessons Learned:</strong> Content library depth matters less than user habituation loops. Clear storytelling makes complex financial models digestible.</p>
                        </div>
                    </div>

                    <!-- Project Item 2 -->
                    <div class="group border-b border-neutral-100 pb-12">
                        <span class="text-xs font-mono text-neutral-400 block mb-2">INDUSTRY ANALYSIS</span>
                        <h3 class="font-serif text-2xl text-neutral-900 group-hover:text-neutral-600 transition-colors mb-4">Direct-to-Consumer Restructuring Case Study</h3>
                        
                        <div class="space-y-4 my-6 text-sm text-neutral-600 font-light">
                            <p><strong>Objective:</strong> Evaluate the post-pandemic supply chain vulnerability of digital-native fashion brands.</p>
                            <p><strong>Approach:</strong> Evaluated operational bottlenecks and built a pivot strategy focused on regional near-shoring.</p>
                            <p><strong>Key Insights:</strong> Over-reliance on centralized manufacturing created a single point of failure that localized hubs could offset with minimal capital expenditure impact.</p>
                        </div>
                    </div>

                </div>
            </div>
        </section>

        <!-- Section 4: Insights & Writing Portfolio -->
        <section id="insights" class="scroll-mt-24 border-t border-neutral-200 pt-16">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
                <div class="md:col-span-1">
                    <h2 class="text-xs uppercase tracking-widest text-neutral-400 font-semibold sticky top-28">04 / Insights & Essays</h2>
                </div>
                <div class="md:col-span-3 space-y-8">
                    
                    <!-- Article 1 -->
                    <article class="py-4 border-b border-neutral-100 flex justify-between items-baseline gap-4 group">
                        <div>
                            <span class="text-xs uppercase tracking-wider text-neutral-400 block mb-1">Strategy & Media</span>
                            <a href="#" class="font-serif text-lg text-neutral-900 group-hover:underline block">The Architecture of Attention: Lessons from Modern Media Ecosystems</a>
                            <p class="text-sm text-neutral-500 font-light mt-1">An essay exploring the economic convergence of subscription models and ad-funded environments.</p>
                        </div>
                        <span class="text-xs text-neutral-400 font-mono whitespace-nowrap">June 2026</span>
                    </article>

                    <!-- Article 2 -->
                    <article class="py-4 border-b border-neutral-100 flex justify-between items-baseline gap-4 group">
                        <div>
                            <span class="text-xs uppercase tracking-wider text-neutral-400 block mb-1">Productivity & Growth</span>
                            <a href="#" class="font-serif text-lg text-neutral-900 group-hover:underline block">Minto’s Pyramid Principle in Everyday Communication</a>
                            <p class="text-sm text-neutral-500 font-light mt-1">How structured logic structures thoughts, saves executive time, and refines prose.</p>
                        </div>
                        <span class="text-xs text-neutral-400 font-mono whitespace-nowrap">May 2026</span>
                    </article>

                </div>
            </div>
        </section>

        <!-- Section 5: Achievements -->
        <section id="achievements" class="scroll-mt-24 border-t border-neutral-200 pt-16">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
                <div class="md:col-span-1">
                    <h2 class="text-xs uppercase tracking-widest text-neutral-400 font-semibold sticky top-28">05 / Key Milestones</h2>
                </div>
                <div class="md:col-span-3">
                    <ul class="space-y-6 text-sm text-neutral-600 font-light">
                        <li class="flex items-start gap-4">
                            <span class="font-serif italic text-neutral-400">01</span>
                            <div>
                                <strong class="text-neutral-900 font-normal">Winner, National Case Competition</strong> — Developed a market entry strategy for an EV infrastructure client evaluated by corporate strategy leads.
                            </div>
                        </li>
                        <li class="flex items-start gap-4">
                            <span class="font-serif italic text-neutral-400">02</span>
                            <div>
                                <strong class="text-neutral-900 font-normal">Dean’s Honor List</strong> — Recognized for ranking in the top 5% of the MBA cohort consistently.
                            </div>
                        </li>
                    </ul>
                </div>
            </div>
        </section>

        <!-- Section 6 & 7: Now, Reading & Learning -->
        <section id="now" class="scroll-mt-24 border-t border-neutral-200 pt-16">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
                <div class="md:col-span-1">
                    <h2 class="text-xs uppercase tracking-widest text-neutral-400 font-semibold sticky top-28">06 / Now & Learning</h2>
                </div>
                <div class="md:col-span-3 grid grid-cols-1 md:grid-cols-2 gap-8 text-sm text-neutral-600 font-light">
                    <div class="space-y-4">
                        <h3 class="text-neutral-900 font-medium tracking-wide uppercase text-xs">Current Focus Area</h3>
                        <p>I am sharpening my quantitative data interpretation modules and studying global supply patterns in semiconductor development.</p>
                        <h3 class="text-neutral-900 font-medium tracking-wide uppercase text-xs pt-2">Skills in Progress</h3>
                        <p>Advanced Financial Modeling, Python for Data Analytics.</p>
                    </div>
                    <div class="space-y-4">
                        <h3 class="text-neutral-900 font-medium tracking-wide uppercase text-xs">On the Desk (Reading)</h3>
                        <ul class="space-y-2">
                            <li><em class="text-neutral-900">"Good Strategy/Bad Strategy"</em> — Richard Rumelt</li>
                            <li><em class="text-neutral-900">"The Minto Pyramid Principle"</em> — Barbara Minto</li>
                        </ul>
                        <h3 class="text-neutral-900 font-medium tracking-wide uppercase text-xs pt-2">Audio Rotation</h3>
                        <p>Acquired Podcast, McKinsey Podcast.</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- Section 8 & 9: Connect -->
        <section id="connect" class="scroll-mt-24 border-t border-neutral-200 pt-16 pb-12">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
                <div class="md:col-span-1">
                    <h2 class="text-xs uppercase tracking-widest text-neutral-400 font-semibold sticky top-28">07 / Connect</h2>
                </div>
                <div class="md:col-span-3 space-y-8">
                    <p class="font-serif text-xl text-neutral-800 font-light">
                        Let's exchange ideas or discuss strategy roles.
                    </p>
                    
                    <form class="space-y-4 max-w-xl">
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <input type="text" placeholder="Name" class="w-full bg-white border border-neutral-200 px-4 py-3 text-sm rounded-none focus:outline-none focus:border-neutral-900 placeholder-neutral-400 font-light transition-colors">
                            <input type="email" placeholder="Email" class="w-full bg-white border border-neutral-200 px-4 py-3 text-sm rounded-none focus:outline-none focus:border-neutral-900 placeholder-neutral-400 font-light transition-colors">
                        </div>
                        <textarea rows="4" placeholder="Message" class="w-full bg-white border border-neutral-200 px-4 py-3 text-sm rounded-none focus:outline-none focus:border-neutral-900 placeholder-neutral-400 font-light transition-colors"></textarea>
                        <button type="submit" class="w-full sm:w-auto px-8 py-3 bg-neutral-900 text-white text-xs uppercase tracking-widest hover:bg-neutral-800 transition-colors font-semibold">Send Message</button>
                    </form>

                    <div class="flex items-center space-x-6 text-sm text-neutral-400 pt-4">
                        <a href="#" class="hover:text-neutral-900 transition-colors">LinkedIn</a>
                        <span>•</span>
                        <a href="#" class="hover:text-neutral-900 transition-colors">Instagram</a>
                        <span>•</span>
                        <a href="mailto:shivani@example.com" class="hover:text-neutral-900 transition-colors">shivani@example.com</a>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <footer class="border-t border-neutral-200/60 py-8 bg-neutral-50 text-center text-xs text-neutral-400 font-light tracking-wide">
        &copy; 2026 Shivani Panchal. Grounded Thinking. Clear Storytelling.
    </footer>

</body>
</html>
