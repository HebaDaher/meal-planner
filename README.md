# Meal Planner & Ingredient Checker

**A mobile-first web app for people with food allergies or diabetes, and for parents of children with allergies.** It checks real packaged food against a personal profile and plans safe meals for the week.

Built for the Human–Computer Interaction (HCI) course project (Group 6). The design came from the group's Figma high-fidelity prototype, and the working website was built by Heba Daher.

**Live website:** https://hebadaher.github.io/meal-planner/

## What it does

- **Sign up and create a profile:** list allergens with a severity level, or set a sugar limit per serving.
- **Check real packaged food** in three ways:
  - scan the barcode with the phone camera (looked up in the [Open Food Facts](https://world.openfoodfacts.org) database)
  - photograph the ingredient label (text is read on the device with OCR)
  - type the ingredients

  Each result is **Safe / Not safe / Uncertain**, with the reason. Every result is also cross-checked against the product's listed allergens.
- **Find recipes that fit the profile**, with suggested sugar swaps.
- **Plan the week:** a weekly meal plan with a shopping list.

## How it works

| Part | Details |
|---|---|
| Front end | A single `index.html`: HTML, CSS and plain JavaScript, hosted on GitHub Pages |
| Barcode scanning | `html5-qrcode` with the phone camera |
| Label reading | Tesseract OCR, running in the browser so photos never leave the device |
| Product data | Open Food Facts API, plus a built-in list of 500 real products sold in the UAE, Saudi Arabia and the UK (`products.json`) |
| Built-in list | Rebuilt by a GitHub Actions workflow ([`products.yml`](.github/workflows/products.yml)) that runs [`scripts/build-products.mjs`](scripts/build-products.mjs) |
| Usability data | Google Apps Script ([`Code.gs`](Code.gs)) writes consented session data to a Google Sheet |

### Testing the safety checks

Safety is the most important goal, because a wrong "Safe" result could hurt someone. To test it, [`test-products.json`](test-products.json) stores the expected result for each of the 500 built-in products under five test profiles: tree nuts, peanut, milk, gluten, and diabetes with a 10 g sugar limit. [`scripts/expected.mjs`](scripts/expected.mjs) re-runs the app's own checking code, taken straight from `index.html`, and reports every result that changed:

```bash
node scripts/expected.mjs
```

## Usability evaluation

With the visitor's consent, the site records time spent, time per activity and taps, and sends them to a Google Sheet. The sheet measures the team's seven usability goals:

1. **Effectiveness:** set up an allergy or diabetes profile in under 5 minutes
2. **Efficiency:** scan a product and see its result in under 15 seconds
3. **Safety:** label unsafe and safe products correctly every time
4. **Error tolerance:** recover from a failed scan in under 30 seconds
5. **Easy to learn:** complete the core features on the first attempt without help
6. **Satisfaction:** an average rating of 4 out of 5
7. **Adoption:** users say they would use it weekly

## Run it locally

No build step is needed. Serve the folder with any static server and open it in a browser (camera access needs `localhost` or HTTPS):

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

> This is a university project, not a medical device. Always read the package label, and ask a doctor or dietitian about allergies or diabetes.

## Links

- **Repository:** https://github.com/HebaDaher/meal-planner
- **Live demo:** https://hebadaher.github.io/meal-planner/
- **Author:** [Heba Daher](https://github.com/HebaDaher) · Computer Science, Canadian University Dubai

## More projects by Heba

- [VERA](https://github.com/HebaDaher/vera-study): graduation project: verifiable, human-confirmed AI-assisted research data analysis (study tool + prototypes)
- [Square POS Sales](https://github.com/HebaDaher/square-pos-showcase): multi-shop sales and expense platform on Square, with live sync, MFA, an audit trail and 200+ tests
- [SheetSender](https://github.com/HebaDaher/sheetsender): hosted web app that sends consented customers email or WhatsApp messages from one Excel file per shop
- [AI Medicine Recommender](https://github.com/HebaDaher/-ai-searching-for-medicine-part2-): Prolog knowledge base + Flask: ranks medicines by how many symptoms they match
- [Independent Set](https://github.com/HebaDaher/independentset): NP-completeness proof and greedy vs brute-force visualizer
- [0/1 Knapsack Visualizer](https://github.com/HebaDaher/01knapsack): animated dynamic-programming table, traceback and greedy counterexample
- [HCI Study Tool](https://github.com/HebaDaher/hci-study): interactive lessons on business-function analysis and screen design
- [File Transfer Application](https://github.com/HebaDaher/file-transfer-application): TCP client/server for uploading, downloading and listing files
- [Configurable FSM in VHDL](https://github.com/raafehmd/BCS-307-Digital-Systems-Project) (team project, BCS 307 Digital Systems): ROM-driven finite-state-machine core with four controllers. I worked on the vending-machine controller and its testbench, the traffic-light testbench and the configuration ROM
- [StreamVault](https://github.com/HebaDaher/StreamVault) (team project, Database course, Spring 2026): streaming and analytics web app with Java Servlets/JSP, MySQL and MongoDB. Original repository by Sara Ammar
