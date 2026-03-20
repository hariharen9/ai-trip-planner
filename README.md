# 🌴 AI Trip Planner, LITERALLY!

> **Stop paying for generic trip planning apps. Stop reading 10 different blogs just to make an itinerary.**

### 🧩 The Problem with AI Travel Planners
Most AI travel planners on the internet are either paid wrappers over a basic ChatGPT API (yielding generic plans) or simple chat scripts that spit out unformatted, hard-to-read walls of text.

### ⚡ The Template-First Advantage
Instead of building a standalone app, this repository provides **logic-packed HTML templates**. These templates act as highly rigid "Few-Shot Prompts". 

By feeding one of these HTML files *directly* into an advanced conversational AI (like Claude 4.6 Sonnet+ or Gemini 3 Pro+) along with your specific trip details, the AI doesn't just write an itinerary—it codes a **fully functional, personalized mini web-app** exclusively for your trip.

- **Zero Infrastructure & 100% Free**: No subscriptions or app downloads. Just you, a free AI model, and an HTML file.
- **Embedded Logic**: The AI organically inherits the Javascript cost calculators, dark mode toggles, and PDF generation logic, inserting your data into a fully working UI.
- **Deep Personalization**: You get a stunning interface with real Google Maps Place URLs/IDs, hyper-tailored to your exact vibe, dietary restrictions, and group size.

---

## What's in these HTML files?
Each provided HTML file is a masterclass in UI and logic, featuring:

- **Granular Timelines**: Full day-by-day itineraries with exact transport, activity, and food slots.
- **Dynamic Cost Calculator**: Auto-adjusts pricing based on group size, chosen transport, and budget levels.
- **Pre-Booked Expense Toggle**: Deducts already paid items (e.g., flights, hotels) from the grand total natively.
- **Integrated Google Maps**: Real, clickable Place URLs for instant routing.
- **Aesthetics & Utility**: Dark mode switch built-in, plus a seamless 1-click PDF Maker for offline printing.
- **Local Intelligence**: Dedicated sections for crucial travel tips and geographical warnings.

---

## The Generation Workflow

### Step 1 — Choose Your AI Engine
For the best UI generation and adherence to the template, use **Claude 4.6 Sonnet+**, **Gemini 3 Pro+**, or **ChatGPT-5**. __**Do not use lower-tier or basic models; their context windows are too small to retain the underlying CSS/JS logic.**__

### Step 2 — Feed the Template
Upload `TEMPLATE.html` (the master framework built specifically for this workflow) directly into your chosen AI chat. You can also upload any of the example itineraries from the `itineraries/` folder (e.g., `itineraries/India/banglore.html`) if you prefer.

### Step 3 — Choose Your Prompt Level & Ask AI

Depending on how much control you want over the final output, choose one of the prompt tiers below. Copy the prompt, fill in your details, and send it to the AI along with the attached HTML file.

#### 🥉 Level 1: The "Quick & Dirty" (Basic)
*Best for: When you just want a decent itinerary instantly without overthinking it.*
```text
I am attaching an HTML itinerary template. Keep the exact same HTML code, design, CSS & functionality. Replace ONLY the content to make a new itinerary for:

Destination: [e.g., Chennai], Trip length: [e.g., 3 days] Group: [e.g., Couples]

Use real Google Maps Place IDs for all locations. Ensure logical travel times between spots.
```

#### 🥈 Level 2: The "Planner" (Detailed)
*Best for: When you know your exact dates, hotel, and preferences, and want precise logistics.*
```text
I am attaching an HTML itinerary template. It features a day-by-day plan, cost calculator, Google Maps links, and PDF export. Please generate the EXACT same HTML structure for:

City/Destination: [e.g. Coorg, Karnataka]
Dates: [e.g. April 12–14]
Number of people: [e.g. 4]
Hotel name/Area: [e.g. Taj Madikeri Resort]
Transport mode: [e.g. rented scooters / hired cab / own car]
Budget default: [Budget / Comfortable]
Group vibe: [Friends - late nights / Family - relaxed / Couples - romantic]

Special requests:
- [e.g. We want to do Dubare Elephant Camp on Day 1]
- [e.g. Need 100% vegetarian food]

Keep all CSS classes, calculator logic, and UI components identical. Just replace the specific content with [City] content. Make sure all restaurant recommendations actually exist. Use real Google Maps Place URLs/IDs.
```

