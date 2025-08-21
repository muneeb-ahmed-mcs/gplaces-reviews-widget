# Dynamic Reviews Carousel from Google Place ID

## 📌 Overview
This project implements a **Dynamic Reviews Carousel** that fetches reviews from a specific Google Place ID using the **Google Places API**.  
It is built with **Vanilla JavaScript, CSS, and HTML** (no jQuery).

The carousel is responsive:
- **Mobile View** → Displays **2 reviews** stacked vertically (top and bottom).
- **Desktop View** → Displays **4 reviews** side by side.

All review boxes are the same height using **CSS Flexbox/Grid** for a clean layout.

---

## ⚙️ Features
- ✅ Fetch reviews dynamically from Google Places API (Place ID required).  
- ✅ Carousel with **Next** and **Previous** navigation.  
- ✅ **Responsive design** with media queries.  
- ✅ Uniform height review boxes with **Flexbox**.  
- ✅ Pure **Vanilla JS**, no external libraries.

---

## 📂 File Structure
```
/project-root
│── index.html        # Main HTML structure
│── styles.css        # Styling with responsive layout
│── reviews.js        # JavaScript logic (fetch + carousel)
│── README.md         # Documentation
```

---

## 🚀 Getting Started

### 1. Clone Repository
```bash
git clone https://github.com/your-username/reviews-carousel.git
cd reviews-carousel
```

### 2. Setup Google Places API
- Go to [Google Cloud Console](https://console.cloud.google.com/).
- Enable **Places API**.
- Create an API Key.
- Restrict it for security (Domain/IP restrictions).
- Get your **Google Place ID** for your business/location.

### 3. Configure API Key
Open `reviews.js` and update:
```javascript
const placeId = "YOUR_GOOGLE_PLACE_ID";
const apiKey = "YOUR_API_KEY";
```

⚠️ **Security Note:**  
Do **not** expose your API key in frontend production code.  
Instead, create a **backend proxy (Node/PHP/Laravel)** that securely fetches reviews and serves them to your frontend.

---

## ▶️ Run the Project
Simply open `index.html` in your browser:
```bash
open index.html
```
or use a local server:
```bash

# PHP
php -S localhost:8000
```
Then visit:
```
http://localhost:8000
```

---

## 📖 Implementation Details
- **HTML**: Created container with carousel structure.
- **CSS**: Responsive design with `@media queries`, Flexbox for equal height boxes.
- **JavaScript**:
  - `fetchReviews()` → Fetches reviews via Google Places API.
  - `renderReviews()` → Dynamically injects reviews.
  - `updateCarousel()` → Handles carousel navigation.
  - Event listeners for **Next/Prev** buttons and **window resize**.

---

## 📝 Documentation (As per Task)
- **Files Modified/Added**:
  - `index.html`, `styles.css`, `reviews.js`, `README.md`
- **Logic**:
  - Dynamically fetch & display reviews.
  - Show 2 reviews on mobile, 4 on desktop.
  - Ensure uniform height review boxes.
  - Implement carousel navigation with Vanilla JS.
- **Interaction**:
  - Frontend fetches reviews & renders carousel.
  - Responsive design ensures correct layout on all devices.

---

## 📌 Example Layout
- **Desktop** → 4 reviews in a row.
- **Mobile** → 2 reviews stacked.

---

## 📜 License
This project is for **technical assesment purposes**.  
Use responsibly with your own Google API key.
