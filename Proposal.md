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

### 3.3 Custom Deep Learning Model for Text Recognition

**Goal:** Recognize text from label regions using our **custom-trained OCR model built from scratch**.

**Training Our Model from Scratch:**

**Architecture:**
- Custom CNN-based text recognition model built using TensorFlow/Keras
- **NOT using any pre-existing OCR model** - this is built and trained entirely by our team
- Architecture: Convolutional layers → LSTM layers → CTC decoder
- Output: Character sequences with confidence scores

**Dataset Creation:**
- 5,000+ real food label images (cereals, snacks, beverages, canned goods)
- Manual ground truth annotation for all text
- Hosted on Google Drive with documentation

**Data Augmentation (Expanding to 5x training samples):**

We apply extensive augmentation to handle real-world conditions:
- **Geometric:** Rotation (±15°), perspective distortion, random cropping
- **Lighting:** Brightness/contrast variation (±30%), shadow/glare simulation
- **Quality:** Blur, motion blur, noise, compression artifacts
- **Text-specific:** Font weight variation, elastic distortion, random occlusion

This ensures robust performance under varied lighting, angles, and package conditions.

**Training Setup:**
- Platform: Google Colab Pro with GPU
- Framework: TensorFlow 2.14 + Keras

**Deployment:**
- TensorFlow Lite (.tflite) format for mobile
- On-device inference for privacy

**References:**
- [TensorFlow Lite Android](https://www.tensorflow.org/lite/android)
- [Data Augmentation Guide](https://www.tensorflow.org/tutorials/images/data_augmentation)

### 3.6 Fine-Tuned Gemini for Interactive Q&A (Extra Credit)

**Goal:** Enable natural language interaction with scanned food label information.

**Purpose:** After successfully scanning and extracting all product information, users can ask questions about the food in natural language rather than just hearing a fixed sequence of information.

**Implementation:**
- Fine-tune Gemini model on food label Q&A dataset
- Input: Extracted product information + user's spoken/typed question
- Output: Natural language answers specific to that product

**Example Interactions:**
- User: "Is this safe for my diabetes?"
- Gemini: "This product contains 12g of sugar per serving, which is moderate. Check with your doctor about your specific limits."

- User: "What's the main protein source?"
- Gemini: "The main protein source is whey protein isolate, listed as the second ingredient."

**Training Data:**
- Create Q&A pairs based on food labels
- Include dietary concern queries
- Fine-tune on Google Cloud/Colab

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