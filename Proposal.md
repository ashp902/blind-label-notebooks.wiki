# Accessible Food Label Reader – Voice-Interactive Mobile Vision App  
**Course:** CS663 – Computer Vision  
**Team:** Group 3  
**Members:**  
- Ashish Padavala  
- Sai Vijay Nagarur  
- Sushrutha Koyyalamudi  
- Manthankumar Patel  

---

## Section 1 – Goal Statement

Reading and understanding product labels is a major challenge for individuals with low vision or blindness.  
Important details such as ingredients, allergens, nutritional values, and expiry dates are often printed in small fonts or low-contrast colors, making them inaccessible without assistance.

This project aims to develop an Android application that enables visually-impaired users to read and understand food product labels independently.  
Instead of relying on live camera scanning, the system uses captured images of both the front and back of a product.  
The user simply takes two photos, and the app analyzes these images to extract and vocalize all important label information through Text-to-Speech (TTS) output.

---

## Section 1.1 – Input

### Typical Input
The system takes as input two images per product:

1. **Front Image** – Shows the product name, branding, and sometimes key nutrition highlights.  
2. **Back Image** – Contains the detailed ingredient list, nutrition facts, allergen information, and expiry date.

Examples of typical inputs include:  
- The front and back of a cereal box.  
- The back label of a juice carton showing “Ingredients” and “Best Before” text.  
- The front and back of a snack or chocolate package.

### Operating Conditions / Constraints
To achieve reliable text detection and reading, the following conditions are expected:

- **Good lighting:** Images should be taken in well-lit environments with minimal glare or shadow.  
- **Camera alignment:** The package should be held roughly flat and within ± 10 degrees of facing directly toward the camera.  
- **Rotation:** The product should not be tilted or rotated more than ± 10 degrees.  
- **Surface type:** Works best on flat or slightly curved packages such as boxes, cartons, and pouches.  
- **Contrast:** The text should have high contrast with the background — either dark text on a light surface or light text on a dark surface.  
- **Focus:** The image must be in focus with clear, legible text.

<img width="287" height="398" alt="image" src="https://github.com/user-attachments/assets/f6706914-e861-4971-9532-457d0cc4e195" />
<img width="283" height="397" alt="image" src="https://github.com/user-attachments/assets/301d0d3a-5b36-48a6-aeec-766d32e506d7" />

---

## Section 1.2 – Output

The application produces two forms of output to maximize accessibility:

1. **Large-Font Text Display**  
   - Recognized text from captured images is displayed in large, bold, high-contrast font.  
   - Users can scroll through the text to read it manually if they have partial vision.  

2. **Text-to-Speech (Audio Output)**  
   - The extracted content is spoken aloud using the device’s TTS engine.  
   - Spoken output includes:  
     - Product name (from front image)  
     - Ingredients (major or all, depending on user preference)  
     - Nutritional information (calories, fats, sugars, proteins)  
     - Expiry or use-by date (if visible)  
     - Allergen warnings or hazardous ingredient alerts  


---

## Section 2 – Development Platform and Target Device

- **Development Environment:** Android Studio (Kotlin & Java)  
- **Frameworks:** TensorFlow and OpenCV  
- **Target Device:** RealMe X2 Pro (running Android 12)

---

## Section 3 – Algorithms

### 3.1 Overview
The proposed system consists of three major algorithmic components:

1. **Label Region Detection** – Locate portions of the product image that actually contain readable text.  
2. **Optical Character Recognition (OCR)** – Extract printed text from each detected region using a pretrained OCR engine.  
3. **Result Processing and Speech Output** – Clean and structure recognized text into meaningful sections (ingredients, nutrition facts, expiry date etc.) and convert it into accessible voice output.

The novelty of this work lies in the **Label Region Detection** stage, where the algorithm combines contour-based segmentation and color-contrast heuristics to automatically isolate the most information-dense areas on the product images.  
The OCR and TTS components use established open-source libraries, but their integration into an accessibility-focused Android app provides the practical innovation.

### 3.2 Label Region Detection

**Goal:** Identify rectangular or blob-like zones in the image that are likely to contain printed label text.

**Method:**

1. **Pre-processing**  
   - Convert RGB image to grayscale and apply a bilateral filter to reduce noise while preserving edges.  
   - Perform adaptive thresholding (Gaussian) to accentuate high-contrast printed areas.  

2. **Edge and Contour Analysis**  
   - Use Canny edge detection to locate strong boundaries.  
   - Apply `findContours()` in OpenCV.  
   - Filter contours based on geometric constraints: aspect ratio between 1.5 and 10 and area > 3 % of total image.  

