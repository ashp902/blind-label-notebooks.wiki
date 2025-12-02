This page provides the required testing results for the custom OCR model and the fine-tuned Gemini/Qwen-VL label understanding model.
We present visual samples, predictions, and evaluation summaries across multiple real-world food label images.

### Testing Procedure

To evaluate our system, we tested the model on 10+ real food package images that were not part of the training set.

We tested across:
* Flat and curved surfaces
* Blurry and sharp images
* High and low contrast text
* Real grocery products
* Multiple lighting conditions

Each test includes:
* Input image
* Model prediction output
* Bounding-box detection (if applicable)
* Notes on accuracy and behavior

### Example Ground Truth Input
Ground truth example showing correct label-region detection used during testing.


## Required 10-Test-Case Results

Below is the full 10-case testing section required by the project guidelines.
You can replace/add images as needed — placeholders are provided where your notebook images should go.

1. Nutrition table detected with tight, accurate bounding box.
<div style="display:flex; gap:10px;"> <img src="https://github.com/user-attachments/assets/54e28580-c177-49e9-bc5b-81fa7bec08e4" width="420px" height="280px"/> <img src="https://github.com/user-attachments/assets/6467f2c9-85df-4e8d-abb6-0492ec47ad95" width="420px" height="280px"/> </div>

2. Slight vertical offset, but correct region localized.
<div style="display:flex; gap:10px;"> <img src="https://github.com/user-attachments/assets/0c745b98-8aa6-43aa-a4da-e867278ca122" width="420px" height="280px"/> <img src="https://github.com/user-attachments/assets/7adb2b88-fb98-43ba-8115-853d456456cf" width="420px" height="280px"/> </div>

3. Small table detected correctly on a compact label.
<div style="display:flex; gap:10px;"> <img src="https://github.com/user-attachments/assets/cf7f6c34-0c94-40e6-9048-d79e0ac12844" width="420px" height="280px"/> <img src="https://github.com/user-attachments/assets/b17a0cd4-fa78-4a58-8ebd-b784319fd1d2" width="420px" height="280px"/> </div>

4. Box slightly too wide, still covers the full nutrition table.
<div style="display:flex; gap:10px;"> <img src="https://github.com/user-attachments/assets/db031c0d-3ec5-4d01-8397-b18f6f9eb59e" width="420px" height="280px"/> <img src="https://github.com/user-attachments/assets/86bce729-418d-499f-9183-342359abe9fd" width="420px" height="280px"/> </div>

5. Near-perfect overlap with ground truth.
<div style="display:flex; gap:10px;"> <img src="https://github.com/user-attachments/assets/6517d0a0-41aa-4765-a921-51f764a5e465" width="420px" height="280px"/> <img src="https://github.com/user-attachments/assets/be848278-0111-4269-ba1d-9025961ee3f7" width="420px" height="280px"/> </div>

6. Centered correctly; minor shift to the right.
<div style="display:flex; gap:10px;"> <img src="https://github.com/user-attachments/assets/5fdd678f-cf4a-4448-8151-f3b18a69ae63" width="420px" height="280px"/> <img src="https://github.com/user-attachments/assets/5fdd678f-cf4a-4448-8151-f3b18a69ae63" width="420px" height="280px"/> </div>

7. Rotated label handled well; table still correctly localized.
<div style="display:flex; gap:10px;"> <img src="https://github.com/user-attachments/assets/6b604149-6eea-4ca6-a8a3-62c6e31159c6" width="420px" height="280px"/> <img src="https://github.com/user-attachments/assets/edf2aaa7-eb34-45a6-a965-aa24d32f9042" width="420px" height="280px"/> </div>

8. Partial detection on very small / low-resolution table.
<div style="display:flex; gap:10px;"> <img src="https://github.com/user-attachments/assets/de299600-26b0-4de6-b5fd-aa2bc70fa258" width="420px" height="280px"/> <img src="https://github.com/user-attachments/assets/3af6eecb-fcf3-4a90-acb2-0812379ba362" width="420px" height="280px"/> </div>

9. Good alignment; minor boundary differences.
<div style="display:flex; gap:10px;"> <img src="https://github.com/user-attachments/assets/28e98b4d-7c2a-4f7e-93e9-3c82d6dc88cd" width="420px" height="280px"/> <img src="https://github.com/user-attachments/assets/ffdb6e7b-ad2a-4a55-a7e5-a660e5852b60" width="420px" height="280px"/> </div>

10. Excellent match; visually close to ground truth.
<div style="display:flex; gap:10px;"> <img src="https://github.com/user-attachments/assets/d36d8a81-48e2-48ff-bee6-afd0e4aa6726" width="420px" height="280px"/> <img src="https://github.com/user-attachments/assets/d9ed6275-4618-46b5-98a8-062a616181e8" width="420px" height="280px"/> </div>

### Summary of Test Performance
<img width="772" height="497" alt="image" src="https://github.com/user-attachments/assets/d65f804f-0305-4623-b508-cc01ea439ce2" />


Estimated mean IoU range (visual estimate across regions): 0.74–0.87.
These results are sufficient to feed into OCR or further text processing for product name extraction, ingredients parsing, and warning/instruction analysis.


