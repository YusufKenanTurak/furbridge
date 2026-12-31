# FurBridge

A research prototype for human-reviewed listing visibility. The browser model illustrates a sponsorship scenario; this is not a production shelter system.

The score estimates the historical class AdoptionSpeed=4 (not adopted after 100 days) in the old PetFinder adoption data. It is not a medical urgency score, donation forecast, causal effect or guarantee for a current animal. Do not use it to automate decisions or rank welfare needs.

A rescuer-disjoint outer split used 12,464 training and 2,529 test listings. An inner rescuer-disjoint validation selected a 150-tree random forest. On the single outer holdout: ROC AUC 0.7213, average precision 0.4740, Brier 0.1777 and log loss 0.5329. These are historical single-split results, not a leaderboard score or evidence of impact.

Open index.html in a modern browser. Inputs and inference remain in the browser; do not enter private information. A built-in self-test checks exported prediction parity on probes. The artifact is about 3.1 MB and does not scrape or query live PetFinder. Training, audits and export are in a Kaggle notebook; this repository contains the generated artifact.

The sponsorship receipt is a simulation: no payment is collected or transferred. A separate link opens the official PAWS Malaysia general-donation page. FurBridge is independent, sends no profile or score, receives no funds, cannot track or verify gifts, and claims no partnership. Gifts there are not tied to the fictional profile.

Limitations: single historical split, no prospective or external validation, no causal impact measurement, and no real shelter workflow or payment reconciliation. Performance can vary across groups and over time; review by humans is essential. Do not enter real personal information.

Code in this repository is licensed under MIT; the data and external websites have their own terms.
