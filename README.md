# Schema sandbox

A free tool from the Nofollow East Lab. Analyze a page's structured data and build JSON-LD markup.

**Status:** v1

## What it does
- **Analyze a page:** paste a page's HTML. It lists existing JSON-LD (and flags JSON it can't read), shows what the page contains (headline, description, image, date, author, question headings, price) and suggests markup to add, and explains which signals it found. Local business signals (phone, street address, opening hours, food words) lead to a LocalBusiness or Restaurant suggestion. Product is suggested only when there is shopping language such as "add to cart", so a restaurant menu with prices is not treated as a product page.
- **Build markup:** Article, FAQPage, Product, Organization or LocalBusiness (including Restaurant, cafe, bar, bakery and store types). Fill in fields, get a ready-to-paste JSON-LD block, a checklist of needed and recommended fields, and a "what a machine reads" view.
- "Start building from this page" carries what it found into the builder.

## Honest limits
- It checks structure and common recommended fields. It cannot tell you whether any search engine or AI will use your markup. Use Google's Rich Results Test for eligibility.
- Google has removed FAQ rich results from Search, so FAQPage markup has no visible effect there. The tool says so.
- Pages can't be fetched directly because browsers block cross-site requests, so you paste the HTML.
- Only add markup that matches what is visible on the page.

## Privacy
Runs in your browser. Nothing is sent anywhere. No keys.

## Run locally
No build step. Open `index.html` in a browser.

## License
MIT
