# Computetr-Vision-assignwemt-02-

****Name**: **Alishba** **Pervaiz**

****ID**: **F2023376434**

**SMALL** **OBJECT** **DETECTION**

**USING** **YOLOv8**

**Baseline** **vs** **Fine**-**Tuned** **Model** **on** **the** **VisDrone** **Dataset**

Abstract
This project applies YOLOv8n to object detection in drone-view images from the VisDrone2019-DET dataset. A pretrained YOLOv8n model was used as the baseline, while a second YOLOv8n model was fine-tuned on the VisDrone training split. The fine-tuned model was trained for 30 epochs at 640-pixel image size. The final model was evaluated on the labeled test-dev split, and visual predictions were generated for the same five sample images using both models. A separate 100-image comparison records detection counts and inference speed. The results show that fine-tuning adapts the detector to VisDrone classes, although small and crowded objects remain challenging.
1. Introduction and Problem Statement
Object detection in aerial images is difficult because objects may occupy only a small number of pixels, appear at different scales, and be close together in crowded scenes. General-purpose detectors trained on everyday photographs may not recognize drone-view objects reliably. This assignment investigates whether fine-tuning a pretrained YOLOv8n detector on VisDrone data improves its suitability for this setting.
The main objective is to compare a pretrained YOLOv8n baseline with a fine-tuned YOLOv8n model. The comparison considers visual detections, detection counts, inference speed, and the fine-tuned model's precision, recall, and mean Average Precision (mAP).
2. Dataset and Preparation
The project uses VisDrone2019-DET, a drone-view object-detection dataset. The downloaded dataset contains training, validation, test-dev, and test-challenge folders. The training and validation folders include images and YOLO-format labels. The test-dev folder also contains labels and was used for the final fine-tuned model evaluation. The test-challenge folder contains images without labels in this setup, so it was not used for metric calculation.
The dataset configuration defines 10 classes: pedestrian, people, bicycle, car, van, truck, tricycle, awning-tricycle, bus, and motor. The test-dev split contains 1,610 images and 1,610 corresponding label files. The dataset YAML file was checked with Ultralytics before training.
3. Model and Experimental Setup
YOLOv8n was selected because it is a lightweight object-detection model. The baseline uses the pretrained COCO weights without VisDrone fine-tuning. The fine-tuned model starts from the same YOLOv8n pretrained weights and is trained using the VisDrone training split, with validation monitoring.
Training Parameter	Setting
Architecture / model	YOLOv8n
Initial weights	yolov8n.pt (pretrained)
Epochs	30
Image size	640 × 640
Batch size	8
Initial learning rate (lr0)	0.01
Optimizer	SGD
Device	Google Colab GPU – NVIDIA Tesla T4
Workers	2
Patience	10
Random seed	42

Training was performed with Ultralytics YOLO. The best checkpoint was saved as YOLOv8_VisDrone/weights/best.pt. The recorded training runtime was approximately 4,465.6 seconds (about 74.4 minutes).
4. Results and Evaluation
4.1 Fine-tuned model test results
The best checkpoint was evaluated on the labeled VisDrone test-dev split. The values below are test metrics, not validation metrics.
Metric	Fine-tuned test result
Precision	0.3747
Recall	0.2861
mAP@0.5	0.2529
mAP@0.5:0.95	0.1412
Inference time	3.1 ms/image (reported by evaluation run)

These results indicate that the model detects a portion of the labeled objects, but there is still room for improvement. The lower mAP@0.5:0.95 compared with mAP@0.5 shows that localization quality becomes more demanding when stricter IoU thresholds are considered. VisDrone's small objects and crowded scenes make detection challenging.
4.2 Validation results after training
The last recorded training epoch (epoch 30) reported validation precision of 0.42706, recall of 0.32496, mAP@0.5 of 0.30800, and mAP@0.5:0.95 of 0.17145. These are validation values and are kept separate from the test results above.
 
Figure 1. YOLOv8 training and validation curves generated during fine-tuning.
 
Figure 2. Confusion matrix produced by the training/validation run.
 
