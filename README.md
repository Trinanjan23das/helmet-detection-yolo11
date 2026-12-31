# Helmet Detection for Two-Wheeler Riders

Detects whether two-wheeler riders are wearing helmets in recorded road videos, using YOLO11n and OpenCV.

## How it works
1. Downloads two helmet datasets from Roboflow
2. Merges them into two classes: With Helmet and Without Helmet
3. Fine-tunes YOLO11n for 20 epochs on a Colab T4 GPU
4. Finds motorcycles with a second model and keeps helmet boxes near a rider

## Data
| Split | Images |
|---|---|
| Train | 2,252 |
| Validation | 435 |
| Test | 217 |

## Results on the test images
| Class | Precision | Recall | mAP50 |
|---|---|---|---|
| With Helmet | 0.829 | 0.862 | 0.892 |
| Without Helmet | 0.657 | 0.739 | 0.734 |
| **Overall** | **0.743** | **0.800** | **0.813** |

Overall mAP50-95 is 0.464. The model is weaker at finding riders without helmets, which had fewer training examples (1,620 boxes against 2,660).

## Road video test
On one 694-frame clip, 39 of 40 "With Helmet" frames were correct, but none of the 6 "Without Helmet" frames showed a motorcyclist without a helmet. Many visible riders were also missed.

## More details
- [Full results](docs/results.md)
- [Project report (PDF)](report/Helmet_Detection_Report.pdf)
- [Slides (PowerPoint)](slides/Helmet_Detection_Slides.pptx)
- [Dataset details](data/manifests/datasets.md)

## Why there are two versions
My first model scored about 0.95 on a different dataset with 13 classes, but on road video it labelled a white car as a helmet. This version uses two clear classes and checks for a motorcycle first. The scores can't be compared directly, because the test images are different.

## How to run
1. Open `notebooks/Helmet_Detection_Colab.ipynb` in Google Colab
2. Select a GPU runtime
3. Add your own Roboflow API key when asked
4. Run the cells in order

## Limitations
- About a third of "Without Helmet" detections on the test images are wrong
- Works on recorded video, not a live camera
- Night, rain and crowded traffic have not been tested

## Next steps
- Add more images of riders without helmets
- Train for longer and compare the results

## Datasets
- [Bike Helmet Detection](https://universe.roboflow.com/bike-helmets/bike-helmet-detection-2vdjo)
- [Helmet and no helmet rider detection](https://universe.roboflow.com/gw-khadatkar-and-sv-wasule/helmet-and-no-helmet-rider-detection) (CC BY 4.0)

## Author
Trinanjan Das, B.Tech IT, IEM Kolkata. AI assistants were used for coding help.
