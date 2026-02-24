# Chest X-Ray Triage and Classification

This project implements a two-stage pipeline to analyse chest X-ray on the NIH ChestX-ray dataset.

The first stage involes clinical triage i.e. assessing whether or not something is wrong with the just the x-ray. This project doesn't consider other data present in the dataset. Used a Resnet18 with GradCAM analysis to classify triage. and a similar model to do multi-label classification.

<img width="384" height="772" alt="pnormalvspabnormal" src="https://github.com/user-attachments/assets/e45e1b67-4692-4be9-847e-f5cbe5ab3219" />

<img width="1025" height="476" alt="gradcam" src="https://github.com/user-attachments/assets/fe23c7a6-d73d-4608-a921-f45529f1f385" />

AUC - 0.75 and F1 - 0.72

The second stage involved 14 class binary labelling. One image can have multiple diseases. I used a seperate Resnet34 trained on only those images that the first model classified as abnormal. Using the ground truths from the original dataset as validation.

<img width="394" height="703" alt="gradcam resnet34" src="https://github.com/user-attachments/assets/4008deb7-e782-4355-8898-8042c2426dac" />

<img width="718" height="630" alt="metrics" src="https://github.com/user-attachments/assets/bb69eec8-ad87-4fa3-a461-b84986990e44" />

Caveats:

1. Could not understand why the first model didn't look at the normal chest cavity while deciding it was normal. This inflated the recall (which is not terrible for triage but AUC may have suffered because of it).
2. Resnet18 for the second model didn't work. Didn't look at the chest cavity at all.
3. Freezing the first model and changing the last head wasn't great because it basically invalidated the first model's purpose and led to worse results.
