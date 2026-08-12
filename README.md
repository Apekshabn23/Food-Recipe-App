# Food Recipe App
A native Android application that allows users to explore different food recipes, filter them by category, view complete cooking instructions, and save their favourite recipes.

## About the Project
The Food Recipe App provides a simple and user-friendly way to discover recipes. Each recipe contains an image, cooking time, difficulty level, ingredients, and step-by-step preparation instructions.

## Features
- Browse different food recipes
- Filter recipes by category
- View recipe images and titles
- Check cooking time and difficulty
- View required ingredients
- Read step-by-step cooking instructions
- Add recipes to favourites
- View saved favourite recipes
- Navigate between Home, Favourites, and Recommendations
- Clean and responsive Android interface

##  Recipe Categories
- Soups
- Main Dishes
- Fast Food
- Pastry
- Biscuits
- Cakes
- Pizza
- Other
  
## Technologies Used

- Java
- Android Studio
- Android SDK
- XML
- Gradle
- AndroidX AppCompat
- RecyclerView
- ConstraintLayout
- Material Design Components

## Requirements

Before running the project, make sure you have:
- Android Studio
- JDK 8 or later
- Android SDK 32
- Android device or emulator
- Minimum Android version: Android 5.0 (API 21)

## Project Structure

```text
Food Recipe app/
├── app/
│   ├── src/main/
│   │   ├── java/com/example/mainproject/
│   │   │   ├── adapter/
│   │   │   ├── model/
│   │   │   └── Activities
│   │   ├── res/
│   │   │   ├── drawable/
│   │   │   ├── layout/
│   │   │   └── values/
│   │   └── AndroidManifest.xml
│   └── build.gradle
├── build.gradle
├── settings.gradle
└── gradle.properties
```

## Main Screens
### Home - **Displays the available recipe categories and food recipes.**
### Recipe Details
Displays:
- Recipe image
- Recipe name
- Cooking time
- Difficulty level
- Ingredients
- Preparation instructions

### Favourites - **Displays recipes that the user has added to their favourites list.**
### Recommendations - **Provides food-related recommendations and useful information.**
## Future Improvements
- Add recipe search functionality
- Store favourites permanently using Room or SQLite
- Add user registration and login
- Load recipes from an online API
- Allow users to add their own recipes
- Add nutritional information
- Add vegetarian and dietary filters
- Add recipe sharing functionality
