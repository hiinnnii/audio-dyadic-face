
# Audio-Only Dyadic 3D Facial Motion Generation via Joint Autoregressive Modeling

Our method generates synchronized 3D facial motions for two interacting participants using only their audio signals, without requiring ground-truth facial motion as input.

## Project Page

**[Project Page](https://hiinnnii.github.io/audio-dyadic-face/)**

## Examples

Qualitative examples of generated dyadic 3D facial animations.

<!-- TODO: Replace with actual media filenames -->

### Example 1
![Example 1](docs/media/project_clean/example1.gif)

### Example 2
![Example 2](docs/media/project_clean/example2.gif)

### Example 3
![Example 3](docs/media/project_clean/example3.gif)

## Overall Framework

![Overall Framework](docs/media/overall_framework/Overall%20Framework.png)

Our framework consists of audio feature extraction, joint autoregressive motion token generation, and a pretrained motion codec decoder.

## Setup

### 1. Environment

Clone the repository and create the environment.

```bash
git clone <REPOSITORY_URL>
cd <REPOSITORY_NAME>

conda create -n dyadic-face python=<PYTHON_VERSION>
conda activate dyadic-face

pip install -r requirements.txt
```

### 2. Download FLAME

Download the FLAME model from the official website:

https://flame.is.tue.mpg.de/

Place the downloaded model files in the required directory.

```text
TODO: FLAME directory structure
```

### 3. Download Pretrained Models

Download the pretrained checkpoints and place them in the corresponding directories.

| Model | Download |
|---|---|
| DualTalk | TODO: Model link |
| Ours | TODO: Google Drive link |

```text
TODO: Checkpoint directory structure
```

## 🚀 Inference

Generate 3D facial motions from two input audio signals.

### 1. Prepare Input Audio

Provide the audio signals of both participants.

```text
TODO: Input audio format and directory structure
```

### 2. Run Inference

```bash
# TODO: Add actual inference command
python inference.py \
    --audio_a <PATH_TO_AUDIO_A> \
    --audio_b <PATH_TO_AUDIO_B> \
    --checkpoint <PATH_TO_CHECKPOINT> \
    --output_dir ./outputs
```

### 3. Output

The model generates 3D facial motion sequences for both participants.

```text
TODO: Output file format and visualization instructions
```

## 📊 Evaluation

Instructions for reproducing quantitative evaluation results.

```bash
# TODO: Add evaluation command
```

## 📖 Citation

If you find our work useful, please consider citing:

```bibtex
@article{TODO,
  title={Audio-Only Dyadic 3D Facial Motion Generation via Joint Autoregressive Modeling},
  author={TODO},
  year={TODO}
}
```

## Acknowledgements

This project builds upon the following works:

- [FLAME](https://flame.is.tue.mpg.de/)
- DualTalk
- CodeTalker
- SPECTRE

## 📄 License

TODO: Add license information.
