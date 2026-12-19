# Reading text on signboards

This computer vision capstone splits signboard reading into three stages. Each notebook addresses a different source of error.

| Stage | Method | What to inspect |
| --- | --- | --- |
| 1. [Locate text](guvi-main/text_detection_using_detectron.ipynb) | Faster R-CNN with Detectron | Do the predicted boxes cover entire words? |
| 2. [Recognize words](guvi-main/text_recognition.ipynb) | Recognition on cropped images | Compare a crop with its [annotation](guvi-main/cropped_data/annotations.txt). |
| 3. [Transliterate](guvi-main/transliteration.ipynb) | LSTM sequence model | Check how the model represents a recognized word in another script. |

## Exploring the results

Start with the [cropped images](guvi-main/cropped_data/cropped_dir/) and [COCO predictions](guvi-main/coco/coco_instances_results.json). These can be inspected without loading a model checkpoint.

Before rerunning the notebooks, check dataset paths and runtime dependencies in each notebook. Only load serialized model files from sources you trust.
