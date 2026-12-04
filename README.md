# LSTM Next Word Predictor

A deep learning model that predicts the next word in a sentence. It is built with an LSTM (Long Short-Term Memory) neural network trained on a text corpus. Type a few words and the model suggests what comes next.

## How it works

```
Text corpus ──▶ Tokenize ──▶ Build n-gram sequences ──▶ Pad ──▶ Embedding ──▶ LSTM ──▶ Dense (softmax) ──▶ Next word
```

1. **Tokenization:** the text is split into words and each word gets an integer ID.
2. **Sequence building:** each sentence is turned into growing n-gram sequences, for example `[the]`, `[the, cat]`, `[the, cat, sat]`.
3. **Padding:** sequences are padded to the same length. The last word of each sequence is the label, and the words before it are the input.
4. **Model:** an embedding layer feeds one or more LSTM layers, followed by a dense softmax layer over the vocabulary.
5. **Prediction:** given a seed phrase, the model outputs the most likely next word. Repeating this generates longer text.

## Features

- Trains an LSTM language model from scratch on your own text
- Predicts the next word for any seed phrase
- Can generate several words in a row
- Saves the trained model and tokenizer for reuse

## Project structure

Update this to match your actual files.

```
.
├── README.md
├── requirements.txt       # Python dependencies
├── data/                  # Training text
├── notebook.ipynb         # Training and experiments
├── app.py                 # Optional web demo
├── model/                 # Saved model and tokenizer
└── .gitignore
```

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/linalpatle326-dev/LSTM_next-word-predictor.git
cd LSTM_next-word-predictor
```

### 2. Create an environment and install dependencies

With uv:

```bash
uv venv
uv pip install -r requirements.txt
```

Or with pip:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

## Usage

### Train the model

Open the notebook and run all cells:

```bash
jupyter notebook
```

Or, if you have a training script:

```bash
python train.py
```

### Predict the next word

```python
seed_text = "the quick brown"
# the model returns the most likely next word
```

Replace this example with the function or code you actually use for prediction.

## Model details

Fill in the values you used.

| Setting | Value |
|---------|-------|
| Embedding size | e.g. 100 |
| LSTM units | e.g. 150 |
| Loss | categorical crossentropy |
| Optimizer | Adam |
| Epochs | e.g. 50 |
| Dataset | name and size of your text |

## Results

Add your final accuracy or loss, and a few example predictions:

| Input | Predicted next word |
|-------|---------------------|
| "the quick brown" | fox |

## Tech stack

- Python
- TensorFlow / Keras
- NumPy
- Jupyter Notebook

## Limitations and ideas for improvement

- Accuracy depends heavily on the size and quality of the training text.
- A small vocabulary means unknown words cannot be predicted.
- Possible upgrades: bidirectional LSTM, GRU layers, pretrained embeddings such as GloVe, or a transformer-based model.

## License

Add a license of your choice, for example MIT.
