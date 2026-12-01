# Frontend (Meal-Planner-FE/)

The Vue 3 website for the Meal Planner. This file explains how the frontend is organised so any team member can find their way around. For the backend and how to run the whole app, see the [main README](../README.md).

## Commands

Run these inside the `Meal-Planner-FE/` folder. **Start the backend first** (see the main README), or every page will show "Failed to fetch".

| Command | What it does |
|---|---|
| `npm install` | Installs everything listed in `package.json` (first time only) |
| `npm run dev` | Starts the website at http://localhost:5173 |
| `npm run build` | Builds the site into a `dist/` folder (not needed for development) |
| `npm run preview` | Serves the built site locally (not needed for development) |

Versions: Vue ^3.5.44, Vue Router ^5.5.1, Vite ^8.3.6, @vitejs/plugin-vue ^6.0.10. Developed with Node v24.18.0.

## Folder map

```
src/
├── main.js            starts Vue, plugs in the router, loads style.css
├── App.vue            navigation bar + <RouterView />, no logic
├── style.css          global styles: body, buttons, slide-in drawers
├── constants.js       API address, DAYS, MEAL_TYPES (one place to change them)
├── router/index.js    the three routes
├── composables/
│   ├── useFetch.js    one GET with loading / error refs (used by the Dashboard)
│   └── request.js     getJSON (GET) and send (POST / PUT / DELETE) for the other views
├── views/             pages: one file per route
└── components/        reusable pieces used inside the views, one folder per view
```

| Where does it go? | Folder |
|---|---|
| A page with its own URL | `views/` |
| A reusable piece of the page | `components/` |
| Logic without HTML, shared by several files | `composables/` |
| A fixed list or value used in several files | `constants.js` |

## Pages (routes)

| URL | View | Purpose |
|---|---|---|
| `/` | `DashboardView.vue` | Summary cards, recent recipes, most-used recipes, recipes by category |
| `/recipes` | `RecipesView.vue` | Recipe list, add and edit form (with TheMealDB import), recipe details and plan usage |
| `/plans` | `PlansView.vue` | Plan list, add and edit form, weekly grid, entry form |

## Components

Data goes **down** as props. Events go **up** with `emit`. A component never changes the data or talks to the server itself; the view does.

| Component | Props | Emits | Used in |
|---|---|---|---|
| `StatCard` | `label`, `value`, `highlight` | none | Dashboard (4 cards) |
| `RecentRecipes` | `recipes` | none | Dashboard |
| `BarPanel` | `title`, `items`, `emptyText` | none | Dashboard (twice) |
| `RecipeForm` | `recipe` (`null` = adding), `error` | `save`, `close` | Recipes, left drawer |
| `RecipeDetail` | `recipe`, `entries`, `plans`, `error` | `close`, `edit`, `add-entry`, `remove-entry` | Recipes, right drawer |
| `PlanForm` | `plan` (`null` = adding), `error` | `save`, `close` | Plans, left drawer |
| `EntryForm` | `entry` (`null` = adding), `recipes`, `initialDay`, `initialMeal`, `error` | `save`, `close` | Plans, right drawer |
| `WeekGrid` | `entries` | `add`, `edit`, `remove` | Plans |
| `StatusBadge` | `status` | none | Plans |

`RecipeForm` is the only component that fetches by itself: it calls TheMealDB directly (categories, meals in a category, meal details) for the category dropdown and the import helper.

## Talking to the API

- **Loading:** each view loads what it needs when it opens and shows `Loading...`, then the data or a ⚠ error.
  - Dashboard uses `useFetch(`${API}/stats`)`.
  - Recipes and Plans use `loadAll()`, which loads three lists at once with `Promise.all`.
- **Saving:** every add, edit and delete goes through `send(method, path, body)` from `composables/request.js`.
  - On success, the view updates its list with the item the **server** sent back (with its real id).
  - On failure, `send` throws an `Error` holding the server's message: our own text for 404 and 409, and the field and reason for 422. The view shows it in the form through the `error` prop, and the drawer stays open.
- **The rules live on the server.** The frontend does not check for duplicates or cascade deletes itself; the API does, and replies 409 or removes the entries. The view only mirrors the result on screen.

| View | Reads | Writes |
|---|---|---|
| Dashboard | `GET /stats` | none |
| Recipes | `GET /recipes`, `GET /plans`, `GET /entries`, TheMealDB | `POST` / `PUT` / `DELETE /recipes`, `POST` / `DELETE /entries` |
| Plans | `GET /plans`, `GET /recipes`, `GET /entries` | `POST` / `PUT` / `DELETE /plans`, `POST` / `PUT` / `DELETE /entries` |

## The slide-in drawers

The add and edit forms slide in over half of the screen. It is only CSS classes (in `style.css`), and Vue adds or removes the word `open`.

| Class | Effect |
|---|---|
| `.drawer` | A panel parked off-screen on the left |
| `.drawer.open` | Slides it into view (50% of the screen, at least 440px wide) |
| `.drawer.from-right` | Same panel, but from the right side |
| `.slide-page.pushed-left` / `.pushed-right` | Moves the page aside so the list stays visible |

In a view:

```vue
<div class="drawer" :class="{ open: showForm }">
  <RecipeForm :key="formKey" :recipe="editing" :error="formError" @save="saveRecipe" @close="closeForm" />
</div>
```

- Only one drawer is open at a time.
- A drawer stays open until Save succeeds, or Cancel or Close is pressed.
- `formKey` goes up every time a form opens, so Vue builds a fresh form and clears old text.
- Editing works on a copy of the item, so nothing changes until Save.

## Conventions

- Every `.vue` file is ordered `<template>`, then `<script setup>`, then `<style scoped>`.
- Plain CSS only. Styles are scoped per component; only things shared by many files (buttons, drawers) are in `style.css`.
- Forms use `reactive`, and number inputs use `v-model.number`.
- Every `v-for` has a unique `:key`.
- Every fetch has a loading state and an error state (`v-if` / `v-else-if` / `v-else` in the template), including the TheMealDB calls.
- The API address is set once, in `constants.js`.