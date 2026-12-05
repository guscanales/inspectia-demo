# InspectIA

InspectIA reads the photos a body shop takes when a damaged car arrives, lists which body parts are damaged, and draws a box around the damage on each one. Run it over every photo of a claim and you get a first draft of the parts on the repair order, before an estimator has opened the file.

**[Try the live demo](https://huggingface.co/spaces/guscanales/inspectia)** · **[Model card and results](https://huggingface.co/guscanales/inspectia)**

![InspectIA demo: a front right corner photo with 7 damaged parts boxed](docs/demo.jpg)

## Highlights

- A vision-language model of about 8 billion parameters, fine-tuned for this one task.
- Covers 30 common exterior parts, with names in Chilean repair-order wording and English labels.
- Trained on real repair claims: about 6,700 labeled photos across about 500 claims, with 21,600 more photos to be labeled for future versions.
- Runs fully local: about 1 to 2 seconds per photo on an Apple Silicon Mac, a few seconds on a desktop CPU. Photos never have to leave the shop.
- On held-out claims: 0.86 AUC for "does this photo show damage?", and part-level F1 of 0.40 against 0.27 for the same base model without training.

The model card has the full numbers, version history and limits.

## What is in this repo

This repo holds the public demo page only (`index.html`, the same page the Hugging Face Space serves). It sends a photo and its camera angle to a private inference API and draws the answer. The model weights, training data, training code and prompts are private.

## Contact

If you'd like to use InspectIA, run a pilot with your shop or insurer, or talk about the work, [message me on Hugging Face](https://huggingface.co/guscanales) or open an issue here.

## License

Copyright © 2026 Gustavo Canales. All rights reserved. The example photos in the demo come from Wikimedia Commons under their own licenses, credited on the page. The screenshot above shows a photo by Crazytales (CC0).
