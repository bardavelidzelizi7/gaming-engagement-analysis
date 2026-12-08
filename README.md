# Gaming Engagement Analysis

**What can player behavior tell us about engagement in online games?**

This machine learning coursework project analyzes **40,034 player records**. It compares three models for classifying engagement as **Low, Medium, or High**, uses clustering to identify behavioral segments, and explores a separate simulation of how a platform might choose a communication action.

![Horizontal bar chart comparing held-out accuracy. Logistic Regression 81.84%, Decision Tree 86.67%, and Neural Network 91.63%.](assets/model-accuracy.svg)

## Results

| Classifier | Test accuracy | Macro F1 |
| --- | ---: | ---: |
| Logistic Regression | 81.84% | 0.8111 |
| Decision Tree | 86.67% | 0.8611 |
| Neural Network (MLP) | **91.63%** | **0.9115** |

The models were compared on the same stratified test set of **8,007 records**. Macro F1 gives each engagement class equal weight.

- **Medium engagement** was the largest category, with **48.39%** of records.
- Players labeled **High engagement** averaged **14.25 sessions per week**, compared with **4.53** for the Low group.
- **K-Means** identified three behavioral segments. **37.20%** of the short-session segment had Low engagement, compared with **14.58%** of the long-session segment.

## Approach

1. **Explore the data.** Remove the player ID and compare session behavior across the three engagement labels.
2. **Classify engagement.** Train Logistic Regression, a Decision Tree, and a neural network with two hidden layers. Evaluate them on the same 80/20 split.
3. **Segment players.** Run K-Means on seven scaled numerical features, excluding the engagement label.
4. **Simulate action selection.** Compare an offer, a personalized message, and no action using a multi-armed bandit with simulated rewards.

The classifiers estimate an existing engagement label from observed behavior. Future churn prediction and the real-world effect of communication actions were outside the scope of the experiment.

## Run the notebook

Open [gaming_engagement.ipynb](gaming_engagement.ipynb) to view the saved outputs. The notebook narrative is in Georgian. To reproduce the analysis, upload it to Google Colab and select **Run all**, or install the dependencies below and run it locally in Jupyter.

```bash
python -m pip install -r requirements.txt
```

The notebook downloads the [Predict Online Gaming Behavior dataset](https://raw.githubusercontent.com/PhuongFX/Online-Gaming/main/online_gaming_behavior_dataset.csv) at runtime.

**Author** · Lizi Bardavelidze