#### 🥇 Level 3: The "God-Tier" (Hyper-Specific)
*Best for: Yielding the absolute best, highly-calibrated, flawless trip itineraries tailored to atomic, microscopic preferences.*
```text
Act as a world-class travel planner and local destination expert. I am attaching an HTML itinerary template. You must retain the EXACT SAME HTML/CSS layout, dark mode, offline PDF export, and embedded JS cost calculator logic. DO NOT change the CSS variables or class names. You will ONLY replace the textual, geographical, and cost data to build a meticulous itinerary for:

**[CORE DETAILS]**
- Destination: [e.g., Bali, Indonesia]
- Dates & Timing: [e.g., Arriving Oct 10 at 10 AM, Leaving Oct 16 at 8 PM]
- Group Size & Demographics: [e.g., 2 adults in late 20s, 1 toddler (3yo)]
- Accommodation Hubs: [e.g., Base camp in Ubud for days 1-3, Canggu for days 4-6]
- Primary Transport: [e.g., Grab/Gojek for short trips, private driver for day tours]

**[THE VIBE & PACING]**
- Pacing: [e.g., Slow mornings, strictly 1 major activity per day, back to hotel by 9 PM]
- Dining Preferences: [e.g., Specialty coffee shops for breakfast, local street food for lunch, upscale/aesthetic dining for dinner. Must have vegan options.]
- Atmosphere Focus: [e.g., Aesthetic, offbeat, not too crowded, culturally rich]

**[HARD CONSTRAINTS]**
- Mandatory: [e.g., Must include a visit to the Monkey Forest, but skip the rice terraces]
- Budgets: [e.g., Dinner budgets should not exceed $40/person. Total trip budget under $1500]

**[INSTRUCTIONS FOR HTML GENERATION]**
1. **Logistics Priority**: Ensure travel times between locations are highly realistic based on local traffic. Add appropriate buffer margins for rest, check-ins, and travel.
2. **Real Data Verification**: NO hallucinated locations. Ensure all recommended restaurants, cafes, and spots are currently open and highly rated.
3. **Google Maps Integration**: Fetch and embed accurate Google Maps Place URLs for EVERY single valid location mentioned (hotels, cafes, attractions).
4. **Pricing Calibrations**: Adapt the transport and activity cost breakdowns in the cost-calculator to closely match the real-world local costs.
5. **Pro-Tips Context**: In the "Tips" tags, add hyper-local, non-obvious advice (e.g., "Use Cash here," "Scam warning for this area," "Pre-book 2 weeks ahead").
```

### Step 4 — Run the Generation
Hit enter. The AI will parse the entire HTML layout and logic. Over the next minute, it will:
- Research deep geographical data for your newly chosen destination.
- Substitute transport cost variables with region-specific inflation and estimates.
- Fetch current, real-world Google Maps Place links for the new spots.
- Sequence a flawless, optimized route to minimize travel backtracking.

### Step 5 — Iterative Review
Do not blind-trust the AI's first draft. Review the output and intuitively prompt it to polish the rough edges:
- **Pacing**: *"Day 2 looks too packed. Give us 2 hours for lunch and cut one sunset point."*
- **Verifications**: *"I just checked, XYZ Cafe is permanently closed. Replace it with a nearby alternative."*
- **Cost**: *"The cab estimate seems low for this region. Recalculate transport costs at ₹25/km."*

### Step 6 — Deploy and Travel
Once the LLM outputs the final iteration, simply copy the code block and save it as an `.html` file (e.g., `bali_trip.html`). Open it seamlessly in Chrome, Safari, or on your phone. Better yet, deploy it for free via Netlify or Vercel and send the live link to your travel group!

---

## 🧠 Prompt Tips
Maximize the power of your itinerary by telling the AI exactly what you *don't* want, as much as what you *do* want.

* **Be ruthless about inclusions**: Don't just say "sightseeing." Say, *"We absolutely want to do white-water rafting around 11 AM on Friday."*
* **Be clear about exclusions**: *"No trekking above moderate difficulty,"* *"Skip entirely any tourist traps,"* or *"No non-veg restaurants."*
* **Define the psychological vibe**: *"We are 5 college friends, budget-conscious. We wake up late and want to drink/chill in the evenings."* vs *"Family trip with elderly parents—absolutely nothing strenuous, strictly cabs."*
* **Define mobility**: Telling the AI you are using a "Rented Scooter" completely changes how it calculates travel times, parking realities, and costs compared to a "Hired Cab".

---

## The Verification Checklist
While the LLM handles 90% of the logistics natively, AI knowledge models have cutoffs. Always manually cross-verify:

| Verification Target | Why it matters |
|---|---|
| **Venue Status** | AI knowledge cuts off. Verify restaurants are permanently open via recent Google reviews. |
| **Pricing Shifts** | Prices surge by season. Override AI hotel & flight price estimates using live data from RedBus/MakeMyTrip. |
| **Road Status** | AI might route you through a blocked mountain pass. Check live Google Maps routes for realistic detours. |
| **Activity Difficulty** | AI might list a "casual 2km walk" that is actually a steep, treacherous trail. Cross-check AllTrails. |

## 🧾 Pre-Trip Departure Protocol
- [ ] Verified all venues exist and are actually currently open.
- [ ] Synced the HTML calculator's pre-booked inputs with actual receipts.
- [ ] Downloaded an offline Google Map area for the destination.
- [ ] Noted which specific checkpoints require physical cash (zero UPI zones).
- [ ] Exported the aesthetic PDF via the itinerary button and saved to local files.
- [ ] Forwarded the final HTML link to all trip members. Let's go! 🌴

---