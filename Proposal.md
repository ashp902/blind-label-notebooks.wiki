# Accessible Food Label Reader – Voice Interactive Vision App  

**Course:** CS663 – Computer Vision   
**Team:** Group 3  
**Members:**  
- Ashish Padavala  
- Sai Vijay Nagarur  
- Sushrutha Koyyalamudi  
- Manthankumar Patel  

---

## Section 1 – Goal Statement

Blind and low-vision individuals face significant barriers when shopping for packaged food products. Essential information—ingredients, nutrition facts, allergen warnings, expiry dates, and usage instructions—is printed in small fonts that are inaccessible without sighted assistance. This dependency limits their ability to make independent dietary choices and poses serious health risks when allergen information cannot be verified.

The Accessible Food Label Reader solves this problem by enabling users to capture images of food package labels and receive immediate voice-based summaries of critical information. The app extracts and vocalizes key details customized to user preferences: ingredients (major or all), nutritional values (protein, calories, fats, sugars), harmful additives, expiry dates, and usage instructions.

A critical safety feature is the personalized allergy alert system. Users create an allergy profile, and when scanning products containing known allergens, the system immediately provides an audible warning before reading other information. This empowers visually impaired users to shop independently and safely without relying on others.

---
## Section 1.1: INPUT

### Typical Input Images

The system processes two images per product:

1. **Front Image** – Captures the product name, branding, and key nutrition highlights.  
2. **Back Image** – Contains the ingredient list, nutrition facts table, allergen warnings, expiry date, and usage instructions.

Examples of typical input scenarios:
- Front and back panels of a cereal box
- Ingredient and nutrition label on a juice carton showing "Best Before" date
- Complete label information from snack or chocolate packaging
- Canned food product labels (front brand label and back nutrition panel)

### Operating Conditions and Constraints

To ensure reliable text detection, extraction, and recognition, the following operating conditions are required:

- **Good lighting:** Images must be captured in well-lit environments with minimal glare, shadows, or reflections on the package surface.
- **Camera alignment:** The package should be held flat and facing the camera within ± 10 degrees of parallel alignment.
- **Rotation tolerance:** The product should not be tilted or rotated more than ± 10 degrees from upright orientation.
- **Surface type:** Optimized for flat or slightly curved packages such as boxes, cartons, pouches, and cans.
- **Text contrast:** High contrast required—either dark text on light/white background OR light text on dark background.
- **Image focus:** Text must be sharp and legible with no motion blur or out-of-focus areas.
- **Distance:** Package should fill 60-80% of the camera frame for optimal text capture.

### Example Input Images

**Figure 1.1a: Front of product package showing brand name with proper lighting and alignment**