3. **Color-Blob Heuristics**  
   - Perform color clustering (k = 5) using k-means in Lab color space.  
   - Compute a color-area histogram and keep blobs with highest variance between foreground and background luminance.  
   - Reference: [OpenCV Color Blob Detection Sample](https://github.com/opencv/opencv/tree/master/samples/android/color-blob-detection)  

4. **Region Selection**  
   - Merge overlapping candidate boxes with `cv2.boundingRect()` and non-max suppression.  
   - Top *N* regions (default = 5) are cropped as sub-images for OCR.  
   - Parameter `Detect_Number_Label_Areas` can be adjusted experimentally.  

This approach balances efficiency and robustness for flat or slightly curved packages under good lighting.

### 3.3 Optical Character Recognition (OCR)

**Goal:** Convert printed characters within each detected label area into digital text.

**Method:**  
- Use the open-source **Tesseract OCR Engine** maintained by Google.  
- Integration references:  
  1. [Making an OCR Android App Using Tesseract](http://gaut.am/making-an-ocr-android-app-using-tesseract/)  
  2. [Android-OCR GitHub Repository](https://github.com/rmtheis/android-ocr)

**Steps:**  
1. Convert label sub-image to binary (Otsu threshold).  
2. Resize to ≥ 300 DPI equivalent to improve recognition.  
3. Use English language model (`eng.traineddata`).  
4. Post-process OCR output to remove line breaks, normalize spacing, and fix common misreads (“0 → O”, “l → 1”).  

### 3.4 Text Analysis and Structuring

**Goal:** Organize the raw OCR text into meaningful information sections.

**Algorithmic Steps:**

1. **Keyword-Based Segmentation** – Search for anchors like *Ingredients*, *Nutrition Facts*, *Best Before*, *Use By* using case-insensitive regular expressions.  
2. **Ingredient Parsing** – Split ingredients by commas / semicolons and estimate “major” ones by order and percentage (e.g., *Sugar (40 %)*).  
3. **Nutritional Value Extraction** – Detect numeric values adjacent to keywords using pattern ``\d+(\.\d+)?\s*(g|mg|kcal)``.  
4. **Expiry Date Detection** – Apply regex ``(Best Before|Use By|Expiry)\s*[:\-]?\s*\w+\s*\d{4}`` and validate with calendar logic.  
5. **Allergen Check** – Compare extracted words against a local SQLite allergen list (Milk, Peanuts, Soy etc.).  
6. **Hazard Check** – Match against a predefined hazardous ingredient dictionary (e.g., Artificial Color E102, Aspartame).  

This rule-based NLP approach is simple, interpretable, and works entirely on-device without cloud processing.

### 3.5 Reporting Results to User

The processed information is returned to the user in two accessible formats:

1. **Visual Display**  
   - Large black text on white background inside a `ScrollView`.  
   - Adjustable font scaling (18 – 32 sp).  

2. **Audio Output**  
   - Generated using Android `TextToSpeech` API.  
   - Reference: [Android TextToSpeech Documentation](https://developer.android.com/reference/android/speech/tts/TextToSpeech)  
   - Narration order: Product → Allergen Warnings → Major Ingredients → Nutrition → Expiry / Usage.  
   - User can replay or stop speech using hardware volume buttons.  

---

## References

1. [OpenCV Documentation – Contours and Color Blob Detection](https://github.com/opencv/opencv/tree/master/samples/android/color-blob-detection)  
2. [Tesseract OCR Engine (Google)](https://github.com/tesseract-ocr/tesseract)  
3. [Android OCR Integration Tutorial – Gaut Am](http://gaut.am/making-an-ocr-android-app-using-tesseract/)  
4. [Android TextToSpeech API Reference](https://developer.android.com/reference/android/speech/tts/TextToSpeech)  
5. FDA Database for Food Additives and Allergens – used to compile the predefined ingredient lists.

---

## Section 4 – GUI Interface

### Application Setup Interface
<img width="244" height="523" alt="image" src="https://github.com/user-attachments/assets/9a708f26-07cb-4a89-927c-b469258b87b9" />
<img width="243" height="556" alt="image" src="https://github.com/user-attachments/assets/75619d69-4256-48ae-8102-5c5599cb50c7" />
<img width="291" height="667" alt="image" src="https://github.com/user-attachments/assets/e5ddb8fd-9002-4a00-8bd4-039df40c462c" />
<img width="261" height="661" alt="image" src="https://github.com/user-attachments/assets/954c969e-be51-47e0-a390-628db2d1919c" />
<img width="293" height="649" alt="image" src="https://github.com/user-attachments/assets/60ef05a0-b838-4349-b5c4-41b9ab12d438" />
<img width="293" height="648" alt="image" src="https://github.com/user-attachments/assets/959a201c-8c49-4188-b50f-49f1cc4f7744" />

### Live Camera Capturing Screen
<img width="363" height="816" alt="image" src="https://github.com/user-attachments/assets/372321fd-d052-4953-8078-f6e2797ef9ad" />
<img width="304" height="715" alt="image" src="https://github.com/user-attachments/assets/c0ae56ac-ba27-4b86-9920-9b23040f2e2d" />

### Results Screen
<img width="351" height="803" alt="image" src="https://github.com/user-attachments/assets/2c535883-5e3c-4c16-a04c-4cdf5ba72730" />

### Interactive Voice Mode
<img width="354" height="764" alt="image" src="https://github.com/user-attachments/assets/97375fb8-7602-44ff-a767-7edf96351379" />