Figure 3. Precision–Recall curve from the training/validation run.
4.3 Baseline and fine-tuned quick comparison
Both models were run on the same first 100 test-dev images with an image size of 640 and a confidence threshold of 0.25. The baseline used selected COCO classes, while the fine-tuned model used the matching VisDrone class IDs. This quick comparison reports detection counts and runtime only; it is not an accuracy or mAP comparison.
Measure (100 images)	Baseline YOLOv8n	Fine-tuned YOLOv8n
Total detections	1,240	3,579
Average inference time	6.839 ms/image	8.191 ms/image
Calculated FPS	146.22	122.09

The fine-tuned model produced more detections on these 100 images, while the baseline had lower measured latency in this quick run. A higher detection count does not automatically mean higher accuracy because some detections may be false positives. The baseline and fine-tuned class sets are also not perfectly equivalent: COCO person was mapped approximately to VisDrone pedestrian, and several VisDrone classes have no direct COCO counterpart. Therefore, no baseline mAP or accuracy claim is made.
4.4 Five-image confidence comparison
Image	Baseline detections	Fine-tuned detections	Baseline avg. confidence	Fine-tuned avg. confidence
1	20	46	0.444	0.573
2	19	51	0.526	0.526
3	15	20	0.572	0.680
4	9	17	0.417	0.698
5	11	32	0.419	0.577

Across the five sample images, the baseline produced 74 detections and the fine-tuned model produced 166 detections. The fine-tuned model's average confidence was higher on four images and equal on one. Confidence and detection count are descriptive outputs, not substitutes for ground-truth-based accuracy.
5. Visual Results
The notebook displays ground-truth annotations, baseline predictions, and fine-tuned predictions for the same five test-dev images. The following examples are included from the saved notebook outputs.
 
Ground-truth example 1
 
Ground-truth example 2
 
Baseline prediction example 1
 
Baseline prediction example 2
 
Fine-tuned prediction example 1
 
Fine-tuned prediction example 2
6. Demo and Saved Deliverables
A short MP4 demonstration file was generated by applying the fine-tuned model to five test images and combining the annotated frames into a video. This is a visual prediction slideshow-style demo, not a live webcam demonstration. The project also saves the best and last model weights, prediction folders, training plots, CSV result files, and README.
⦁	Best model: YOLOv8_VisDrone/weights/best.pt
⦁	Last checkpoint: YOLOv8_VisDrone/weights/last.pt
⦁	Baseline and fine-tuned prediction folders
⦁	GroundTruth_Images, Baseline_Annotated_Images, and FineTuned_Annotated_Images
⦁	test_results.csv, quick_model_comparison.csv, and confidence_comparison.csv
⦁	Training curves, confusion matrix, PR curve, and Test_Performance_Graph.png
⦁	YOLOv8_Demo.mp4 and README.txt
7. Limitations
⦁	The baseline was compared numerically only for detection count and inference speed on 100 images; a fully matched baseline mAP evaluation was not completed.
⦁	The COCO-to-VisDrone class mapping is approximate. In particular, COCO person is not identical to VisDrone pedestrian, and there are VisDrone categories without direct COCO equivalents.
⦁	The quick 100-image timing results and the full test-evaluation inference time come from different evaluation runs and should not be treated as identical measurements.
⦁	The generated MP4 uses five annotated still-image frames and does not demonstrate live webcam processing.
⦁	Small, distant, overlapping, and crowded objects remain difficult and can lead to missed detections or false positives.
8. Conclusion
This assignment implemented a pretrained YOLOv8n baseline and a fine-tuned YOLOv8n detector for the VisDrone2019-DET dataset. Fine-tuning produced a model that outputs VisDrone-specific classes and achieved test precision 0.3747, recall 0.2861, mAP@0.5 0.2529, and mAP@0.5:0.95 0.1412. In the separate 100-image quick comparison, the fine-tuned model generated more detections but ran more slowly than the baseline. The experiment demonstrates the value of adapting a pretrained detector to the target dataset, while also showing that small-object detection in aerial imagery remains challenging. A future improvement would be a fully class-aligned baseline evaluation and a true real-time video test.
References
1. VisDrone2019-DET dataset, used for training, validation, and test-dev evaluation.
2. Ultralytics YOLO documentation and YOLOv8 implementation.
3. COCO dataset class definitions, used for identifying the pretrained baseline classes.
