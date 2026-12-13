# Fashion-MNIST — GAN and Conditional GAN

Original TensorFlow/Keras notebook for Fashion-MNIST image synthesis. Includes unconditional GAN, class-conditioned generator/discriminator, training loops, sample grids, improvement experiments, FID/KID evaluation code, model export and Gradio generation interfaces.

## Setup
The original workflow reads `fashion-mnist_train.csv` and `fashion-mnist_test.csv` under a Google Drive clothes folder. Obtain the dataset from its authorized source; adjust paths. Model checkpoint files are not included. Execute stages separately and use the appropriate saved model for generation. Notebook uses several alternative experiment cells and exports a CLI script; it is not a single clean training run. Historical FID/KID code is preserved, but no reproduced metrics are claimed.

## Recovered source
- `FirstGan.ipynb`: recovered from `FirstGan.ipynb`; 33 original cells, 216 output objects removed; 0 safety stops inserted.

## Provenance and verification
Source supplied by Ahmad Atef Hasan Alomari as a historical Colab notebook. This archive contains the recovered source, not a reimplementation. Notebook output objects (including images, names, voice/audio payloads, HTML and session metadata) were removed for privacy. Any public Gradio sharing option was changed to `share=False`. Original files remain unchanged in the private Library.

Historical code may contain exploratory cells, old package versions, hard-coded Colab paths and dependency assumptions. This is a source archive, not a verified turnkey application. No original dataset/checkpoints are bundled. Source and archive integrity were checked; full training and inference were not rerun. Review every cell before running; do not run all cells blindly. Only publish code and assets for which you have the required rights.
