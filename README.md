# Emotion-aware dialogue

Two PyTorch LSTMs generate a reply in stages. The first predicts a dialogue act and emotion from recent turns. The second uses that plan to write the reply.

Run `python -m pip install -r requirements.txt`, then `jupyter lab dialogue.ipynb`. Run all cells for a one-epoch check. Set `QUICK_RUN = False` for full training.

[Notebook](dialogue.ipynb) · [Original report](report.pdf) · [DailyDialog data and license](dataset3/README.md)
