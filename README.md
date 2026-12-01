# Meal Planner

An internal tool for a nutrition coaching service. Coaches build a library of recipes, then assemble weekly meal plans for their clients.

| Folder | What it is |
|---|---|
| `api/` | Backend: Python, FastAPI, data saved in JSON files |
| `Meal-Planner-FE/` | Frontend: Vue 3 + Vue Router, built with Vite ([its own README](Meal-Planner-FE/README.md)) |

The two only talk over HTTP: the website at http://localhost:5173 calls the API at http://localhost:8000.

## Run it

You need two terminals. **Start the backend first.**

**Terminal 1: backend**
```
cd api
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```
Wait for `Application startup complete.` Interactive API docs: http://localhost:8000/docs

**Terminal 2: frontend**
```
cd Meal-Planner-FE
npm install
npm run dev
```
Open http://localhost:5173.

`pip install` and `npm install` are only needed the first time.

## Backend (api/)

| File | Job |
|---|---|
| `main.py` | The routes. Checks the rules and returns HTTP errors. Never opens a file. |
| `data.py` | **All** file access: load, save, next id, cascade deletes, duplicate check. |
| `models.py` | Pydantic models. Invalid values are rejected with 422 automatically. |
| `recipes.json`, `plans.json`, `plan_entries.json` | The data. Survives a server restart. |
| `requirements.txt` | Python packages to install. |

### Routes

| Method | URL | Does | Errors |
|---|---|---|---|
| GET | `/recipes` | all recipes | |
| GET | `/recipes/{id}` | one recipe | 404 |
| POST | `/recipes` | create (201) | 422 |
| PUT | `/recipes/{id}` | update | 404, 422 |
| DELETE | `/recipes/{id}` | delete + its entries (204) | 404 |
| GET | `/recipes/{id}/entries` | entries using this recipe | 404 |
| GET | `/plans` | all plans | |
| GET | `/plans/{id}` | one plan | 404 |
| POST | `/plans` | create (201) | 422 |
| PUT | `/plans/{id}` | update | 404, 422 |
| DELETE | `/plans/{id}` | delete + its entries (204) | 404 |
| GET | `/plans/{id}/entries` | entries in this plan | 404 |
| GET | `/entries` | all entries | |
| POST | `/entries` | create (201) | 404, 409, 422 |
| PUT | `/entries/{id}` | change day, meal slot, servings | 404, 409, 422 |
| DELETE | `/entries/{id}` | remove (204) | 404 |
| GET | `/stats` | everything the Dashboard needs | |

`/stats` returns `totalRecipes`, `totalPlans`, `totalEntries`, `activePlans`, `recentRecipes` (last 5 added), `mostUsed` (top 5 recipes by number of entries) and `categoryBreakdown`.

### The rules, and where they are enforced

| Rule | Where |
|---|---|
| **Referential integrity:** an entry's plan and recipe must exist | `create_entry` / `update_entry` in `main.py` → 404 |
| **No duplicates:** same recipe + plan + day + meal slot | `data.is_duplicate` → 409 |
| **Cascade delete:** deleting a recipe or plan removes its entries | `data.delete_recipe` / `data.delete_plan` |
| **Valid values:** day, mealType and status from fixed lists; servings ≥ 1 | `Literal[...]` and `Field(ge=1)` in `models.py` → 422 |

JSON files don't enforce relationships, so our code is the database engine. These rules live on the server, not only in the Vue forms.

## Why plan entries are their own file (many-to-many)

A recipe can appear in many plans, and a plan contains many recipes, so neither side can own the link. Each **entry** is the link, and it carries its own data: which day, which meal slot, how many servings.

That is why:
- the same recipe can be in one plan more than once (Monday lunch and Thursday dinner), but not twice in the same day and slot;
- an entry can be **edited** (moved to another day or slot, or given new servings), not only added or removed.