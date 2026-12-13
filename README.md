# Medibuddy: Smart Disease Predictor

## Sample images of the web application

### Home Page
<img src="images/Sample_Web_App_Images/sample1.png" alt="My cool logo"/>
<br>

### Diabetes Predictor
<img src="images/Sample_Web_App_Images/sample2.png" alt="My cool logo"/>
<br>

### Breast Cancer Predictor
<img src="images/Sample_Web_App_Images/sample3.png" alt="My cool logo"/>
<br>

### Malaria Predictor
<img src="images/Sample_Web_App_Images/sample4.png" alt="My cool logo"/>
<br>

### Negative Result Page
<img src="images/Sample_Web_App_Images/sample5.png" alt="My cool logo"/>
<br>

### Positive Result Page
<img src="images/Sample_Web_App_Images/sample6.png" alt="My cool logo"/>


## Requirements

- **Python 3.9** (newer versions such as 3.12 or 3.14 will give errors)
- About **3 GB of free disk space** (TensorFlow is large)
- Windows, Mac or Linux

## How to run this project

1. Download or clone this project.
2. Open a terminal in the project folder.
3. Create a virtual environment: `python -m venv .venv`
4. Activate it: `.venv\Scripts\activate`
5. Install the libraries: `pip install -r requirements.txt`
6. Download the 2 model files and put them in the `models` folder:
   - malaria.h5 (link coming soon)
   - pneumonia.h5 (link coming soon)
7. Run the app: `python app.py`
8. Open http://127.0.0.1:5000 in your browser.

## Note

The two model files `malaria.h5` and `pneumonia.h5` are about 480 MB each, which is too large for GitHub. Without them, the malaria and pneumonia pages will not work.