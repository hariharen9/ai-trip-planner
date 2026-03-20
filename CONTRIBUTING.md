# Contributing to AI Trip Planner

We love it when you share your own beautifully generated itineraries or improve the existing master `TEMPLATE.html`!

## How to Contribute

1. **Fork the repository** to your own GitHub account.
2. **Create a new branch** for your feature or itinerary (e.g., `git checkout -b feature/new-city-itinerary`).
3. **Make your changes**. If you are adding a new city, please place the generated itinerary in the `itineraries/<Country>/` hierarchy (e.g., `itineraries/Japan/tokyo.html`). If modifying the master template, ensure:
   - It follows the same extreme structural rigor as the existing files.
   - All AI instructions (the `<!-- 🧠 AI INSTRUCTION: ... -->` tags) are kept intact if you are updating the master template.
   - You have tested it against a modern LLM (Claude 4.6 Sonnet+, GPT-4o, Gemini Advanced, etc.) and it generates successfully.
4. **Commit your changes**: `git commit -m 'Add some feature/Add new city itinerary'`
5. **Push to the branch**: `git push origin feature/new-city-itinerary`
6. **Submit a Pull Request**. Describe exactly what your itinerary adds or fixes along with a screenshot of the output.

## Bug Reports & Feature Requests

If you find a bug in the Javascript (like the cost calculator, PDF export) or the CSS, please open an **Issue** on GitHub. Provide details on which template you were using and what went wrong.

Thank you for helping make AI travel planning better for everyone!
