# Task-Aware Bit Selection with Lightweight ML

Project page for the final project of SME3006 Machine Learning, Inha University (Fall 2026), Team 3: 김재성, 이윤재, 이은혜, 정건우.

A weak edge device scores every image patch with a small gradient-boosted tree ensemble and sends only the most useful ones over a noisy channel to a fixed server model. Tasks: CIFAR-10 classification, BSDS500 boundary detection, and water volume and tilt on our own photos.

## Files

- `index.html`: the project page (open it in a browser, or turn on GitHub Pages for this repository)
- `demo.html`: offline browser demo that runs the whole pipeline with the trained weights (about 15 MB)
- `data.json`: measured results used by the page's charts
- `assets/`: figures

In the water photos shown on the page and in the demo, the hand holding the cup was removed with an inpainting model (LaMa); everything shown for those photos is computed on the edited versions. All test-set numbers use the original photos.
