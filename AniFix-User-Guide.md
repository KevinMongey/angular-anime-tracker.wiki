## 1. Introduction
AniFix is a Progressive Web Application designed for discovering and managing your anime watchlist.

AniFix allows users to: 

* Browse through all currently available and upcoming anime
* Search for anime
* View detailed information about each anime
* Add and remove anime to a personal list

## 2. Running AniFix

### Prerequisites:
* Node.js
* Ionic CLI v7 or above


***

### Installation

Install Ionic CLI 
```bash
npm install -g @ionic/cli
```

Clone and run
```bash
git clone https://github.com/KevinMongey/angular-anime-tracker.git
cd angular-anime-tracker
npm install
ionic serve
```

The app will open automatically at http://localhost:8100


## 3. Home

The home page displays anime recommendations, with the main banner being build using swiper. 
All other anime is stored in cards and the information is retrieved from the external anime API.

<img width="342" height="832" alt="image" src="https://github.com/user-attachments/assets/afe0e1b7-7b48-4b2c-a377-adf88ad78593" />

## 4. Details

Double clicking on any anime card on the website will bring up the details page.
It displays the information about the anime in much more detail than the cards.
The anime artwork is also used as the blurred background.
You can add anime to your list from here.

<img width="345" height="824" alt="image" src="https://github.com/user-attachments/assets/48e8826f-5e42-4098-926c-548e22001c97" />


## 5. My List

My list allows users to save anime for later.
Anime can be added using the Add to List button on the details page.
Saved anime are stored using Ionic Storage and remain every time the page is revisited.
Anime can be removed from My List using the x button on the top right of the card.

<img width="343" height="821" alt="image" src="https://github.com/user-attachments/assets/e0d6863e-5b66-45ee-9348-e8800062462d" />

## 6. Search

The search page allows users to search for anime, once the search bar is clicked it will bring up a keyboard for typing on mobile.
Entering an anime name into the search bar will display matching results. This search function works for every letter typed but is limited to updating once every half a second as the API used has a limit of 3 requests per second.
Every anime appears using the same anime card component as the home screen, displayed in a flexible grid for different screen sizes.

<img width="337" height="836" alt="image" src="https://github.com/user-attachments/assets/b8bc783f-785a-4dc6-a2d7-cf84a5af6eca" />

## 7. Network Status

AniFix uses the Capacitor Network plugin to monitor the users connection. A small bar will appear on the bottom of the screen in red if there is no connection and will appear green for 3 seconds when connection is re-established. This feature was added as the PWA relies heavily on obtaining information from an external API.

When connection is lost
<img width="345" height="43" alt="image" src="https://github.com/user-attachments/assets/b3611720-0501-4926-a3e5-d083fb6fda83" />

When connection is regained
<img width="347" height="41" alt="image" src="https://github.com/user-attachments/assets/94ce9bc2-fddf-45f4-afba-e3515b08d95f" />


## 8. Navigation
Anifix uses Angular Router components

The main sections include: 
* Home
* Search
* My List
NOTE: The settings page is currently still under development.

The application uses a split pane setup with ion toggle menu. This was to insure that no matter what device the application is displayed on the menu will be accessible and look visually appealing.

On mobile or similarly wide devices the menu appears as a hamburger menu in the top left of the screen which you click to open.
On desktop or similar screen sizes this menu is automatically open and cannot be closed.

<img width="239" height="392" alt="image" src="https://github.com/user-attachments/assets/4d5ea132-cdb9-459a-a6b4-8768184bee03" />

## 9. Technologies

* Ionic
* Angular
* TypeScript
* HTML / SCSS
* Angular Router
* HttpClient
* Ionic Storage
* Capacitor Network
* Tenrai anime API


## 10. Extra Features

* Responsive desktop and mobile layouts
* Reusable anime card and row components
* Custom AniFix Branding
* Swiper Powered scrolling anime selections banner on home screen













