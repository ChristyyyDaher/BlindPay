# BlindPay

Christy Daher and Ghid Chebly — Programming for AI and ML, USJ–ESIB.

BlindPay is a student banknote-recognition prototype for visually impaired users
in Lebanon. It recognizes 11 LBP/USD denominations and a no-banknote class,
speaks results, and keeps separate currency totals. It is not a verified
financial or assistive device: confident predictions can still be wrong.

## Install and run on Windows

Use desktop Python 3.12 or 3.13 with Tkinter support. In PowerShell:

```powershell
cd C:\BlindPay
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe main.py
```

If your active Python already has the dependencies, `python main.py` works.
The GUI automatically finds the included checkpoint under `results/`.
No training or dataset preparation is required to use the included model.

Explicit checkpoint selection:

```powershell
.\.venv\Scripts\python.exe interface.py --checkpoint "results\run_20261223_134520_870106\deployment.pt"
```

The app needs a local desktop; a headless Jupyter server cannot show its Tkinter
window. Webcam access needs OpenCV and camera permission. Photo upload works
without a webcam. Speech uses the installed operating-system voice engine;
the GUI reports when speech is unavailable.

## GUI workflow and totals

1. Press **Scan Banknote** (S). The camera captures for one second, then freezes.
2. Review the recognized amount. Press **Confirm & Count** (C) to add it once,
   or **Retry Scan** (N) for another capture.
3. **Upload Photo** (U) also produces a result that can be explicitly confirmed.
4. **Read Totals** (T) speaks the separate USD and LBP totals. **Reset Totals** (R)
   asks before clearing them. **Voice Help** (H) explains the controls.

Recognition alone does not add money. Confirming the same pending result twice
does not count it twice. Deliberately rescanning/reuploading and confirming the
same physical note can count it again; the program does not identify individual
notes. The terminal webcam mode separately uses stable-frame and empty-view gating.

The current GUI and terminal recognizer accept predictions at confidence **0.50**.
The checkpoint records a validation-selected threshold of **0.6073635220527649**;
the saved announcement metrics use that recorded threshold. Those metrics must
not be presented as measurements of the GUI's 0.50 cutoff. Softmax confidence
is not a guarantee of correctness.

## Dataset and training

The included `data/raw/` contains **1,113 photos** with a frozen manifest:
629 train, 242 validation, and 242 test. All images of a group stay in one split.
The original source had 1,206 files, of which 93 were empty `.gitkeep` placeholders;
there were never 93 additional training photos. These placeholders were omitted.
See `DATASHEET.md` for class counts and collection/privacy limitations.

Keep the existing manifest to reproduce the reported experiment. Train with:

```powershell
.\.venv\Scripts\python.exe main.py train
```

The default `configs/full_experiment.json` uses seeds 0, 1, 2; 24 neural epochs;
batch size 16; 224-pixel images; learning rate 0.0001; full backbone fine-tuning;
physical-group-balanced sampling; and per-effect augmentation probability 0.4.
Training creates a new timestamped folder under `results/`. First-time training
may download pretrained MobileNetV2 weights. `main.py prepare` is only for a new
dataset and refuses to overwrite the frozen manifest.

CUDA is selected when available. Resized-image caching and two CPU threads are
enabled by default. Mixed precision is enabled for CUDA training and disabled
on CPU. GPU training needs a compatible driver and CUDA-enabled PyTorch build;
the Windows dependencies also support running this model on CPU. CPU runtime
will differ from the recorded A40 timings. The training entry point supplies
the CuBLAS deterministic-workspace setting unless already set externally.

## Completed experiment

All reported values come from `results/run_20261223_134520_870106/`.
Values below are mean accuracy ± sample standard deviation over three seeds.

| Model | Clean test | Difficult test |
| --- | ---: | ---: |
| Color-histogram baseline | 9.02% ± 0.00 | 5.83% ± 0.00 |
| MobileNetV2 without augmentation | 87.43% ± 1.71 | 83.06% ± 1.27 |
| MobileNetV2 with augmentation | 89.07% ± 0.47 | 85.28% ± 0.96 |

