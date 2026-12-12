# DSCI552 Final Project

Seven-class scene classification with frozen ResNet50, ResNet101, EfficientNetB0, and VGG16 features.

## Run

Use Python 3.12:

```sh
python -m pip install -r requirements.txt
jupyter notebook notebook/Gamini_Vishnu_Final_Project.ipynb
```

Set `DATA_DIR` in the first code cell to the folder containing `seg_train/` and `seg_test/`. The default uses the included data. Run all cells to verify the data and reproduce the saved result tables and plots. Set `RETRAIN = True` to rerun training. The first training run downloads ImageNet weights and extracts features; later runs reuse the local `.cache/` folder.

- `notebook/`: executed notebook with all implementation code.
- `data/seg_train/`, `data/seg_test/`: supplied images in class folders.
- `results/`: split manifest, histories, classifier checkpoints, predictions, and metrics.

ResNet101 replaces the handout's ResNet100. The split excludes 52 training records to avoid test duplicates and conflicting training labels. All source images remain in `data/`. Two cached augmented views per training image are reused each epoch.

## AI disclosure

ChatGPT assisted with understanding the material, checking code, debugging, and reviewing results.
