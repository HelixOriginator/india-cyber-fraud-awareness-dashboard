
# India Cyber-Fraud Awareness & Readiness Dashboard

An interactive, self-contained dashboard for exploring India-specific cyber-fraud scenarios and practising safer responses through a 1,000-question multiple-choice assessment.

## Repository details

**Suggested repository name**

`india-cyber-fraud-awareness-dashboard`

**GitHub repository description (325 characters)**

An interactive India-specific cyber fraud awareness and readiness dashboard featuring 1,000 scenario-based MCQs, risk matrix analytics, role-based filtering, OTP and UPI scam education, local progress tracking, and assessment reports for cybersecurity training across reception, accounts, parents, traders, and general users.

## Features

- **1,000 scenario-based MCQs** covering five cyber-fraud categories and five audience roles.
- **Risk distribution summary** showing High, Medium, and Low scenario counts and percentages.
- **Risk Matrix Pivot Table** with category-by-role counts and clickable cell, row, and column filters.
- **Quick filters** for keyword search, role, and risk level. These can be combined with Pivot Table filtering.
- **Immediate answer feedback** with correct/incorrect indicators and a short explanation.
- **Assessment progress and scoring** for attempted, remaining, correct, incorrect, and accuracy metrics.
- **Completion dashboard** with overall results and category-wise and role-wise performance summaries.
- **Assessment actions** to review all answers, retry incorrect questions, or restart the assessment.
- **Keyboard shortcuts:** `1`–`4` to select an answer and the left/right arrow keys to navigate.
- **Responsive dark-mode interface** for desktop, tablet, and mobile screens.
- **Browser-local progress storage** using `localStorage`; no account or backend is required.

## Question bank coverage

Each question uses the same object structure:

| Key | Meaning |
|---|---|
| `c` | Scenario category |
| `r` | Audience role |
| `l` | Risk level (`High`, `Medium`, or `Low`) |
| `q` | Question or scenario prompt |
| `o` | Four answer choices |
| `a` | Zero-based index of the correct answer (`0`–`3`) |
| `e` | One-sentence explanation |

### Categories

- OTP & Call Traps
- Fake Links & Phishing
- QR & UPI Fraud
- Remote Access & APKs
- Corporate & Voice Scams

### Roles

- Reception
- Accounts
- Parents
- Traders
- General

The included bank contains 200 questions per category and 200 per role, with 40 questions in each category-role combination. Its current risk distribution is 334 High, 333 Medium, and 333 Low. The correct-answer index is evenly distributed across the four choices, with 250 questions for each index.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. Start answering questions. Your progress is saved in that browser's local storage.

No build step, package installation, server, or external JavaScript library is required.

## Publish with GitHub Pages

1. Push `index.html` and `README.md` to the repository's default branch.
2. In the repository, open **Settings → Pages**.
3. Under the build and deployment settings, select **Deploy from a branch**.
4. Select the default branch and the repository root (`/`), then save.
5. Open the Pages URL shown in the repository settings after deployment completes.

## Progress and privacy notes

- Assessment answers are stored in the browser using the `cyberFraudReadiness_v1` local-storage key.
- Progress is specific to the browser and device being used; it is not automatically synced between devices.
- Clearing site data or browser storage may remove saved progress.
- The dashboard is a training and awareness resource. It is not a substitute for official cybercrime guidance, bank instructions, or professional security advice.
- Do not enter real passwords, OTPs, banking credentials, Aadhaar details, or other sensitive personal information into training scenarios or issue reports.

## Credits

Created by **Kallol Chakrabarti, Global Independent Researcher**.

## License

No license is specified in this repository. Add a `LICENSE` file if you intend to grant others permission to reuse, modify, or distribute the project.