The difficult-test improvement is **2.22 percentage points**. The proposed
five-percentage-point hypothesis **was not met**. Repeated seeds measure training
variability on this fixed split, not uncertainty over new banknotes or users.

Deployment selected **mobilenet_plain_seed1** using validation-only correct
monetary announcements, then fewer wrong announcements, then accuracy. Its
selected threshold achieved 9/186 wrong validation announcements (4.84%), but
13/102 on clean test (12.75%) and 9/91 on difficult test (9.89%). The validation
target is not a test-set or real-world guarantee.

`report/report.pdf` contains the eight-page report, plots, class diagram, a real
GUI photo-demo screenshot, and a manual review of ten recorded errors. The report
uses the local template; the professor's original assignment brief was not supplied.
Individual contributions and collection permissions remain unconfirmed.

## What changed

- `dataset.py`: optional RAM cache of up to 2,048 resized original tensors.
  File metadata invalidates changed images; augmentation receives a clone and
  remains random. JPEG decoding, initial resizing, and augmentation still use CPU.
- `experiment.py`: applies the thread/cache settings. The optimized configuration
  is now the regular default configuration, with `results/` as its destination.
- `models.py`: CUDA autocast/gradient scaling, efficient gradient clearing,
  epoch timing, and neural evaluation on the selected device. Returned scores
  still move to CPU for reporting. The baseline remains CPU-based.
- `interface.py`: camera and uploaded-photo results both set a pending amount.
  Explicit confirmation updates the correct total once; reset clears pending
  amounts. Post-confirmation text no longer incorrectly claims the camera is live.

The optimized server run started fresh and completed all three seeds and 24
epochs. After cache warm-up, observed plain epochs were around 2 seconds and
early augmented epochs around 3.5–3.8 seconds. These are epoch timings, not full
wall-clock runtime, and mixed precision can change numerical results.

## Tests and reproducibility

```powershell
.\.venv\Scripts\python.exe -m pytest -q tests
```

Tests cover counter gating, confirmation, duplicate prevention, reset, separate
currencies, failed/uncertain photos, dataset splitting, tensor transformations,
metrics, and a small CPU training/checkpoint round trip. They do not establish
real-world recognition reliability.

Dependencies use PyTorch 2.8.0 and torchvision 0.23.0, matching the server's base
versions. The recorded training runtime used their CUDA 12.9 builds on an NVIDIA
A40 and Python 3.12.3. Exact server packages and runtime details are retained
alongside the results; the server freeze is evidence, not a Windows installation file.

Historical `experiment_config.json` and `training.log` retain the original output
directory spelling for provenance. Current commands and configuration use `results/`.
Only the deployment checkpoint is included; per-seed intermediate checkpoints
were excluded, while their metrics and histories remain. Model SHA-256:
`2cf01f257b10636b23842ac9c81e25b3e75fc4ee0675ee40acca486225e3cb24`.

## Source map

| File or directory | Purpose |
| --- | --- |
| `main.py`, `experiment.py` | Commands and experiment orchestration |
| `data_prep.py`, `dataset.py` | Labels, fixed group split, image loading/cache |
| `augmentations.py`, `models.py` | Transformations, classifiers, training |
| `evaluator.py` | Metrics, threshold selection, figures |
| `app.py`, `interface.py` | Recognition, speech, counting, desktop GUI |
| `configs/`, `tests/` | Default settings and regression tests |
| `data/`, `results/`, `report/` | Photos/manifest, evidence/model, PDF report |

## References and assistance

- [Torchvision MobileNetV2](https://docs.pytorch.org/vision/main/models/generated/torchvision.models.mobilenet_v2.html)
- [PyTorch automatic mixed precision](https://docs.pytorch.org/docs/stable/notes/amp_examples.html)
- [Cash Reader](https://cashreader.app/)
- [BankNote-Net paper](https://arxiv.org/abs/2204.03738)
- [pyttsx3](https://github.com/nateshmbhat/pyttsx3)

AI assistance was used for deployment troubleshooting, training optimizations,
GUI regression fixes, testing, packaging, and report/documentation drafting.
The team must review the artifacts and confirm compliance with its course policy.
