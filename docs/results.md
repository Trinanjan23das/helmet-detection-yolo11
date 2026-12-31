# Results

YOLO11n, 20 epochs, 640 px images, Tesla T4 GPU. Tested on 217 images not used in training.

| Class | Precision | Recall | mAP50 |
|---|---|---|---|
| With Helmet | 0.829 | 0.862 | 0.892 |
| Without Helmet | 0.657 | 0.739 | 0.734 |
| Overall | 0.743 | 0.800 | 0.813 |

Overall mAP50-95: 0.464

## What this means
- About 1 in 3 "Without Helmet" detections is wrong.
- About 1 in 4 riders without a helmet is missed.
- "Without Helmet" had fewer training examples, which may be one reason it is weaker.

## Road video test
On one 694-frame daytime clip, the model drew boxes in 46 frames, and each was checked by eye.

- With Helmet (40 frames): 39 correct, 1 was a cyclist without a helmet
- Without Helmet (6 frames): 5 were riders wearing helmets, 1 was a cyclist

Many visible riders were missed, so "Without Helmet" results are not reliable yet.

## Precision-recall curve (validation images)
![Precision-recall curve](BoxPR_curve.svg)

The closer a line is to the top right corner, the better. "With Helmet" scores higher than "Without Helmet".
