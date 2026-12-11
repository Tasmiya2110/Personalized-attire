# 👗 Getting Personalised Attire with AI

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green)
![Google Colab](https://img.shields.io/badge/Environment-Google%20Colab-orange)
![License](https://img.shields.io/badge/License-MIT-yellow)

## 📌 Project Overview
**Getting Personalised Attire with AI** is a mini-project developed by the Department of Artificial Intelligence and Machine Learning at Bangalore Technological Institute (BTI). 

The system utilizes image processing and machine learning algorithms to detect facial landmarks (skin tone, hair color, eye color, etc.) from user-provided images. By analyzing these features, the system determines the user's "Dominant Color Season" (Spring, Summer, Autumn, or Winter) and provides personalized outfit, color palette, and styling recommendations based on their body type and gender.

## 👥 Authors & Acknowledgements
**Submitted by (3rd Year AIML Students):**

*   Anjali K.S (1BH22AI002)
*   Shruthi T.R (1BH22AI048)
*   Tasmiya Begum (1BH22AI052)

**Under the Guidance of:**
*   Dr. G Gayatri Tanuja (HOD, AI&ML Dept.)
*   Mrs. Dhivya C (Asst. Prof, Mini Project Coordinator)

## ✨ Features
*   **Facial Landmark Detection:** Uses `dlib` to accurately map 68 facial landmarks.
*   **Color Extraction:** Extracts average RGB values from specific facial regions (forehead, cheeks, lips, eyes, nose).
*   **Color Season Analysis:** Converts extracted colors to HLS (Hue, Lightness, Saturation) to determine if the user falls into a Spring, Summer, Autumn, or Winter color palette.
*   **Personalized Recommendations:** Suggests outfit types, fabrics, and accessories based on the user's selected Body Type and Gender.
*   **Interactive UI:** Uses Google Colab's HTML/JS integration to provide dropdown menus for user input.

## 🚀 How to Run (Google Colab)

This project is specifically designed to run in **Google Colab** to take advantage of its cloud processing and interactive HTML outputs.

### Step 1: Open the Notebook
1. Download the `.ipynb` file from this repository.
2. Go to [Google Colab](https://colab.research.google.com/).
3. Click on **File > Upload Notebook** and select the downloaded file.

### Step 2: Prepare the Dataset (`data.csv`)
The system requires a dataset to pull outfit recommendations. Ensure you have the `data.csv` file in your repository.
1. Click on the **Folder icon** on the left sidebar in Google Colab.
2. Click the **Upload** icon and upload your `data.csv` file directly into the Colab runtime (or mount your Google Drive if you prefer).
*(Note: Make sure the columns in the CSV match the code: `Body Type`, `Gender`, `Color Palette`, `Top`, `Bottom`, `Accessory`, `Shoe`, `Occasion`, `Weather`, `Fabric Type`).*

### Step 3: Run the Code
Execute the cells sequentially:

1. **Install Dependencies & Download Models:** 
   The first code block automatically downloads the `dlib` shape predictor model (`shape_predictor_68_face_landmarks.dat`) using `!wget`.
2. **Upload Image:** 
   When you run the image upload cell, a file picker will appear. Upload a clear, well-lit photo of your face.
3. **Facial Analysis:** 
   The code will extract your facial colors, display the annotated image, and show your Dominant Color Season.
4. **User Input Form:** 
   An interactive HTML dropdown will appear. Select your **Body Type** and **Gender**, then click **Submit**.
5. **Generate Recommendations:** 
   The final cell will generate an HTML file (`outfit_recommendations.html`). 
   *To view the results:* Click the folder icon on the left sidebar, find `outfit_recommendations.html`, click the three dots next to it, and select **Download**. Open it in your web browser to see your custom outfit suggestions!

## 🛠️ Tech Stack & Libraries
*   **Python**
*   **OpenCV (`cv2`)**: Image processing and color masking.
*   **Dlib**: Facial landmark detection.
*   **NumPy**: Mathematical operations on image arrays.
*   **Pandas**: Handling and filtering the `data.csv` dataset.
*   **Matplotlib**: Displaying the extracted color palettes.
*   **Google Colab Utilities (`google.colab`)**: File uploads and HTML/JS UI rendering.

## 📄 License
This project is for educational purposes as part of the VTU Mini Project curriculum (2024-2025).

<img width="645" height="237" alt="ss1" src="https://github.com/user-attachments/assets/0a796834-2b08-40fe-bcd5-ac116ef0e502" />
<img width="283" height="351" alt="ss2" src="https://github.com/user-attachments/assets/fc9995c8-2553-4868-81f6-7e16dd9a08e5" />
<img width="750" height="114" alt="ss3" src="https://github.com/user-attachments/assets/9a916163-a865-41b8-9dfa-ad127c26d303" />
<img width="481" height="412" alt="ss4" src="https://github.com/user-attachments/assets/a6e4db6e-6c8d-461a-b5c4-d73c1da7fdd2" />
<img width="823" height="545" alt="ss5" src="https://github.com/user-attachments/assets/2aa3c1ea-aa47-4878-a1e1-4de26255004e" />

[miniproject01.ipynb - Colab - Google Chrome 2026-12-11 16-19-08.mp4.zip](https://github.com/user-attachments/files/36211734/miniproject01.ipynb.-.Colab.-.Google.Chrome.2026-12-11.16-19-08.mp4.zip)
