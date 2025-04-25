# Game Library PWA - User Guide

## Overview

This application is a Progressive Web Application (PWA) built for the Front-End Web Development Project 2025. It serves as a simple library to track game titles and genres.

Key technologies used:
*   Ionic Framework (v7+)
*   Angular (v16+/Standalone Components)
*   Capacitor (for native features like Haptics)
*   Ionic Storage (for data persistence)
*   TypeScript

## Features

*   View a list of games fetched initially from an external API.
*   Persistently store game details (title, genre) locally using Ionic Storage.
*   View details for a specific game.
*   Edit the title and genre of a game.
*   Save changes, which persist even after closing the app/browser.
*   Provides haptic feedback (vibration) on successful save (on supported devices).
*   The list page automatically reflects changes saved on the detail page upon navigation.

## Setup and Running the App 

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git
    ```
2.  **Navigate into Project Directory:**
    ```bash
    cd YOUR_REPOSITORY_NAME
    ```
3.  **Install Dependencies:**
    ```bash
    npm install
    ```
4.  **Run the Development Server:**
    ```bash
    ionic serve
    ```
5.  **Access the App:** Open your web browser and navigate to `http://localhost:8100`. The application should load.

## How to Use the Application

1.  **Viewing the Game List:** Upon launching the app, you will see the main list of games, showing their titles and genres. Initially, games fetched from the API will have a genre of "Unknown Genre".
2.  **Viewing Game Details:** Click on any game item in the list. This will navigate you to the Game Detail page for that specific game.
3.  **Editing Game Details:** On the Game Detail page, you can modify the text in the "Title" and "Genre" input fields.
4.  **Saving Changes:** Click the "Save Changes" button.
    *   A confirmation message ("Game data saved successfully!") will appear at the bottom of the screen.
    *   If your device supports it, you should feel a brief vibration (haptic feedback).
    *   The changes are saved locally.
5.  **Verifying Persistence:**
    *   Navigate back to the Game List page using the back button in the header. The list should update to show the new genre you entered for that game.
    *   Click on the same game again to go back to its Detail page. The edited title and genre you saved previously should be displayed.

## (Optional) Known Issues / Limitations
*   The initial game list is based on a demo API (`my-json-server`) returning 'posts'. Titles are mapped to `Game X`, and initial genres default to `Unknown Genre`.
*   Haptic feedback only works on devices/platforms that support the Capacitor Haptics plugin (primarily native mobile). It may not occur when running via `ionic serve` in a desktop browser.