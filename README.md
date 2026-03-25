# Real Estate Mobile App

A React Native mobile application for browsing and managing real estate properties.

## Features

- 🏠 Browse featured properties
- 🔍 Search and filter by property type
- ❤️ Save favorite properties
- 📱 Property details with images
- 👤 User profile management
- 📍 Location-based listings

## Project Structure

```
src/
├── components/
│   └── PropertyCard.jsx       # Reusable property card component
├── context/
│   └── FavoritesContext.js    # Favorites state management
├── data/
│   └── mockProperties.js      # Mock property data
├── navigation/
│   └── AppNavigator.jsx       # Navigation setup
└── screens/
    ├── HomeScreen.jsx         # Featured properties
    ├── SearchScreen.jsx       # Search & filter
    ├── FavoritesScreen.jsx    # Saved properties
    ├── ProfileScreen.jsx      # User profile
    └── PropertyDetailsScreen.jsx  # Property details
```

## Setup

1. Install dependencies:
```bash
npm install
```

2. Run on Android:
```bash
npm run android
```

3. Run on iOS:
```bash
npm run ios
```

## Tech Stack

- React Native 0.84.1
- React Navigation 7.x
- Context API for state management
- React Native Safe Area Context
