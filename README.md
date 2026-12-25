# Synthetic-Victim-Detection-RTDETR

Code and annotations for the paper **"Diffusion Inpainting Versus Copy-Paste and Harmonized Composites as Synthetic Training Data for Earthquake Victim Detection Using RT-DETR"**.

We compare three ways of generating synthetic training images of earthquake victims, using the same rubble backgrounds, placement slots and data split for all three:

| Method | How the victim is produced |
|---|---|
| **Naive Copy-Paste (NCP)** | Person cut out from E-FPDS with SAM 2 and pasted without blending |
| **Harmonized Composites (HC)** | NCP image with the person's colors harmonized by PCT-Net |
| **Diffusion Inpainting (DI)** | New person painted into the background with RealVisXL V4.0 inpainting |

One RT-DETR-L model is fine-tuned per method and random seed (three seeds), then tested on 100 real post-disaster photographs containing 108 victims.

## Results

Mean ± standard deviation over three seeds on the real test set:

| Training data | Precision | Recall | mAP@0.5 | mAP@0.5:0.95 |
|---|---|---|---|---|
| None (zero-shot COCO RT-DETR-L) | 0.305 | 0.704 | 0.547 | **0.271** |
| Naive Copy-Paste | 0.166 ± 0.062 | 0.191 ± 0.005 | 0.108 ± 0.023 | 0.054 ± 0.012 |
| Harmonized Composites | 0.162 ± 0.056 | 0.188 ± 0.019 | 0.103 ± 0.038 | 0.044 ± 0.013 |
| Diffusion Inpainting | 0.264 ± 0.018 | 0.444 ± 0.173 | 0.277 ± 0.078 | **0.116 ± 0.036** |

Diffusion Inpainting transferred best among the three methods (Holm-adjusted p = 0.006 against both baselines), but none of the fine-tuned models exceeded the zero-shot COCO detector.

## Repository contents

| File | Description |
|---|---|
| `generate_rubble_background.ipynb` | Generates person-free rubble backgrounds with SDXL-Turbo |
| `naive_copy_paste.ipynb` | Extracts persons from E-FPDS, builds the placement slots and renders the NCP images |
| `harmonized_composites.ipynb` | Harmonizes the NCP images with PCT-Net |
| `diffusion_inpainting.ipynb` | Generates a new victim in each placement slot |
| `training_RTDETR.ipynb` | Fine-tunes RT-DETR-L on one dataset with seeds 0, 1 and 2 |
| `evaluation.ipynb` | Evaluates all models on the real test set, with bootstrap confidence intervals and Holm correction |
| `labels data test/` | Our bounding-box annotations of the 100 test images (YOLO format) |
| `tags.csv` | Occlusion level and lighting of each test image |
| `Image Sources of the External Real Test Set.xlsx` | Source of each test image, with links for web images where available |

## Dataset

Download: **[Google Drive](https://drive.google.com/drive/folders/...?usp=sharing](https://drive.google.com/drive/folders/1cXWkPR7GmeoKnAq2XpUH9ew0tOUEUU_g?usp=sharing)**

| File | Content |
|---|---|
| `backgrounds.zip` | 1,200 generated rubble backgrounds, 800 of which are used in the final datasets |
| `dataset_NCP.zip` | 800 images with labels |
| `dataset_HC.zip` | 800 images with labels |
| `dataset_DI.zip` | 800 images with labels |

Each dataset has 640 training and 160 validation images of 1024 × 1024 pixels, with one victim per image. The split is identical for the three methods. Labels use the YOLO format with a single class, `0: victim`:

```
class_id  center_x  center_y  width  height
```

All coordinates are normalized to the range 0 to 1.

## How to run

The notebooks need a GPU and were written for Google Colab, except `diffusion_inpainting.ipynb`, which was written for Kaggle. Input and output paths are set in the first cells of each notebook and must be adapted to your own folders.

| Step | Notebook | Main input |
|---|---|---|
| 1 | `generate_rubble_background.ipynb` | None |
| 2 | `naive_copy_paste.ipynb` | Backgrounds and [E-FPDS](https://doi.org/10.1016/j.eswa.2022.116715) |
| 3 | `harmonized_composites.ipynb` | NCP images, masks and slots |
| 4 | `diffusion_inpainting.ipynb` | Backgrounds, NCP masks and slots |
| 5 | `training_RTDETR.ipynb` | One dataset at a time; set `METODE_SAYA` to `'NCP'`, `'HC'` or `'DI'` |
| 6 | `evaluation.ipynb` | The three datasets, the trained models, the test images and `tags.csv` |

To train on the released datasets, skip steps 1 to 4. For steps 5 and 6, the notebooks read the datasets as `NCP.zip`, `HC.zip` and `DI.zip` from `SML_RTDETR/dataset/` in Google Drive, so rename the downloaded files accordingly.

Main settings: RT-DETR-L with COCO weights, 640 × 640 input, 100 epochs, batch size 8, AdamW, learning rate 0.0001, Ultralytics 8.4.226.

The released notebooks are a consolidated version of the code used in the study. Regenerated images will not be identical to the released ones.

## Real test set

The 100 test photographs are **not included**, because their copyright belongs to the original owners. Please obtain them from the sources listed in the Excel file. The number in the `No.` column matches the label file name, for example `001` and `001.txt`.

The images come from the MEDIC dataset, the collection of Raghavan et al., YouTube videos, images found through Pinterest and a few news websites. The Raghavan et al. images were provided to us by the authors on request and must be requested from them.

The photographs show real victims. Please use the annotations for research only and treat the people shown with respect.

## Acknowledgements

This work builds on [E-FPDS](https://doi.org/10.1016/j.eswa.2022.116715), [SDXL-Turbo](https://huggingface.co/stabilityai/sdxl-turbo), [RealVisXL V4.0 inpainting](https://huggingface.co/OzzyGT/RealVisXL_V4.0_inpainting), [PCT-Net](https://github.com/rakutentech/PCT-Net-Image-Harmonization), [SAM 2](https://github.com/facebookresearch/sam2), [Ultralytics RT-DETR](https://github.com/ultralytics/ultralytics) and the [MEDIC dataset](https://doi.org/10.5281/zenodo.6625120). Their own licenses apply.

## Authors

Danty Nuniez Zathalini, Dita Amelia Risti, Ni Made Yuanita Sidhi Pratistya and Ni Putu Dian Wismayanthi

Department of Statistics, Institut Teknologi Sepuluh Nopember, Surabaya, Indonesia
