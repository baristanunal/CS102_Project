# HealMeal

A Java desktop app that recommends daily meals from the user's personal details, health conditions and physical activity, and tracks calories against a daily limit.

Group project (group G2B) for **CS 102 Algorithms and Programming II**, Bilkent University, Spring 2021.

## Features

- User profile with personal information and health conditions; meal suggestions are filtered to suit them
- Food selection by category (soups, main dishes, desserts and more), with the remaining daily calories shown as the user picks
- Warnings when intake goes over, or stays well under, the daily calorie target

## Tech stack

Java · Swing (GUI) · JDBC + MySQL · Adobe XD (UI mock-ups)

## Repository

```
src/
├── MainPageGui/     # main window
├── FoodGui/         # food selection screens
├── FoodPackage/     # Food model and the meal-suggestion logic (FoodSelection)
└── UserPackage/     # User model
CS102 G2B Requirements Report.pdf
G2B_UI_Design_Report_v2.pdf
G2B_Detailed_Design_Report.pdf
G2B_Reflections.pdf
```

## Running

Open `src` as a Java project, add a MySQL JDBC driver to the classpath and run `MainPageGui`.
The JDBC URLs in the code point to the cloud MySQL instance the team used in 2021; to run it today, change them to a MySQL server of your own with `food` and `userdemo` databases.

## Team

Asım Bilal Ak, Aysema Kasap, Barış Tan Ünal, Oğuz Kuyucu, Göksu Şenerkek
