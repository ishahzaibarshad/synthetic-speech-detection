# Synthetic Speech Detection

Detects whether a speech clip is real or AI generated, using a Wav2Vec2 model I fine-tuned for binary classification, served through a Flask upload app. Built as our final year project at NUML (team of 3); I owned the ML model and the backend.

## Demo
https://lnkd.in/p/dKSwf9Ge

## Dataset
- Hugging Face: https://huggingface.co/datasets/idolstranger/audio-fake-real-dataset (built from Kaggle https://www.kaggle.com/datasets/mohammedabdeldayem/the-fake-or-real-dataset)
- 50,000 clips, preprocessed to 16 kHz mono, loudness normalized, silence trimmed, 2 second segments
- Labels: fake (0), real (1)
- Split: 40,000 train / 5,000 validation / 5,000 test

## Training
- Base model: facebook/wav2vec2-base
- Audio resampled to 16 kHz with librosa
- 2 epochs on Google Colab GPU (planned 3, stopped after validation accuracy plateaued)
- Full code: training notebook
- Notebook: training/finetune_wav2vec2.ipynb

## Results (held out test set)
| Metric | Value |
|---|---|
| Validation accuracy (epoch 2) | 99.88% |

## Model
Fine tuned weights: https://huggingface.co/idolstranger/deepfake_audio_detection (published from my earlier Hugging Face account, idolstranger)

## Run locally
pip install -r requirements.txt
python app.py

Then open http://127.0.0.1:5000 and upload a .wav file.

## Limitations
Trained and tested on one data source, so results are in-distribution. Accuracy can drop on new TTS voices, noisy audio or other languages. Not for fraud or security decisions.
