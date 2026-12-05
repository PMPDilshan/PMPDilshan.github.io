*Originally published on [Medium](https://medium.com/@pmpdilshan/i-built-a-medical-ai-model-that-knows-when-to-say-im-not-sure-7462a336b8ce).*

Most machine learning tutorials end at accuracy. Train the model, check the test score, ship it.

In medical AI, that is not enough.

I spent four months building a diabetic retinopathy detection system for my MSc project at the University of Moratuwa. The goal was not just to classify retinal images accurately. The goal was to build a system that knows when it should not be trusted — and says so.

This article covers what I built, why I built it this way, the problems I ran into, and what the results actually mean.

## The Problem With Standard Medical AI

Diabetic retinopathy is a complication of diabetes that damages the retina. Caught early, it is treatable. Missed, it leads to permanent vision loss. Standard screening involves a trained ophthalmologist reviewing fundus photographs, but there are not enough specialists to review every diabetic patient every year in most health systems.

Deep learning models have shown they can grade DR images as accurately as specialists in controlled studies (Gulshan et al., 2016). So why are they not deployed everywhere?

Part of the answer is trust.

A standard neural network is trained to output a grade. It will always output a grade. Show it a blurry image. Show it a patient type it has never seen. Show it an image where even experienced clinicians would disagree. It outputs a grade anyway, usually with high apparent confidence.

Guo et al. (2017) published a paper showing that modern deep networks trained with cross-entropy loss are systematically overconfident. Their predicted probabilities are higher than their actual accuracy. A model that says "94% confident this is Grade 0" is not necessarily 94% accurate on cases where it gives that response. Often it is closer to 75%.

In clinical terms, that gap means patients with real disease get sent home because the model was confidently wrong.

The fix is not to make the model more accurate. The fix is to make the model honest about uncertainty. And when uncertainty is high, the system should say "a human needs to look at this one" rather than forcing an automated decision.

This concept is called ML with rejection. It is well established theoretically (Franc et al., 2024) but rarely implemented in published DR detection systems.

## What I Built

The system has four components:

**1. A CNN-based classifier.** EfficientNetB0 pretrained on ImageNet, fine-tuned on the APTOS 2019 dataset using a two-phase transfer learning schedule. The APTOS dataset contains 3,662 labelled fundus images across five DR severity grades.

**2. Monte Carlo Dropout (MC Dropout).** At inference time, instead of a single forward pass, the model runs 50 stochastic forward passes with dropout active. Each pass gives a slightly different prediction. The variance across those 50 predictions is the uncertainty score.

This works because Gal and Ghahramani (2016) showed that a network with dropout approximates Bayesian inference. The dropout masks sample different sub-networks each time, and the spread of their predictions reflects how uncertain the model is about that input.

**3. Deep Ensembles.** Three independent models trained from different random seeds. At inference, their predictions are averaged. Disagreement between members gives the uncertainty score.

Lakshminarayanan et al. (2017) showed ensembles produce well-calibrated uncertainty estimates, particularly for inputs that differ from the training distribution.

**4. Rejection mechanism.** A threshold is applied to the uncertainty score. Predictions above the threshold are withheld and flagged for human review. The rest are output as automated grades. The threshold is chosen by examining a rejection curve — a plot of accepted-set accuracy against rejection rate across all possible threshold values.

## The Results

![Model comparison](https://miro.medium.com/v2/resize:fit:1050/1*WeL7cscFZKWeECFJCfiJ5w.png)

All three methods achieved macro AUC above 0.89. The accuracy figures around 0.69 to 0.70 look modest, but this is a five-class imbalanced problem where Grade 3 has only 193 training images versus 1,805 for Grade 0. AUC is the more informative metric under these conditions.

**On calibration:** MC Dropout cut the Expected Calibration Error from 0.0457 (baseline) to 0.0223 — roughly halving the calibration error. This means the confidence scores from MC Dropout are substantially better aligned with actual accuracy. If the model says it is 80% confident, it really is close to 80% accurate on cases where it gives that confidence level.

![Reliability diagrams](https://miro.medium.com/v2/resize:fit:1050/1*ABzuaYcolfHLvgd8fK7TsQ.png)

The reliability diagrams above make this visible. A perfectly calibrated model follows the diagonal line. The baseline clearly overshoots it in the high-confidence bins — it claims more certainty than it has. The MC Dropout diagram sits much closer to the diagonal.

Temperature scaling applied post-hoc to the ensemble brought its ECE from 0.0398 to 0.0236, close to MC Dropout's level.

**On uncertainty quality:**

![Uncertainty distributions](https://miro.medium.com/v2/resize:fit:1050/1*A6NSwpi6KDPLE8cLImQ2Mg.png)

The chart above shows the uncertainty score distribution for correctly classified test images (green) versus incorrectly classified ones (red). The incorrect predictions have visibly higher uncertainty. This is the critical result that makes the rejection mechanism useful. If uncertain predictions were not more likely to be wrong, filtering by uncertainty would not help.

The separation is clearer for MC Dropout than for the ensemble on this dataset.

**On rejection:**

![Rejection curve](https://miro.medium.com/v2/resize:fit:1050/1*4Rh64Qe-BPbst95OfCXMuw.png)

At a 23% rejection rate, MC Dropout achieves an accepted-set accuracy of 0.7612. That is a 6.3 percentage point gain over the no-rejection baseline of 0.6982.

In clinical terms: out of 1,000 patients, the system grades 770 automatically with noticeably higher accuracy. The remaining 230 are referred to a human grader. No silent failures on ambiguous cases.

The rejection curve rises consistently from left to right, confirming that the rejected cases are genuinely the harder ones — not random noise.

## What I Learned Building This

**Preprocessing matters more than architecture.** I spent several weeks getting validation AUC around 0.57, which is barely above random. The model was not learning. The issue turned out to be Ben Graham's contrast enhancement preprocessing, which I had taken from the Kaggle competition and applied without checking the output. On this dataset with this normalisation pipeline, it was producing near-flat grey images. The model had nothing to learn from.

Switching to simple border cropping and normalisation without the Gaussian blur subtraction brought AUC up to 0.93 in Phase 1 training. One preprocessing change. Several weeks of confusion resolved.

**Accuracy is the wrong primary metric for medical AI.** You can have a well-performing model by accuracy and still have completely untrustworthy confidence scores. Calibration is what tells you whether the probability outputs mean anything. Most applied ML tutorials do not cover this at all.

**Class imbalance silently kills models.** Grade 3 DR has 193 training images. Grade 0 has 1,805. Without class-weighted training, the model learns to predict Grade 0 for nearly everything and still achieves 49% accuracy because that is the base rate. The model looked fine on the loss curve and completely useless on the confusion matrix. Class weights fixed it.

**Colab disconnects are inevitable. Save everything to Drive after every major step.** Over the course of this project, my Colab session died mid-training more times than I can count. The only thing that kept this manageable was saving numpy arrays, model checkpoints, and prediction results to Drive at every checkpoint. After any disconnect, recovery took three minutes instead of three hours.

**MC Dropout performed better than the ensemble on calibration for this dataset.** The literature generally reports ensembles as better calibrated than MC Dropout (Lakshminarayanan et al., 2017). My results did not replicate that. MC Dropout achieved ECE 0.0223 versus 0.0398 for the ensemble. This may reflect the limited ensemble size of three members rather than five, or specific properties of the APTOS dataset. Temperature scaling narrowed the gap but did not close it. This kind of result — where something does not go as the literature predicts — is worth noting rather than hiding.

## What This Means for Medical AI Deployment

The rejection mechanism here is a relatively simple approach: apply a threshold, refer uncertain cases, evaluate the trade-off. More sophisticated approaches exist, including learning-to-defer systems where the model learns to account for the human expert's own error rate when deciding whether to refer.

But even this simple version changes the nature of the deployed system. Instead of a black box that outputs grades, you have a system with an explicit operating point: "I will grade X% of cases automatically and refer Y% to a specialist, and you can tune this trade-off based on your clinical capacity and risk tolerance."

That transparency matters for deployment, for regulatory approval under frameworks like the EU AI Act, and for the clinicians who actually use the system.

A model that refuses to answer when it is not sure is not a weaker model. It is a more honest one.

## Technical Details

- **Dataset:** APTOS 2019 Blindness Detection (Kaggle) — 3,662 labelled fundus images, five DR severity grades, 70/15/15 stratified split
- **Architecture:** EfficientNetB0 (ImageNet) + global average pooling + Dense(256, ReLU) + MCDropout(0.4) + Dense(5, softmax)
- **Training:** Two-phase transfer learning, Adam optimiser, class-weighted categorical cross-entropy, early stopping on validation AUC
- **Uncertainty:** MC Dropout (50 passes), Deep Ensemble (3 members)
- **Calibration metrics:** ECE, Brier Score, reliability diagrams, temperature scaling
- **Code:** Python, TensorFlow 2.20, Google Colab T4 GPU

## References

- Franc, V., Prusa, D. and Voracek, V. (2024). Discriminative learning under covariate shift and the reject option. *Machine Learning.*
- Gal, Y. and Ghahramani, Z. (2016). Dropout as a Bayesian approximation. ICML 2016.
- Gulshan, V. et al. (2016). Development and validation of a deep learning algorithm for detection of diabetic retinopathy. *JAMA*, 316(22).
- Guo, C. et al. (2017). On calibration of modern neural networks. ICML 2017.
- Lakshminarayanan, B. et al. (2017). Simple and scalable predictive uncertainty estimation using deep ensembles. NeurIPS 2017.
- Leibig, C. et al. (2017). Leveraging uncertainty information from deep neural networks for disease detection. *Scientific Reports.*

*This project was completed as part of the module In26-S2-CS5801 Advanced Artificial Intelligence, MSc in Data Science and AI, University of Moratuwa.*

---

*Pathum Dilshan is an Engineer – Network Planning & Optimization at Mobitel, Sri Lanka, and an MSc Data Science & AI student at the University of Moratuwa. He writes about telecom, data and AI. Connect on [LinkedIn](https://www.linkedin.com/in/pathum-dilshan/) or visit [pmpdilshan.github.io](https://pmpdilshan.github.io/).*
