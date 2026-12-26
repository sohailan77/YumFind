<div align="center">

  <img src="logo.png" alt="YumFind Logo" width="140" />

  <h1>YumFind — Food Recipes Finder WebApp</h1>

  <p>
    A responsive food recipe finder web application built with <strong>HTML5</strong>, <strong>CSS3</strong>, <strong>Vanilla JavaScript (ES6+)</strong>, <strong>TheMealDB API</strong>, and browser <strong>localStorage</strong>. Designed for desktop, tablet, and mobile viewports, it supports live keypress recipe search, a slide-out favorites drawer, and a recipe detail modal with ingredients and cooking instructions.
  </p>

</div>


## 📌 About the Project

1. In this project, I have created **YumFind** (Food Recipes App) using HTML, CSS, JavaScript, API, and Local Storage.
2. The main logic used in this project is to fetch the meal recipes data on every keypress and use the data to show recipes on the screen.
3. I have also used **LOCAL STORAGE** to store the favourites recipes.
4. This website is fully responsive.


## 📱 UI Preview

| State 1: Initial Landing View | State 2: Favorites Drawer Open | State 3: Recipe Detail Modal |
| :---: | :---: | :---: |
| ![Initial Landing View](screenshots/desktop-state-1-landing.png) | ![Favorites Sidebar Open](screenshots/desktop-state-2-favorites.png) | ![Recipe Detail Modal](screenshots/desktop-state-3-modal.png) |


## ✨ Features

1. **🏠 Home Page**
   - Users can search any meals from the API using the search input.
   - Users can add meals to favourites by clicking on the favourites icon.
   - Users can click on the home icon in the nav bar to refresh the page.
   - Users can see all the favourite meal recipes in the favourites list when they click on the **My Favourites** button in the nav bar.
2. **📖 Meal Details**
   - Users can see the recipes by clicking on the **View Recipes** button on the rendered meal card.
   - The meal details modal consists of information about the meals such as image, name, and instructions.
   - Users can close the meal details modal when they click on the `X` icon in the modal.
3. **❤️ Favourites Page**
   - Displays a list of all the favourite recipes.
   - Each recipe card in the favourites list has a remove button; clicking on it removes that meal from the list.
   - The favourite list is persistent (having the same number of meals before and after closing/refreshing the browser).


## 🛠️ Technologies Used

- **HTML5** – Semantic structure of the application.
- **CSS3** – Responsive grid/flexbox layouts, animations, and custom styling.
- **JavaScript (ES6+)** – Live keypress API fetching, dynamic card rendering, and modal/drawer interactivity.
- **TheMealDB API** – Real-time meal recipe data, ingredients, and cooking instructions.
- **localStorage** – Persistent browser storage for the favourites list across refreshes and restarts.
- **Font Awesome** – Icons for search, hearts, close controls, and UI actions.
- **Google Fonts** – Clean typography for headings and recipe details.

  
## 🔗 Links & Resources

* **Live Demo:** `https://sohailan77.github.io/YumFind/` *(replace once published on GitHub Pages)*
* **API Source:** [TheMealDB API](https://www.themealdb.com/api.php)
* **Author:** Sohail Ansari — [@sohailan77](https://github.com/sohailan77)
