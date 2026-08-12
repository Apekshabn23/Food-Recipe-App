Food Recipe App
Food Recipe App is a native Android application that helps users browse recipes, filter them by category, view complete cooking instructions, and save preferred recipes to a favourites list. The app presents each recipe with an image, estimated cooking time, difficulty level, ingredients, and step-by-step directions.

Features

Browse a collection of food recipes
Filter recipes by category
View recipe images and titles
Check cooking time and difficulty level
Read ingredients and step-by-step cooking instructions
Add recipes to the favourites list
Navigate between Home, Favourites, and Recommendations
Clean interface with RecyclerView-based recipe and category lists
Recipe Categories - Soups,Main dishes,Fast food,Pastry,Biscuits,Cakes,Pizza,Other

Technologies Used-Java,Android Studio,Android SDK,XML layouts,Gradle,AndroidX AppCompat,RecyclerView,ConstraintLayout,Material Design components

Requirements
Android Studio
Java Development Kit (JDK) 8 or later
Android SDK 32
Android device or emulator running Android 5.0 (API 21) or later

Project Structure

Food Recipe app/
├── app/
│   ├── src/main/
│   │   ├── java/com/example/mainproject/
│   │   │   ├── adapter/       # RecyclerView adapters
│   │   │   ├── model/         # Recipe, category, and favourite models
│   │   │   └── *.java         # Application activities
│   │   ├── res/
│   │   │   ├── drawable/      # Recipe images and icons
│   │   │   ├── layout/        # XML screen layouts
│   │   │   └── values/        # Colours, strings, fonts, and themes
│   │   └── AndroidManifest.xml
│   └── build.gradle
├── build.gradle
├── settings.gradle
└── gradle.properties

Main Screens
Home: Displays recipe categories and available recipes.
Recipe Details: Shows the selected recipe's image, cooking time, difficulty, ingredients, and instructions.
Favourites: Displays recipes added by the user.
Recommendations: Provides food-related recommendations and information.


Future Improvements
Add recipe search
Store favourites permanently using Room or SQLite
Add user login and profile support
Load recipes from an online API or database
Allow users to add and share their own recipes
Add nutritional information and dietary filters
