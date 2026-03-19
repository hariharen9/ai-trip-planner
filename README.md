# 🌴 AI Trip Planner, Literally!

> Use these as templates and provide them to AI tools like Gemini/Claude/ChatGPT and prompt it, Get the best trip itenary for your trip, Completely Free!
---

## 📁 What's in this?

These HTML files contains:

- Full day-by-day itinerary with timed slots, transport, and food stops
- Smart cost calculator (group size, transport logic, budget/comfortable modes)
- Pre-booked items (bus, hotel) — toggleable and editable
- Google Maps links for every place (clickable, real Place IDs)
- Dark mode toggle - Just for the sake of it
- PDF export (prints only the itinerary, no junk)
- Essential tips section
- Budget vs Comfortable modes and estimates

---

## 🚀 How to Generate

### Step 1 — Open Claude or Gemini or Chatgpt

Use Claude Sonnet or above. Gemini 3 flash or above ( Pro is recommended ). Don't use basic/low end models — they won't have enough context window or quality for this.

### Step 2 — Upload the HTML file

Attach any of the HTML files directly in the chat.

### Step 3 — Send this example prompt (fill in the blanks)

```
I am attaching an HTML itinerary I made for [x city]. 
It has a full timed day-by-day plan, cost calculator, 
Google Maps links, dark mode, and PDF export.

Please create the EXACT same HTML for:

City/Destination: [e.g. Coorg, Karnataka]
Trip dates: [e.g. April 12–14]
Number of people: [e.g. 4]
Hotel name: [e.g. Taj Madikeri Resort]
Return by: [e.g. April 14, 8 PM bus/train/flight]
Transport mode: [e.g. rented scooters / hired cab / own car]
Budget preference default: [Budget / Comfortable]
Category: Friends / Family / Couples

Special requests:
- [e.g. We want to do Dubare Elephant Camp on Day 1]
- [e.g. One person is vegetarian]
- [e.g. We have a 6-year-old kid]

Keep everything identical — same design, same sections, 
same calculator logic, same PDF export. 
Just replace all Gokarna-specific content with [City] content.
Use real Google Maps Place IDs for every location.
```

### Step 4 — Let it generate

It will take few minutes. The AI will:
- Research the destination
- Pull real restaurant/attraction names
- Find Google Maps Place IDs
- Adapt the scooter/cab/walk logic
- Set correct pricing for that region
- Fill all x days with timed slots

### Step 5 — Review and correct

Read through the output. Common things to verify:
- Are the restaurants actually open / still exist? (Search them quickly, AI has knowledge cutoff days)
- Are the timings realistic for that destination's distances?
- Is the scooter vs cab recommendation right for that terrain?
- Are the prices roughly accurate for that city?

Tell the AI to fix anything wrong. Example:
> *"XYZ Cafe is permanently closed. Replace it with something nearby."*
> *"Day 2 is too packed. Add 30 mins buffer after the waterfall visit."*

### Step 6 — Download and use

Save the final HTML file. Open it in any browser. Use the PDF export button to save a clean printable version before the trip.
Or you can even freely host them in netlify/vercel and check them out anytime.

---

## 🧠 Prompt Tips for Better Output

### Be specific about your must-dos
Don't just say "sightseeing". Say:
> *"We specifically want to do white water rafting on Day 1 and Abbey Falls on Day 2 morning."*

The more specific your input, the more the AI can plan logistics around it.

### Mention what you DON'T want
> *"We don't want anything too adventurous — no trekking."*
> *"Skip the touristy main market, we prefer local areas."*
> *"No non-veg restaurants."*

### Tell it about your group
> *"We are 5 college friends, budget-conscious, want to drink and chill in the evenings."*
> *"Family trip with elderly parents — nothing strenuous."*
> *"Couple trip — romantic dinner suggestions preferred."*

### Mention your transport clearly
This changes everything about the plan:
- **Rented scooter** → flexible, can reach offbeat spots, cheaper
- **Hired cab with driver** → more comfortable, fixed cost, driver knows routes
- **Own car** → fully flexible, parking needs to be considered
- **Public transport only** → heavily constrains the plan, say this upfront

---

## 💡 What the AI Does Well

- Timing and sequencing (what to do in what order to minimize travel)
- Local food recommendations with meal context (breakfast/lunch/dinner)
- Practical warnings (carry cash, network issues, what to wear)
- Trek and activity tips (start times, difficulty, what to carry)
- Cost estimates calibrated to Indian travel prices
- Group-size-aware splitting of shared costs

---

## ⚠️ What to Always Double-Check Manually

| Thing | Why |
|---|---|
| Restaurant still open? | AI knowledge has a cutoff — places close |
| Hotel pricing | Varies by season, check actual booking price |
| Bus/train timings | Verify on RedBus / IRCTC / MakeMyTrip |
| Trek difficulty | Read recent reviews on AllTrails or TripAdvisor |
| Entry fees | Government sites change fees often |
| Road conditions | Check recent Google Maps reviews for that route |

## 🧾 Quick Checklist Before Every Trip

Use this after generating your itinerary:

- [ ] Verified all restaurants are currently open (Google Maps)
- [ ] Checked hotel booking price matches calculator input
- [ ] Downloaded offline Google Maps for the destination
- [ ] Noted which spots need cash (no UPI)
- [ ] Exported PDF — saved on phone before leaving
- [ ] Shared itinerary HTML with group members
- [ ] Checked weather forecast for travel dates
- [ ] Verified bus/train timings on actual booking platform

---