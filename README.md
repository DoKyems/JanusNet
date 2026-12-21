# JanusNet · Object Detection Under Adversarial Perturbations

**Team capstone**　/　Hansung University　/　Mar – Jun 2026　/　Top Excellence Award

Can a drone detector miss real objects and report objects that aren’t there in the same frame? I proposed and implemented a hybrid attack, ran four experiments with a fixed YOLO checkpoint on VisDrone, and compared detection accuracy with image similarity.

[Validation results](#validation-results)　·　[Code by task](#repository-map)　·　[Run the demo](#run-the-demo)　·　[Tests](#tests-and-files)

![YOLO detections on the original frame at left and the same frame under the combined attack at right](docs/comparison.jpg)

**00:08 · Original experiment**　The two panels show the same instant. The left shows detections on the clean frame and the right shows detections under the combined attack.

## Validation Results

I used FastSAM to separate foreground and background regions for the combined condition. I evaluated all four conditions against the same ground truth.

| Input condition | mAP@0.50 ↑ | Precision ↑ | Recall ↑ | F1 ↑ | SSIM ↑ |
| --- | ---: | ---: | ---: | ---: | ---: |
| Clean | **45.39%** | 56.30% | 43.38% | 49.01% | 1.0000 |
| Fabrication | 32.64% | 41.25% | 28.83% | 33.94% | 0.9949 |
| Vanishing | 24.94% | 36.17% | 28.51% | 31.91% | 0.9987 |
| FastSAM combined | **16.18%** | 24.08% | 21.22% | 22.56% | 0.9901 |

In this run, mAP@0.50 fell by **29.21 percentage points** under the combined attack while SSIM remained **0.9901**. [Full measurements including LPIPS, PSNR and timing](evaluation/validation_metrics.csv)

## Repository map

| Task | Source | What to look for |
| :--- | :--- | :--- |
| Prepare data | [data/](data/) | VisDrone annotation conversion, dataset loader and ten-class configuration |
| Train a baseline | [training/](training/) | Supervised YOLO training entry point |
| Inspect the experiment | [evaluation/](evaluation/) · [docs/](docs/) | Recorded metrics and a still from the original video |
| Render video | [demo/](demo/visualize_detections.py) | Synchronized source and detection panels, MP4 export |
| Verify the renderer | [tests/](tests/test_visualize_detections.py) | Synthetic clips, alignment, frame rate and failure handling |

## Run the Demo

The public demo pairs an unmarked video with its YOLO predictions. The attack pipeline used for the experiment above is not included. Use a local clip and a trusted detection checkpoint.

```sh
python -m pip install -r requirements.txt
python demo/visualize_detections.py input.mp4 --weights best.pt --output video_outputs/comparison.mp4 --fps 10
```

| Option | Behavior |
| --- | --- |
| `--fps` | Output and sampling rate. Defaults to 10 FPS and is capped at the input FPS. |
| `--conf` | Detection confidence threshold. Defaults to 0.25. |
| `--device` | Pick an inference device, for example `cpu` or `0` for the first CUDA GPU. |
| `--output` | Destination for the single, silent MP4. |

<details>
<summary><b>Train a supervised baseline on VisDrone</b></summary>

Place the VisDrone train and validation splits under your dataset directory. Each split contains `annotations/` and `images/`. Run the converter once to produce YOLO labels. Edit `path` in `data/visdrone.yaml` to the absolute dataset directory, then run from the repository root with a trusted local detection checkpoint.

```sh
python -m pip install -r requirements.txt
python data/preprocessing.py /path/to/VisDrone
python training/train_detector.py --data data/visdrone.yaml --model detector.pt --epochs 50 --device 0
```

Training artifacts are written under `runs/baseline/`. This entry point trains a standard object detector. The original validation table used a fixed checkpoint and the local JanusNet experiment pipeline.

</details>

## Tests and Files

```sh
python -m unittest discover -s tests -v
```

The tests generate a short synthetic input. They check panel alignment, frame count and playback rate, odd-height padding, overlay shape validation, and output preservation when inference fails midway through an export.

Tested with Python 3.13 and the versions in [requirements.txt](requirements.txt). Datasets, weights and videos stay local.
