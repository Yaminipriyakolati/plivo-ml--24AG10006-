# RUNLOG

## Run 1: AdamW + Weight Tying + Gradient Clipping

### What I tried
I wanted to improve the baseline training by making small changes to the optimization process. I changed the optimizer from Adam to AdamW, enabled weight tying to reduce unnecessary parameters, and added gradient clipping for more stable training.

### Changes made
- Changed optimizer: Adam → AdamW
- Enabled weight tying between token embeddings and output layer
- Added gradient clipping (max norm = 1.0)

### Results
Baseline bpb: 2.3718

After changes:
- bpb: 2.4071
- Parameters: 1,298,880
- Training steps: 2000

### Observation
The training loss decreased compared to the baseline, which shows the model learned the training data better. However, the validation bpb became slightly worse, meaning the changes did not improve performance on unseen text.

### Decision
I did not keep this configuration as the final model because the evaluation score was worse than the baseline.



## Run 2: AdamW + Gradient Clipping

### What I tried
I removed weight tying because it reduced the validation performance in the previous experiment. I kept AdamW and gradient clipping to check whether the optimizer improvement alone helps.

### Changes made
- Changed optimizer from Adam to AdamW
- Added gradient clipping (max norm = 1.0)
- Kept weight tying disabled

### Results
Baseline bpb: 2.3718

After changes:
- bpb: 2.3597
- Parameters: 1,339,840
- Training steps: 2000

### Observation
The validation bpb improved slightly compared to the baseline. This suggests that AdamW and gradient clipping helped the model optimize better without affecting generalization.

### Decision
I will keep this configuration and test further improvements on top of it.


## Run 3: AdamW + Gradient Clipping + Cosine Scheduler

### What I tried
I added a cosine learning rate scheduler to check whether gradually reducing the learning rate during training improves the final model performance.

### Changes made
- Added CosineAnnealingLR scheduler
- Kept AdamW optimizer
- Kept gradient clipping

### Results
Previous best bpb: 2.3597

After changes:
- bpb: 2.6346
- Parameters: 1,339,840
- Training steps: 2000

### Observation
The scheduler caused the validation score to become worse. The learning rate reduction was probably not suitable for this short training budget.

### Decision
Rejected this configuration and kept AdamW + gradient clipping as the current best model.


## Run 4: Increased Embedding Size

### What I tried
I increased the embedding dimension to give the model more capacity while staying within the parameter limit.

### Changes made
- Changed n_embd from 160 to 192
- Kept AdamW optimizer
- Kept gradient clipping
- Removed learning rate scheduler

### Results
Previous best bpb: 2.3597

After changes:
- bpb: 2.3281
- Parameters: 1,902,720
- Training steps: 2000

### Observation
The larger embedding size improved the validation bpb, showing that the model benefited from additional capacity. The parameter count is still within the allowed limit.

### Decision
Keep this configuration as the current best model.
