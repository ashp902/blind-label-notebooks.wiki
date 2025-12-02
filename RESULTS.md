This page summarizes the training performance and evaluation results of our Custom OCR Model (CNN + BiLSTM + CTC) and the fine-tuned Gemini / Qwen-VL model for nutrition table detection and understanding.

The figure below shows an example of the Nutrition Table Detection Ground Truth from our annotated dataset.
It demonstrates correct bounding-box extraction of text regions used to train our OCR model.

<img width="600" height="469" alt="image" src="https://github.com/user-attachments/assets/59b316d4-85cb-4226-9a85-892164590e77" />

# Fine-Tuned Model Prediction

The following output shows the model correctly identifying the Nutrition Information region from a curved can label.
Despite blur, curvature, and low contrast, the model successfully localizes the text block.

<img width="567" height="346" alt="image" src="https://github.com/user-attachments/assets/f327b275-e94e-444b-be99-a1258ec31a1e" />


# Training Metrics (TensorBoard)

We trained our custom OCR model using TensorFlow/Keras for 50+ steps as part of the initial training cycle.

Below are the core training metrics captured from TensorBoard.

### Training Loss Curve

Loss drops significantly from ~75 to ~55 during the first 50 training steps, showing that the model is learning meaningful text features.


### Mean Token Accuracy (Training)

Token-level accuracy steadily improves from ~0.15 to ~0.23 during early training.
This indicates the model is correctly predicting more characters as training progresses.

### Gradient Norm

Gradient norms remain well-controlled and gradually decrease, showing that the model is training stably without exploding gradients

### Learning Rate Decay (Cosine Schedule)

The learning rate follows a cosine decay schedule, decreasing smoothly over the training run.

### Additional Metrics: Entropy, Epoch Progress

These plots show stable convergence and confirm that the model generalizes without severe overfitting.
Training Entropy & Epoch Progress

### Evaluation Metrics (Validation Phase)

The evaluation loss and evaluation entropy decrease gradually during validation, confirming that the model generalizes to unseen examples.
<img width="915" height="172" alt="image" src="https://github.com/user-attachments/assets/eff87936-0a26-4dfb-956f-0ee232fed640" />

<img width="1052" height="166" alt="image" src="https://github.com/user-attachments/assets/d388ec4c-9fc8-472c-8502-5111e1928625" />

<img width="633" height="135" alt="image" src="https://github.com/user-attachments/assets/1d293110-8e22-4d5f-92a9-2232b22fc913" />



### **Final Training Summary:**

<img width="682" height="338" alt="image" src="https://github.com/user-attachments/assets/09516f4b-4282-4c4b-9a50-9f5e8760ed25" />


Key Observations
1. Stable convergence
1. No exploding gradients
1. Cosine LR schedule functioning correctly
1. Strong region detection performance
1. Good early-stage OCR performance
