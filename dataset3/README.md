# DailyDialog

[Li et al. (2017)](https://aclanthology.org/I17-1099/) introduced DailyDialog. These Parquet files come from the [OpenRL mirror](https://huggingface.co/datasets/OpenRL/daily_dialog). The data, including the filtered test split, are shared under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).

The training and validation splits contain 11,118 and 1,000 dialogues respectively. The supplied test split retains 978 of the original 1,000 dialogues. Its curator removed 22 dialogues about drugs, theft, weapons or related topics. Scores on this subset are specific to that selection.

Each row contains a conversation in `dialog` and one `act` and `emotion` label per turn. The notebook creates next-turn examples separately within each split and trains its tokenizer on training examples only.