![Front of cereal box with brand name and product image, demonstrating good lighting and straight-on camera alignment](https://github.com/user-attachments/assets/f6706914-e861-4971-9532-457d0cc4e195)

**Figure 1.1b: Back of product package showing ingredients list and nutrition facts**

![Back of cereal box showing ingredients list and nutrition facts table with clear, high-contrast text meeting all operating constraints](https://github.com/user-attachments/assets/301d0d3a-5b36-48a6-aeec-766d32e506d7)

**Figure 1.1c: Unconventional design with stylized text and non-uniform backgrounds**  

![Front of artistic snack package with unconventional design, bright color palette, and non-uniform text placement](https://foodwatch.com.au/images/stories/p-labelling/NIP_Milk__Ldpe.jpg)  

**Figure 1.1d: Label with clear boundaries between text blocks**

![Product back label showing well-defined rectangular text blocks for ingredients, nutrition facts, and allergens](https://iastate.pressbooks.pub/app/uploads/sites/51/2021/05/package-example-back.png)  

**Figure 1.1e: Curved surface example (bottle or can label)**

![Curved bottle surface showing wrap-around text, slightly distorted at edges but within acceptable range for OCR processing](https://lh3.googleusercontent.com/proxy/gYYMoflMHUwt5oLRdH6zuTHP2sXwkbFSqsjrU4K23bSyP2yzGR1Cya_Ca0iZvuNue062mJbPBCQfOiCWAZvWdWTPehvV_-BvJ9j9Ll8rhmHN-rJNfEYAUlrjr0NW6Niknxx5FJg07POnM1QXCmL46igyMb-ttw)

---
## Section 1.2: OUTPUT

The application delivers information through two complementary output modes to maximize accessibility for users with varying degrees of visual impairment:

### 1. Large-Font Text Display
- Extracted text is displayed in large, bold, high-contrast font (black text on white background or vice versa)
- Text is presented in a scrollable view for users with partial vision
- Information is organized into clear sections: Product Name, Ingredients, Nutrition Facts, Allergens, Expiry Date, and Usage Instructions
- Font size adjustable through accessibility settings

### 2. Text-to-Speech (Audio Output)
- All extracted content is converted to speech using Android's native TextToSpeech (TTS) engine
- Information is vocalized in prioritized order based on user preferences
- **Primary spoken output includes:**
  - **Allergen Alert** (if detected based on user's allergy profile) – announced first and emphasized
  - **Product Name** (from front image)
  - **Ingredients** (major ingredients only or complete list, based on user preference)
  - **Key Nutritional Information** (calories, protein, fats, sugars – customizable selection)
  - **Harmful Ingredients** (artificial additives, carcinogens, if detected and enabled in preferences)
  - **Expiry/Use-by Date** (if visible and enabled)
  - **Usage Instructions** (e.g., "refrigerate after opening", "use within 2 days" – if enabled)

### Output Customization
Users can configure which information categories are read aloud.

---
## Section 2: DEVELOPMENT PLATFORM AND TARGET DEVICE

### Development Environment
- **IDE:** Android Studio (latest stable version)
- **Programming Languages:** Kotlin (primary) and Java
- **Minimum SDK:** API 26 (Android 8.0 Oreo)
- **Target SDK:** API 33 (Android 13)
- **Compile SDK:** API 33

### Frameworks and Libraries
- **TensorFlow Lite:** Version 2.14.0 for on-device machine learning inference
- **ML Libraries:** For text recognition and OCR capabilities
- **Gemini API:** Fine-tuned model for intelligent text extraction and food label understanding
- **OpenCV for Android:** Version 4.8.0 for image preprocessing and computer vision operations
- **AndroidX Libraries:** CameraX for camera integration, Material Design 3 components

### Target Testing Devices
- **Primary Device:** Realme X2 Pro
  - Android Version: 12 (ColorOS)
  - RAM: 8GB
  - Camera: 64MP quad-camera system
  - Screen: 6.5" FHD+ display

- **Android Virtual Device (AVD):**
  - Device: Pixel 6 Pro
  - API Level: 33 (Android 13)
  - Target: Google APIs
  - ABI: x86_64

### Additional Tools
- **Version Control:** Git and GitHub for repository management
- **Model Training:** Google Colab for fine-tuning Gemini model
---
## Section 3: ALGORITHMS

### 3.1 Overview

This is a **computer vision-driven** application that processes food package images through a deep learning pipeline with four major components:

1. **Label Region Detection** – Locate text-containing areas using OpenCV
2. **Text Recognition via Custom-Trained OCR Model** – Extract text using our model built from scratch
3. **Information Extraction** – Parse text into structured categories (ingredients, nutrition, allergens)
4. **Accessible Output** – Deliver results via large-text display and text-to-speech
5. **Interactive Q&A via Fine-Tuned Gemini** – Enable natural language queries about scanned products (Extra Credit)

**Key Innovation:**

We are **building our own deep learning OCR model from scratch** using TensorFlow/Keras. This is **NOT a pre-existing model**—we design the architecture, collect 5,000+ food label images, manually annotate them, and train specifically for food package text recognition. The model handles challenges like small fonts, varied layouts, and low-contrast backgrounds that generic OCR cannot handle effectively.

Additionally, we are **fine-tuning Gemini** to enable intelligent Q&A interactions after scanning, allowing users to ask natural language questions about the product information.

### 3.2 Label Region Detection

**Goal:** Extract text-containing regions from package images for the deep learning model.

**Method:**
- Grayscale conversion and bilateral filtering to reduce noise
- Canny edge detection + `findContours()` to identify text boundaries
- Filter by aspect ratio (1.5-10) and minimum area (>3% of image)
- Extract top 5 regions (adjustable parameter: `Detect_Number_Label_Areas`)
- Reference: [OpenCV Contours Tutorial](https://docs.opencv.org/4.x/d4/d73/tutorial_py_contours_begin.html)

### 3.3 Custom Deep Learning OCR Model (Built from Scratch)

**Goal:** Recognize text from label regions using our **custom-built OCR model trained from scratch**.

**Building Our Model from Scratch:**

**Architecture:**
- Custom CNN-LSTM-CTC architecture built using TensorFlow/Keras
- **NOT using any pre-existing OCR model** – this is designed and trained entirely by our team
- Architecture layers:
  - Convolutional layers for feature extraction from text images
  - Bidirectional LSTM layers for sequence modeling
  - CTC (Connectionist Temporal Classification) decoder for variable-length text output
- Output: Character sequences with confidence scores

**Dataset Creation:**
- 5,000+ real food label images across categories (cereals, snacks, beverages, canned goods, dairy)
- Manual ground truth annotation for all text regions
- Includes diverse fonts, sizes, layouts, and backgrounds
- Dataset hosted on Google Drive with full documentation

**Data Augmentation (Expanding to 25,000+ training samples):**

We apply extensive augmentation to handle real-world scanning conditions:
- **Geometric Transformations:** Rotation (±15°), perspective distortion, random cropping (0.8-1.2×)
- **Lighting Variations:** Brightness adjustment (±30%), contrast variation (0.7-1.3×), shadow/glare simulation
- **Image Quality:** Gaussian blur, motion blur, noise addition, JPEG compression artifacts
- **Text-Specific:** Font weight variation, elastic distortion, random occlusion

This ensures robust performance under varied lighting, camera angles, and package conditions encountered in real grocery stores.

**Training Configuration:**
- Platform: Google Colab Pro with GPU (Tesla T4/V100)
- Framework: TensorFlow 2.14 + Keras API
- Loss Function: CTC loss for sequence-to-sequence learning
- Optimizer: AdamW with cosine learning rate decay
- Training Duration: 80-100 epochs with early stopping
- Batch Size: 32 images
- Validation Split: 80% training, 20% validation
- Target Performance: <5% Character Error Rate (CER)

**Model Deployment:**
- Convert trained model to TensorFlow Lite (.tflite) format for mobile deployment
- Post-training INT8 quantization for faster inference (<100ms per region)
- Final model size: <50MB for efficient on-device storage
- All inference runs on-device (no cloud calls required for privacy)

**References:**
- [TensorFlow Lite for Android](https://www.tensorflow.org/lite/android)
- [CTC Loss Guide](https://distill.pub/2017/ctc/)
- [Data Augmentation Tutorial](https://www.tensorflow.org/tutorials/images/data_augmentation)

### 3.4 Information Extraction and Analysis

**Goal:** Parse recognized text into structured information categories using NLP.

**Processing Pipeline:**

1. **Section Detection**  
   - Use regex patterns to identify section boundaries:
     - `(Ingredients?|Contains)[:\s]` → Ingredients section
     - `(Nutrition Facts?|Nutritional Information)` → Nutrition table
     - `(Best Before|Use By|Expiry)[:\s]` → Date information
     - `(Allergen|May Contain)` → Allergen warnings

2. **Ingredient Parsing**  
   - Split ingredient list by commas/semicolons
   - Identify major ingredients (first 3-5 items by order)
   - Extract percentage values when present: `Sugar (40%)`

3. **Nutrition Extraction**  
   - Pattern matching for nutrient-value pairs: `(Protein|Fat|Sugar|Calories)\s*:\s*(\d+\.?\d*)\s*(g|mg|kcal)`
   - Extract key values: calories, protein, fats, sugars

4. **Expiry Date Recognition**  
   - Handle multiple formats: DD/MM/YYYY, "Best Before JAN 2026", MM-YYYY
   - Validate using calendar logic

5. **Personalized Allergen Check**  
   - Load user's allergen profile from local SQLite database
   - Compare extracted ingredients against common allergens: Milk, Eggs, Peanuts, Tree Nuts, Soy, Wheat, Fish, Shellfish, Sesame
   - Generate priority alert if allergen detected

6. **Harmful Ingredient Detection**  
   - Match against database of concerning additives:
     - Artificial colors (E102-E180)
     - Preservatives (E200-E297)
     - Known carcinogens (user-configurable)

**Implementation:** All processing on-device using Kotlin/Java, <500ms processing time

### 3.5 Accessible Output Generation

**Goal:** Deliver information through dual accessible output modes for blind and low-vision users.

**Two Output Modes:**

**1. Visual Display (for partial-vision users)**
- Large sans-serif font (24-32sp, adjustable via accessibility settings)
- Section headers for organization: Product Name, Allergens, Ingredients, Nutrition, Expiry, Instructions
- Red-highlighted allergen warnings for emphasis

**2. Text-to-Speech Audio Output**
- Android native `TextToSpeech` API
- Narration order (prioritized for safety):
  1. Allergen Alert (if detected)
  2. Product Name
  3. Ingredients (major or all, based on preference)
  4. Key Nutrition (calories, protein, fats, sugars - user-selected)
  5. Expiry Date (if enabled)
  6. Usage Instructions (if enabled)
- User controls: play/pause, skip section, replay, adjust speed (0.5-2.0×)
- Reference: [Android TextToSpeech Documentation](https://developer.android.com/reference/android/speech/tts/TextToSpeech)

**User Preference Customization:**
- Select which information categories to read aloud
- Choose "major ingredients only" vs. complete ingredient list
- Enable/disable harmful ingredient warnings
- Adjust speech rate and volume
- All preferences stored in SharedPreferences for persistence

### 3.6 Fine-Tuned Gemini for Interactive Q&A (Extra Credit: 30 Points)

**Goal:** Enable natural language interaction with scanned food label information through an intelligent conversational interface.

**Purpose:**  
After successfully scanning and extracting all product information using our custom OCR model, users can ask questions about the food in natural language rather than listening to a fixed sequence. This provides personalized, context-aware responses tailored to individual dietary concerns.

**Implementation:**

**Fine-Tuning Process:**
- Base Model: Gemini Pro with multimodal capabilities
- Training Data: Custom Q&A dataset created from food label information
  - 2,000+ question-answer pairs covering: ingredient queries, nutritional concerns, allergen questions, dietary restrictions, preparation instructions

**User Interaction Flow:**
1. User scans product → OCR extracts all information
2. User activates voice/text Q&A mode
3. User asks question: "Can I eat this if I'm lactose intolerant?"
4. Fine-tuned Gemini analyzes extracted information + user query
5. Provides natural language answer: "No, this product contains milk and whey protein, which are dairy ingredients. It's not suitable for lactose intolerance."

**Example Interactions:**

*User: "Is this safe for my diabetes?"*  
Gemini: "This product contains 12g of sugar per serving, which is moderate. The total carbohydrate content is 28g. Please check with your doctor about your specific daily limits."

*User: "What's the main protein source?"*  
Gemini: "The main protein source is whey protein isolate, listed as the second ingredient at 25% of the product."

**Technical Implementation:**
- API Integration: Gemini API via REST calls (asynchronous)
- Input: JSON payload with extracted product data + user question
- Output: Natural language response
- Fallback: If Gemini unavailable, use rule-based keyword matching
- Privacy: User can choose on-device-only mode (disables Gemini, uses local rules)

**References:**
- [Gemini API Documentation](https://ai.google.dev/gemini-api/docs)
- [Fine-Tuning Guide](https://ai.google.dev/gemini-api/docs/model-tuning)

**Why This Adds Value:**  
Instead of rigid, pre-programmed output sequences, users get personalized, conversational responses that directly address their specific dietary concerns, making the app more accessible and user-friendly for the visually impaired community.
---

## References for Alogrithms

1. [OpenCV Documentation – Contours and Color Blob Detection](https://github.com/opencv/opencv/tree/master/samples/android/color-blob-detection)  
2. [Tesseract OCR Engine (Google)](https://github.com/tesseract-ocr/tesseract)  
3. [Android OCR Integration Tutorial – Gaut Am](http://gaut.am/making-an-ocr-android-app-using-tesseract/)  
4. [Android TextToSpeech API Reference](https://developer.android.com/reference/android/speech/tts/TextToSpeech)  
5. FDA Database for Food Additives and Allergens – used to compile the predefined ingredient lists.

---
## Section 4: GUI INTERFACE

All screens follow accessibility-first design with high contrast (WCAG AAA), large tap targets (48×48dp minimum), and clear visual hierarchy for visually impaired users.

### 4.1 Application Setup and Onboarding

**Figure 4.1a: Welcome Screen**

![Welcome screen](https://github.com/user-attachments/assets/9a708f26-07cb-4a89-927c-b469258b87b9)

App launch screen with "Get Started" button.

---

**Figure 4.1b: Allergy Profile Setup - Common Allergens**

![Allergy selection](https://github.com/user-attachments/assets/75619d69-4256-48ae-8102-5c5599cb50c7)

Select known allergens: Milk, Eggs, Peanuts, Tree Nuts, Soy, Wheat, Fish, Shellfish, Sesame.

---

**Figure 4.1c: Allergy Profile Setup - Additional Options**

![Custom allergen input](https://github.com/user-attachments/assets/e5ddb8fd-9002-4a00-8bd4-039df40c462c)

Add custom allergens not in default list.

---

**Figure 4.1f: Home Page**

![TTS configuration](https://github.com/user-attachments/assets/959a201c-8c49-4188-b50f-49f1cc4f7744)

Navigate using volume buttons to capture an image.

---

### 4.2 Camera Capture

**Figure 4.2a: Front Label Capture**

![Camera view for front](https://github.com/user-attachments/assets/372321fd-d052-4953-8078-f6e2797ef9ad)

Live camera with alignment guides for capturing product front.

---

**Figure 4.2b: Back Label Capture**

![Camera view for back](https://github.com/user-attachments/assets/c0ae56ac-ba27-4b86-9920-9b23040f2e2d)

Capture back label with ingredients and nutrition facts.

---

### 4.3 Results Display

**Figure 4.3: Text Results Screen**

![Results display](https://github.com/user-attachments/assets/2c535883-5e3c-4c16-a04c-4cdf5ba72730)

Large-font scrollable text organized by sections with red allergen warnings and "Read Aloud" button.

---

### 4.4 Interactive Voice Mode

**Figure 4.4: Voice-Guided Interface**

![Voice controls](https://github.com/user-attachments/assets/97375fb8-7602-44ff-a767-7edf96351379)

Audio playback with play/pause, skip sections, repeat, speed controls, and visual progress indicator.

---

### 4.5 User Flow

1. Setup allergy profile and preferences (one-time)
2. Capture front and back labels via camera
3. App processes images automatically
4. Review text results with allergen alerts
5. Activate voice mode for audio narration
6. Return to camera for next scan