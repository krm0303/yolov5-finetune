# YOLOv5 Fine-Tuning for Awake and Drowsy Detection

## Project Goal

The goal of this project is to fine-tune the YOLOv5 model using custom images to detect two states: **awake** and **drowsy**.

## Project Steps

1. **Environment Setup**

- Created a virtual environment and installed required libraries from `requirements.txt`.
- Used Jupyter Notebook with Markdown to document each step clearly.

2. **Cloning YOLOv5 and Installing Dependencies**

- Cloned the YOLOv5 repository from GitHub and installed all required dependencies.
- Imported necessary libraries for model training.

3. **Data Collection and Labeling**

- Captured around 20 images for each state (awake and drowsy).
- Used **LabelImg** to annotate the images and saved the labels in the `labels` folder.

4. **Dataset Configuration**

- Created `mydataset.yaml` specifying paths for `train` and `val` sets and class names (`awake`, `drowsy`).

5. **Initial Model Training**

- Trained the model with parameters:  
  !python train.py --img 320 --batch 16 --epochs 50 --weights yolov5s.pt --name my_yolo_model
  Gradually increased epochs to 250 to improve results

6. **Monitoring**  
   Observed that all loss metrics decreased steadily, indicating good model performance.
   Charts: [link](https://app.fcnfstcpjgb.streamlit.app9xiiqlxjxjy)

7. **Data Structure Optimization**  
   Organized images and labels into `train`, `val`, and `test` folders.
   Split data: 80% training, 10% validation, 10% testing.

8. **Retraining and Fixing Issues**  
   Corrected mislabeled files that caused poor performance for the `awake` class.
   Re-labeled and re-organized the dataset properly.

9. **Final Training and Evaluation**  
   The final model successfully detected both `awake` and `drowsy` states with a confidence threshold of 0.5.
   Test results indicate satisfactory performance for both classe

## author : kasra
