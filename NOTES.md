# NOTES

The final model uses a GPT architecture with an embedding size of 192 while keeping the total parameters below the allowed limit.

I improved the baseline by using the AdamW optimizer and gradient clipping, which gave better validation performance.

Increasing the embedding dimension helped the model learn richer representations and reduced the final bpb score from 2.3718 to 2.3281.

The final checkpoint contains 1,902,720 parameters and was trained for 2,000 steps.

All experiments were performed using only the provided training data and without any pretrained weights.

The final model was selected based on validation bpb performance on the provided development set.
