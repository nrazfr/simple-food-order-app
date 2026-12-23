# Simple Food Order App

An Android food ordering demo created with Android Studio for a Bachelor’s degree mobile application assignment in 2023.

## Features

- Browse restaurants loaded from a local JSON resource
- View restaurant opening hours and menu items
- Add or remove menu items from the cart
- Choose pickup or delivery
- Enter a customer name and delivery address
- Review the subtotal, delivery charge, and total
- View an order confirmation screen

## Requirements

- Android Studio
- Android SDK 29
- Android device or emulator running Android 7.0 (API 24) or newer
- Internet access for restaurant and menu images

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/nrazfr/simple-food-order-app.git
   cd simple-food-order-app
   ```

2. Open the project directory in Android Studio.
3. Allow Gradle to sync and install any requested Android SDK components.
4. Run the `app` configuration on an emulator or connected Android device.

## Project Structure

- `app/src/main/java/com/android/foodorderapp` - Android activities and models
- `app/src/main/java/com/android/foodorderapp/adapters` - RecyclerView adapters
- `app/src/main/res/layout` - Activity layouts
- `app/src/main/res/raw/restaurant.json` - Restaurant and menu data
- `app/src/main/res/drawable` - App images and drawables

## Build Configuration

| Setting | Value |
| --- | --- |
| Language | Java |
| Application ID | `com.android.foodorderapp` |
| Min SDK | 24 |
| Target SDK | 29 |
| Compile SDK | 29 |
| Gradle wrapper | 7.4 |
