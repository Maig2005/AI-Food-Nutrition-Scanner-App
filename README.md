# AI Food Nutrition Scanner App

An AI-powered mobile application that identifies food items from images and provides real-time nutritional information including calories, protein, carbohydrates, and fat. The system combines deep learning-based image recognition with a nutrition database to help users make informed dietary decisions.

---

## Overview

Maintaining a healthy diet requires awareness of nutritional intake, but manually searching for food nutrition information is time-consuming. This project solves that problem by using computer vision to automatically recognize food from a photo and instantly display its nutritional value.

Users simply capture or upload an image of their meal, and the system detects the food item, retrieves its nutritional data, and presents health insights through a mobile interface.

---

## Key Features

- Food recognition using deep learning image classification  
- Real-time calorie and nutrient analysis  
- Nutrition database integration  
- Mobile app interface for scanning and tracking meals  
- Daily intake monitoring and meal history  
- Health recommendations based on detected food  

### Optional Advanced Features
- Portion size estimation  
- Multi-food detection in one image  
- Personalized diet recommendations  
- BMI and weight goal tracking  

---

## System Architecture

Mobile App → Backend API → AI Model → Nutrition Database → Results Displayed to User

1. User captures food image using mobile camera  
2. Image sent to backend server  
3. Deep learning model predicts food type  
4. Nutrition data retrieved from database  
5. Nutritional information returned to mobile app  

---

## Technologies Used

### Artificial Intelligence
- Python  
- TensorFlow / Keras or PyTorch  
- OpenCV  
- CNN / YOLO for image recognition  

### Backend
- Flask or FastAPI  

### Mobile App
- Flutter / Android (Java or Kotlin)  

### Database
- CSV / SQLite / Firebase  
- USDA FoodData or nutrition datasets  

---

## Project Structure

food-nutrition-scanner/
│
├── model/
│ ├── train_model.py
│ ├── food_model.h5
│
├── backend/
│ ├── app.py
│ ├── nutrition.csv
│
├── mobile_app/
│ ├── flutter_project_files
│
└── README.md


---

## How It Works

1. Train deep learning model on food image dataset  
2. Deploy trained model in backend API  
3. Upload food image from mobile app  
4. Model predicts food category  
5. Nutrition data fetched from database  
6. App displays calories and nutrient breakdown  

---

## Dataset

- Food image dataset (e.g., Food-101, UECFOOD256)  
- Nutrition dataset (USDA FoodData Central or similar)  

---

## Applications

- Diet monitoring  
- Fitness and weight management  
- Health awareness  
- Smart food logging  
- Nutrition education  

---

## Future Improvements

- Real-time object detection  
- Offline mobile inference  
- Barcode food scanning  
- Voice-based food logging  
- Personalized AI diet planner  

---

## Author

[Your Name]

---

## License

This project is for educational and research purposes.
