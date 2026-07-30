# 🌸 GloWise – Personalized Skincare Recommendation Website

GloWise is a frontend web application that helps users discover skincare products based on their skin profile. Users complete a short skin assessment quiz, and the application generates personalized product recommendations using JavaScript.
This project was developed as a student project to demonstrate frontend development, responsive UI design, and client-side recommendation logic.

## ✨ Features
- Responsive landing page
- Interactive skin assessment quiz
- Progress bar during assessment
- Personalized skin profile
- Product recommendations based on quiz responses
- Curated skincare products page
- Responsive design using Bootstrap 5
- Modern pastel-themed user interface


## 📄 Pages
### 🏠 Home (`index.html`)
- Hero section
- Introduction to GloWise
- Feature cards
- "How It Works" section
- Navigation to Assessment and Products pages

### 📝 Skin Assessment (`quiz.html`)
Users answer 8 questions related to:
- Skin Type
- Skin Behaviour
- Primary Skin Concern
- Pore Visibility
- Sun Exposure
- Current Skincare Routine
- Skin Sensitivity
- Age Group
Features:
- Progress indicator
- Previous and Next navigation
- Responsive option cards
- Stores responses using `sessionStorage`

### 🛍 Products (`products.html`)
Displays skincare products with:
- Product category
- Product name
- Short description
- Price
- View Product button

### 📊 Results (`results.html`)
Displays:
- Skin Type
- Main Skin Concern
- Sun Exposure
- Routine Level
Based on the selected skin type, suitable skincare products are displayed as recommendations.

## 🛠 Technologies Used
- HTML5
- CSS3
- JavaScript (ES6)
- Bootstrap 5
- Bootstrap Icons
- Google Fonts
  
## 📁 Project Structure
GloWise/
│
├── index.html
├── quiz.html
├── products.html
└── results.html
```

⚙️ How It Works
1. Open the Home page.
2. Click **Start Skin Assessment**.
3. Complete the 8-question quiz.
4. The selected answers are stored using `sessionStorage`.
5. The Results page reads the stored data.
6. Recommended skincare products are displayed based on the selected skin type.

📱 Responsive Design
The website is designed to work on:
- Desktop
- Laptop
- Tablet
- Mobile devices

🎨 UI Theme
The interface uses a soft pastel color palette with:
- Cream
- Blush Pink
- Coral
- Plum
- Teal
Fonts:
- Fraunces
- Outfit

📚 Learning Objectives
This project demonstrates:
- Responsive Web Design
- Bootstrap Components
- DOM Manipulation
- Event Handling
- JavaScript Objects and Arrays
- Session Storage
- Dynamic Content Rendering

🚀 Future Improvements
Possible enhancements include:
- Backend integration
- User authentication
- Database support
- Product search and filtering
- Shopping cart
- AI-based skin analysis

👩‍💻 Developed By
Vihasini K P

