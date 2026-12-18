# Formal classification code

This directory provides two independent projects:

- `Neuro-RGNN.zip`: Neuro-RGNN algorithm and frozen physical response models.
- `FDGNN.zip`: FDGNN algorithm.
- `Datasets.zip`: external benchmark inputs for Neuro-RGNN.

Each project runs MUTAG, COLLAB and CORA using its embedded formal defaults. Follow the README inside the selected project to create the environment and execute classification.

For Neuro-RGNN, extract `Datasets.zip` and pass the resulting directory with `--data-dir`. Physical response models are stored in `Neuro-RGNN/models/`.
