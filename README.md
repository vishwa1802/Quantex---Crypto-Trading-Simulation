# 🚀 Quantex – Cryptocurrency Portfolio & Market Tracker App

## 📌 Overview

Quantex is a modern Android-based cryptocurrency tracking and portfolio management application developed using Kotlin and Android Studio. The application provides users with real-time cryptocurrency market updates, portfolio management features, transaction tracking, authentication, and crypto-related market news in a clean and user-friendly interface.

The project is designed to help users monitor crypto prices, manage virtual investments, and stay updated with the latest trends in the cryptocurrency market.

---

# ✨ Features

## 🔐 User Authentication

* Secure Sign Up and Sign In system
* Firebase Authentication integration
* Personalized user dashboard
* Persistent login sessions

## 📈 Live Cryptocurrency Market

* Real-time cryptocurrency price tracking
* Market overview section
* Coin-specific detailed data
* Dynamic crypto listing with images and market statistics

## 💼 Portfolio Management

* Add cryptocurrencies to portfolio
* Buy and sell coin simulation
* Portfolio balance tracking
* Investment history management

## 💳 Transaction Management

* Complete transaction history
* Buy/Sell transaction records
* Organized transaction templates
* Easy portfolio monitoring

## 📰 Crypto Market News

* Latest cryptocurrency news updates
* Detailed news article view
* Market insights and trends
* News feed integration

## ⚙️ Additional Functionalities

* Contact Us section
* Feedback system
* Settings page
* Smooth splash screen animation
* Attractive UI/UX design
* Dark and modern interface

---

# 🛠️ Tech Stack

## Frontend

* Kotlin
* XML Layouts
* Android SDK

## Backend & Services

* Firebase Authentication
* Firebase Realtime Database / Firestore
* REST APIs
* Retrofit

## Architecture & Tools

* Android Studio
* Gradle
* RecyclerView
* Fragments
* View Binding
* Custom Adapters

---

# 📂 Project Structure

```bash
Quantex/
│
├── app/
│   ├── src/main/java/com/example/quantex/
│   │   ├── activitys/
│   │   ├── authentication/
│   │   ├── crypto/
│   │   ├── fragment/
│   │   ├── market_news/
│   │   ├── portfolio/
│   │   └── transactions/
│   │
│   ├── res/
│   │   ├── layout/
│   │   ├── drawable/
│   │   ├── anim/
│   │   └── menu/
│
├── gradle/
├── build.gradle.kts
└── settings.gradle.kts
```

---

# 📱 Application Modules

## 1. Authentication Module

Handles:

* User Registration
* Login
* Session Management
* Firebase Authentication

Files:

* `SignIn.kt`
* `SignUp.kt`

---

## 2. Crypto Module

Handles:

* Cryptocurrency data fetching
* API integration
* Coin detail analysis
* Market tracking

Files:

* `CryptoCoinsApi.kt`
* `RetrofitCoinsClient.kt`
* `CoinData.kt`

---

## 3. Portfolio Module

Handles:

* User portfolio
* Asset management
* Buy/Sell simulation
* Portfolio UI rendering

Files:

* `Portfolio.kt`
* `PortfolioAdapter.kt`

---

## 4. Market News Module

Handles:

* Crypto news updates
* News detail activity
* News listing

Files:

* `NewsDetail.kt`
* `NewsHAdepter.kt`
* `NewsVAdepter.kt`

---

## 5. Transactions Module

Handles:

* Transaction history
* Buy/Sell records
* Transaction UI templates

Files:

* `Transaction.kt`
* `TransactionAdapter.kt`

---

# 🔧 Installation & Setup

## Prerequisites

Make sure the following tools are installed:

* Android Studio
* JDK 17+
* Gradle
* Firebase Project Setup
* Internet Connection

---

## 📥 Clone the Repository

```bash
git clone https://github.com/your-username/Quantex.git
```

---

## ▶️ Open in Android Studio

1. Open Android Studio
2. Click on **Open Project**
3. Select the `Quantex` folder
4. Wait for Gradle Sync

---

## 🔥 Firebase Setup

1. Create a Firebase Project
2. Enable Authentication
3. Add Android App in Firebase Console
4. Download `google-services.json`
5. Place the file inside:

```bash
app/google-services.json
```

---

## ▶️ Run the Application

1. Connect an Android device or emulator
2. Click the **Run** button in Android Studio
3. Build and launch the app

---

# 📊 API Integration

The application uses REST APIs with Retrofit for:

* Live cryptocurrency prices
* Coin market statistics
* Historical chart data
* Market news updates

---

# 🎨 UI & Design

Quantex follows a modern UI design approach with:

* Smooth animations
* Responsive layouts
* Custom drawables
* Fragment-based navigation
* Modern typography
* User-friendly interface

---

# 🔐 Security Features

* Firebase Authentication
* User-specific portfolio data
* Secure login flow
* Session handling

---

# 🚀 Future Improvements

Potential future enhancements include:

* Real-time price alerts
* AI-based crypto predictions
* Advanced portfolio analytics
* Candlestick charts
* Multi-language support
* Push notifications
* Dark/Light theme switching
* Watchlist feature
* Crypto wallet integration

---

# 📸 Screens Included

The application contains:

* Splash Screen
* Authentication Screens
* Market Dashboard
* Portfolio Section
* Transactions Screen
* News Section
* Account Page
* Settings Page

---

# 🧪 Testing

The project includes Android testing support through:

* Android Test Packages
* Emulator Testing
* UI Testing
* Functional Testing

---

# 👨‍💻 Developer Information

### Developed By

**Vishal Vishwakarma**

### Role

Android Developer | Kotlin Developer | Full Stack Enthusiast

---

# 📄 License

This project is developed for educational and portfolio purposes.

You are free to modify and enhance the project for learning and personal development.

---

# ⭐ Conclusion

Quantex is a complete cryptocurrency management and market tracking Android application built with modern Android development technologies. The project demonstrates practical implementation of Firebase Authentication, API integration, portfolio management, RecyclerView adapters, fragments, and responsive Android UI design.

This project showcases strong Android development fundamentals, clean UI implementation, and real-world cryptocurrency market functionalities suitable for academic, internship, and portfolio presentation purposes.

