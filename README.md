# Dohyun-landing-page
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Turn Your App Idea Into a $30K/Month Cash Machine in 30 Days</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        html, body {
            overflow-x: hidden;
            font-family: 'Arial', sans-serif;
            line-height: 1.6;
            color: #e0e0e0;
            background: linear-gradient(135deg, #0f0f23 0%, #1a1a3a 50%, #2d2d5a 100%);
        }
        
        .container {
            width: 100%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        .hero-section {
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            background: linear-gradient(135deg, #1a1a3a 0%, #2d2d5a 50%, #3d3d7a 100%);
            position: relative;
        }
        
        .preheader {
            background: linear-gradient(90deg, #ff6b35, #ff8e53);
            color: #fff;
            padding: 8px 24px;
            border-radius: 25px;
            font-size: 14px;
            font-weight: bold;
            margin-bottom: 30px;
            text-transform: uppercase;
            letter-spacing: 1px;
        }
        
        .hero-headline {
            font-size: 3.5rem;
            font-weight: 900;
            line-height: 1.2;
            margin-bottom: 30px;
            background: linear-gradient(135deg, #ff6b35, #ffa726, #ffeb3b);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        
        .hero-subheader {
            font-size: 1.5rem;
            color: #b0b0b0;
            margin-bottom: 40px;
            max-width: 800px;
            line-height: 1.4;
        }
        
        .vsl-container {
            margin: 40px 0;
            position: relative;
            display: inline-block;
        }
        
        .vsl-icon {
            width: 300px;
            height: 200px;
            background: linear-gradient(135deg, #2d2d5a, #1a1a3a);
            border: 3px solid #ff6b35;
            border-radius: 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: all 0.3s ease;
            text-decoration: none;
            color: inherit;
        }
        
        .vsl-icon:hover {
            transform: scale(1.05);
            box-shadow: 0 10px 30px rgba(255, 107, 53, 0.3);
        }
        
        .play-button {
            width: 60px;
            height: 60px;
            background: linear-gradient(135deg, #ff6b35, #ff8e53);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 20px;
        }
        
        .play-button::before {
            content: '';
            width: 0;
            height: 0;
            border-left: 20px solid #fff;
            border-top: 12px solid transparent;
            border-bottom: 12px solid transparent;
            margin-left: 4px;
        }
        
        .vsl-text {
            color: #ff6b35;
            font-weight: bold;
            font-size: 16px;
            text-transform: uppercase;
            letter-spacing: 1px;
        }
        
        .cta-button {
            background: linear-gradient(135deg, #ff6b35, #ff8e53);
            color: #fff;
            padding: 18px 40px;
            border: none;
            border-radius: 8px;
            font-size: 18px;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            text-decoration: none;
            display: inline-block;
            margin-top: 30px;
            text-transform: uppercase;
            letter-spacing: 1px;
        }
        
        .cta-button:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 25px rgba(255, 107, 53, 0.4);
        }
        
        .section {
            padding: 80px 0;
            width: 100%;
        }
        
        .section:nth-child(even) {
            background: rgba(255, 255, 255, 0.02);
        }
        
        .section-headline {
            font-size: 2.5rem;
            font-weight: 800;
            text-align: center;
            margin-bottom: 50px;
            background: linear-gradient(135deg, #ff6b35, #ffa726);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        
        .content {
            font-size: 1.2rem;
            line-height: 1.8;
            max-width: 900px;
            margin: 0 auto;
        }
        
        .content p {
            margin-bottom: 25px;
        }
        
        .bullet-points {
            list-style: none;
            margin: 40px 0;
        }
        
        .bullet-points li {
            background: rgba(255, 107, 53, 0.1);
            padding: 20px;
            margin-bottom: 15px;
            border-left: 4px solid #ff6b35;
            border-radius: 8px;
            font-size: 1.1rem;
        }
        
        .highlight {
            background: linear-gradient(135deg, #ff6b35, #ffa726);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            font-weight: bold;
        }
        
        .price-section {
            background: linear-gradient(135deg, #1a1a3a, #2d2d5a);
            padding: 60px 40px;
            border-radius: 20px;
            margin: 40px 0;
            text-align: center;
            border: 2px solid #ff6b35;
        }
        
        .price {
            font-size: 3rem;
            font-weight: 900;
            color: #ff6b35;
            margin-bottom: 20px;
        }
        
        .guarantee {
            background: rgba(255, 107, 53, 0.1);
            padding: 30px;
            border-radius: 15px;
            margin: 40px 0;
            text-align: center;
            border: 2px dashed #ff6b35;
        }
        
        .faq-item {
            background: rgba(255, 255, 255, 0.05);
            padding: 25px;
            margin-bottom: 20px;
            border-radius: 10px;
            border-left: 4px solid #ff6b35;
        }
        
        .faq-question {
            font-size: 1.3rem;
            font-weight: bold;
            color: #ff6b35;
            margin-bottom: 15px;
        }
        
        .footer-cta {
            background: linear-gradient(135deg, #ff6b35, #ff8e53);
            padding: 60px 40px;
            text-align: center;
            margin-top: 80px;
        }
        
        .footer-cta h2 {
            color: #fff;
            font-size: 2.5rem;
            margin-bottom: 30px;
        }
        
        .urgency-text {
            background: rgba(255, 255, 255, 0.1);
            padding: 20px;
            border-radius: 10px;
            margin: 30px 0;
            border: 2px solid #ffa726;
        }
        
        @media (max-width: 1024px) {
            .hero-headline {
                font-size: 2.8rem;
            }
            .section-headline {
                font-size: 2rem;
            }
            .vsl-icon {
                width: 250px;
                height: 170px;
            }
        }
        
        @media (max-width: 768px) {
            .container {
                padding: 0 15px;
            }
            .hero-headline {
                font-size: 2.2rem;
            }
            .hero-subheader {
                font-size: 1.2rem;
            }
            .section {
                padding: 50px 0;
            }
            .section-headline {
                font-size: 1.8rem;
            }
            .content {
                font-size: 1.1rem;
            }
            .vsl-icon {
                width: 200px;
                height: 140px;
            }
            .price {
                font-size: 2.2rem;
            }
            .cta-button {
                padding: 15px 30px;
                font-size: 16px;
            }
        }
        
        @media (max-width: 480px) {
            .hero-headline {
                font-size: 1.8rem;
            }
            .hero-subheader {
                font-size: 1rem;
            }
            .price-section {
                padding: 40px 20px;
            }
            .footer-cta {
                padding: 40px 20px;
            }
            .footer-cta h2 {
                font-size: 2rem;
            }
        }
        
        img, video, iframe {
            max-width: 100%;
            height: auto;
        }
    </style>
</head>
<body>

<!-- HERO SECTION -->
<section class="hero-section">
    <div class="container">
        <div class="preheader">
            For Aspiring App Builders & Side-Hustle Seekers
        </div>
        
        <h1 class="hero-headline">
            Turn Your App Idea Into a $30K/Month Cash Machine in 30 Days
        </h1>
        
        <p class="hero-subheader">
            Get personal guidance from someone who's built 13+ apps (4 of them hit $1K+/month) without needing to code, hire expensive developers, or waste months on generic tutorials that leave you stuck
        </p>
        
        <div class="vsl-container">
            <a href="https://docs.google.com/document/d/16BGvfUQ2HCK-Ro2146yZTtvY6K5NR3nWXXyGy-U4xb8/edit?usp=sharing" class="vsl-icon" target="_blank">
                <div style="text-align: center;">
                    <div class="play-button"></div>
                    <div class="vsl-text">Click Here To See The:<br>VSL I WROTE FOR YOU</div>
                </div>
            </a>
        </div>
        
        <a href="#offer" class="cta-button">Get Personal Coaching Now</a>
    </div>
</section>

<!-- PROBLEM IDENTIFICATION -->
<section class="section">
    <div class="container">
        <h2 class="section-headline">
            Why Most People Never Get Their App Off The Ground (And Stay Broke)
        </h2>
        
        <div class="content">
            <p>You've got the idea...</p>
            
            <p>Maybe you've even sketched it out on napkins during lunch breaks, dreaming about the day you'll finally build something that makes real money.</p>
            
            <p>But here's what happens next...</p>
            
            <p><strong>You start researching.</strong> You watch YouTube tutorials that promise to teach you "everything." You buy courses that cost $497 but feel like Wikipedia articles. You scroll through endless Reddit threads where people argue about which programming language is "best."</p>
            
            <p><strong>Months pass.</strong> You're still stuck in tutorial hell, switching between Flutter and React Native, wondering if you picked the wrong tech stack.</p>
            
            <p><strong>Your friends start asking:</strong> "Hey, what happened to that app you were building?" And you mumble something about "still working on it" while dying inside.</p>
            
            <p>Meanwhile...</p>
            
            <p>Other people with worse ideas are making <span class="highlight">$5K, $15K, even $30K per month</span> from their apps.</p>
            
            <p>What's the difference?</p>
            
            <p>They had someone who'd already made every mistake, failed spectacularly, and figured out what actually works...</p>
            
            <p>Someone who could save them from wasting 2 years in the "learning phase" that never ends.</p>
            
            <p>Someone who could show them the <strong>exact path</strong> from idea to paying customers.</p>
        </div>
    </div>
</section>

<!-- ORIGIN STORY -->
<section class="section">
    <div class="container">
        <h2 class="section-headline">
            How A "Normal Guy" Cracked The Code After 13 Failed Attempts
        </h2>
        
        <div class="content">
            <p>Three years ago, I was you.</p>
            
            <p>Sitting in my apartment at 2 AM, surrounded by energy drink cans and half-finished code, wondering if I was delusional for thinking I could build something people would actually pay for.</p>
            
            <p>I'd tried everything...</p>
            
            <p><strong>Bootcamps that taught me to code but not to ship.</strong></p>
            
            <p><strong>Business books that were 90% theory, 10% actionable advice.</strong></p>
            
            <p><strong>Forums where "experts" gave contradictory advice and disappeared when you needed help.</strong></p>
            
            <p>I built 9 apps that got exactly zero users.</p>
            
            <p>I was about to quit and go back to my day job when something shifted...</p>
            
            <p>Instead of trying to build the "perfect" app, I decided to build the <strong>simplest possible version</strong> of my idea and get it in front of real people immediately.</p>
            
            <p>Instead of waiting for organic traffic that never came, I started posting about my building process on social media.</p>
            
            <p>Instead of trying to figure everything out alone, I started documenting my failures and asking for feedback openly.</p>
            
            <p>App #10 made $347 in its first month.</p>
            
            <p>App #11 hit $1,200.</p>
            
            <p>App #12 peaked at $2,800/month.</p>
            
            <p>App #13? That one changed everything. It hit $8,000 in month three and kept growing.</p>
            
            <p>But here's the thing...</p>
            
            <p>I'm not a genius. I'm not a millionaire guru. I'm just a normal guy who figured out the <span class="highlight">exact sequence of steps</span> that takes you from "I have an idea" to "I have paying customers."</p>
            
            <p>And now I want to show you exactly how to skip the 2-year learning curve I went through.</p>
        </div>
    </div>
</section>

<!-- SOLUTION REVELATION -->
<section class="section">
    <div class="container">
        <h2 class="section-headline">
            The "Build + Market" Method That Turns Ideas Into Income
        </h2>
        
        <div class="content">
            <p>Here's what I learned after building 13+ apps:</p>
            
            <p><strong>90% of people focus on the wrong things.</strong></p>
            
            <p>They obsess over which framework to use. They spend months perfecting features no one will use. They launch in silence and wonder why no one notices.</p>
            
            <p>The people making real money do something completely different...</p>
            
            <p>They follow what I call the <span class="highlight">"Build + Market" Method:</span></p>
            
            <ul class="bullet-points">
                <li><strong>Phase 1: Idea Validation</strong> → Test your concept with real people before writing a single line of code, so you know people will actually pay for it</li>
                
                <li><strong>Phase 2: MVP Building</strong> → Build the simplest version that solves the core problem, using tools that get you to market in weeks (not months), so you start getting feedback immediately</li>
                
                <li><strong>Phase 3: Social Media Traction</strong> → Document your building journey publicly, turning your process into content that attracts your ideal users, so customers find you before you even launch</li>
                
                <li><strong>Phase 4: Launch & Scale</strong> → Release strategically with an audience already waiting, then iterate based on real user feedback, so you're growing revenue from day one</li>
            </ul>
            
            <p>This isn't theory.</p>
            
            <p>This is the exact playbook that took my apps from zero users to thousands of paying customers.</p>
            
            <p>And when you follow this method step-by-step, with someone guiding you through each phase...</p>
            
            <p>You skip the years of trial and error.</p>
            
            <p>You avoid the common mistakes that kill most apps before they launch.</p>
            
            <p>You build something people actually want to buy.</p>
        </div>
    </div>
</section>

<!-- PRODUCT INTRODUCTION -->
<section class="section">
    <div class="container">
        <h2 class="section-headline">
            Introducing Personal App Building Coaching
        </h2>
        
        <div class="content">
            <p>Look, I could package this into another generic course...</p>
            
            <p>But courses don't work for most people.</p>
            
            <p>You need someone who can look at YOUR specific idea, YOUR unique situation, and give you personalized advice that actually applies to what you're building.</p>
            
            <p>Someone who's been where you are and can guide you through the inevitable roadblocks.</p>
            
            <p>Someone you can message at 11 PM when you're stuck and don't know what to do next.</p>
            
            <p>That's why I created <span class="highlight">Personal App Building Coaching</span> – direct, one-on-one guidance that gets you from idea to income faster than trying to figure it out alone.</p>
            
            <ul class="bullet-points">
                <li><strong>Unlimited Discord Access</strong> → Ask me anything, anytime. Get unstuck immediately instead of spending days researching solutions that might not even work for your specific situation</li>
                
                <li><strong>Live Strategy Calls</strong> → Deep-dive sessions where we map out your exact next steps, review your progress, and troubleshoot any challenges, so you always know what to focus on</li>
                
                <li><strong>Real-World Experience</strong> → Learn from someone who's actually done it, not someone who teaches theory. I've made every mistake so you don't have to</li>
                
                <li><strong>Personalized Roadmap</strong> → Get a custom plan based on your idea, skills, and timeline. No generic advice that doesn't apply to your situation</li>
            </ul>
            
            <p>This isn't about learning to code (though I'll help if you want to).</p>
            
            <p>This isn't about becoming a marketing expert (though you'll learn what works).</p>
            
            <p>This is about taking your idea and turning it into something that makes you money.</p>
        </div>
    </div>
</section>

<!-- OFFER STRUCTURE -->
<section class="section" id="offer">
    <div class="container">
        <h2 class="section-headline">
            Choose Your Path To App Success
        </h2>
        
        <div class="content">
            <div class="price-section">
                <h3 style="color: #ff6b35; font-size: 2rem; margin-bottom: 30px;">One-Off Deep Dive Call</h3>
                <div class="price">$299</div>
                <p style="font-size: 1.2rem; margin-bottom: 30px;">Perfect if you need clarity on your idea, want to validate your concept, or need help getting unstuck on a specific challenge.</p>
                
                <ul class="bullet-points" style="text-align: left;">
                    <li>1 hour of personalized strategy and guidance</li>
                    <li>Custom action plan for your specific app idea</li>
                    <li>Recording of our call for reference</li>
                    <li>Follow-up resources and tools</li>
                </ul>
                
                <a href="#" class="cta-button">Book Your Deep Dive Call</a>
            </div>
            
            <div class="price-section" style="border-color: #ffa726; background: linear-gradient(135deg, #2d2d5a, #3d3d7a);">
                <div style="background: #ffa726; color: #000; padding: 10px; border-radius: 25px; font-weight: bold; margin-bottom: 20px; display: inline-block;">MOST POPULAR</div>
                <h3 style="color: #ffa726; font-size: 2rem; margin-bottom: 30px;">Monthly Coaching Program</h3>
                <div class="price" style="color: #ffa726;">$499/month</div>
                <p style="font-size: 1.2rem; margin-bottom: 30px;">For serious builders who want ongoing support, accountability, and guidance through the entire process.</p>
                
                <ul class="bullet-points" style="text-align: left;">
                    <li>4 live coaching calls per month (1 per week)</li>
                    <li>Unlimited Discord messaging and support</li>
                    <li>Custom roadmap and milestone tracking</li>
                    <li>Direct feedback on your app and marketing</li>
                    <li>Access to all resources and tools</li>
                    <li>Cancel anytime</li>
                </ul>
                
                <a href="#" class="cta-button" style="background: linear-gradient(135deg, #ffa726, #ffeb3b);">Start Monthly Coaching</a>
            </div>
            
            <div class="guarantee">
                <h3 style="color: #ff6b35; font-size: 1.5rem; margin-bottom: 20px;">100% Satisfaction Guarantee</h3>
                <p>If you're not completely satisfied with your coaching session or first month, I'll refund every penny. No questions asked. I'm that confident this will help you make real progress on your app.</p>
            </div>
            
            <div class="urgency-text">
                <h3 style="color: #ffa726; margin-bottom: 15px;">Why You Need To Act Now</h3>
                <p>I only take on a limited number of coaching clients each month to ensure everyone gets the attention they deserve. Once my calendar fills up, there's a waiting list.</p>
                <p><strong>More importantly:</strong> Every day you wait is another day your competitors are building, launching, and capturing market share that could be yours.</p>
            </div>
            
            <div style="text-align: center; margin-top: 40px;">
                <a href="#" class="cta-button" style="font-size: 20px; padding: 20px 50px;">Choose Your Coaching Option Now</a>
            </div>
        </div>
    </div>
</section>

<!-- FAQ SECTION -->
<section class="section">
    <div class="container">
        <h2 class="section-headline">
            Your Questions Answered
        </h2>
        
        <div class="content">
            <div class="faq-item">
                <div class="faq-question">I don't know how to code. Can you still help me?</div>
                <p>Absolutely. Some of my most successful clients started with zero coding knowledge. I'll show you no-code and low-code tools that let you build real apps without writing a single line of code. Plus, I'll teach you when it makes sense to code vs when to use tools.</p>
            </div>
            
            <div class="faq-item">
                <div class="faq-question">What if my app idea is bad?</div>
                <p>That's exactly why you need coaching. I'll help you validate your idea before you waste time building something no one wants. And if your current idea won't work, I'll help you find one that will. Bad ideas are just stepping stones to good ones.</p>
            </div>
            
            <div class="faq-item">
                <div class="faq-question">I don't have much time. Will this work for me?</div>
                <p>Perfect. Most of my clients are busy people with jobs, families, and responsibilities. I'll show you how to make progress in 1-2 hours per day. The key is working smart, not just hard. We'll focus on the 20% of activities that drive 80% of results.</p>
            </div>
            
            <div class="faq-item">
                <div class="faq-question">What if I'm not tech-savvy?</div>
                <p>Even better. Being too technical can actually hurt you because you overthink everything. I'll teach you to think like a user, not a developer. Some of my most successful clients are the least technical because they focus on solving problems, not showing off their coding skills.</p>
            </div>
            
            <div class="faq-item">
                <div class="faq-question">How is this different from online courses?</div>
                <p>Courses give you generic information. Coaching gives you personalized solutions. When you get stuck (and you will), I'm there to help you through it. When you need to make a decision, I help you choose the right path for YOUR situation. You're not just buying information – you're getting a guide.</p>
            </div>
            
            <div class="faq-item">
                <div class="faq-question">What if I don't make money from my app?</div>
                <p>Then we haven't done our job. My goal isn't to teach you theory – it's to help you build something that generates real revenue. If we validate your idea properly and execute the strategy, you'll make money. And with the 100% guarantee, you risk nothing to find out.</p>
            </div>
            
            <div style="text-align: center; margin-top: 50px;">
                <a href="#" class="cta-button">Stop Overthinking – Start Building</a>
            </div>
        </div>
    </div>
</section>

<!-- FOOTER CTA -->
<section class="footer-cta">
    <div class="container">
        <h2>Your App Success Story Starts Now</h2>
        
        <p style="font-size: 1.3rem; margin-bottom: 30px; color: #fff;">
            Six months from now, you'll either be making money from your app... or you'll still be stuck in the same place, wishing you had started today.
        </p>
        
        <p style="font-size: 1.1rem; margin-bottom: 40px; color: #fff;">
            The choice is yours.
        </p>
        
        <a href="#offer" class="cta-button" style="background: #fff; color: #ff6b35; font-size: 18px;">Get Personal Coaching Now</a>
        
        <p style="font-size: 14px; margin-top: 30px; color: #ffccb3;">
            Remember: 100% satisfaction guaranteed. Your success is my success.
        </p>
    </div>
</section>

</body>
</html>
