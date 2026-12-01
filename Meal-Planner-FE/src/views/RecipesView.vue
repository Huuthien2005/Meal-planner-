<template>
  <div>
    <!-- LEFT DRAWER: add / edit form -->
    <div class="drawer" :class="{ open: showForm }">
      <RecipeForm :key="formKey" :recipe="editing" :error="formError" @save="saveRecipe" @close="closeForm" />
    </div>

    <!-- RIGHT DRAWER: one recipe's details, plan usage, add to plan, remove from plan -->
    <div class="drawer from-right" :class="{ open: showDetail }">
      <RecipeDetail
        v-if="selectedRecipe"
        :key="selectedId"
        :recipe="selectedRecipe"
        :entries="selectedEntries"
        :plans="plans"
        :error="entryError"
        @close="closeDetail"
        @edit="openEdit(selectedRecipe)"
        @add-entry="addEntry"
        @remove-entry="removeEntry"
      />
    </div>

    <!-- THE PAGE: moves aside while a drawer is open -->
    <div class="slide-page" :class="{ 'pushed-left': showForm, 'pushed-right': showDetail }">
      <div class="recipes">
        <div class="header">
          <h1>Recipes</h1>
          <button class="btn btn-primary" @click="openAdd">+ Add recipe</button>
        </div>

        <p v-if="loading" class="state">Loading recipes...</p>
        <p v-else-if="error" class="state error">⚠ {{ error }}</p>

        <section v-else class="panel">
          <p v-if="recipes.length === 0" class="empty">No recipes yet. Click "Add recipe" to create your first one.</p>

          <div v-else class="table-wrap">
            <table>
              <thead>
                <tr>
                  <th>Title</th>
                  <th>Category</th>
                  <th>Area</th>
                  <th class="num">Prep (min)</th>
                  <th class="num">Calories</th>
                  <th class="num">Plans</th>
                  <th></th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="r in recipes" :key="r.id" :class="{ selected: showDetail && r.id === selectedId }">
                  <td>
                    <!-- Click the title to open the details drawer -->
                    <button class="title-link" @click="openDetail(r)">{{ r.title }}</button>
                  </td>
                  <td>{{ r.category }}</td>
                  <td>{{ r.area }}</td>
                  <td class="num">{{ r.prepTime }}</td>
                  <td class="num">{{ r.calories }}</td>
                  <td class="num">{{ planCount(r.id) }}</td>
                  <td class="actions">
                    <button class="btn btn-small" @click="openEdit(r)">Edit</button>
                    <button class="btn btn-small btn-danger" @click="deleteRecipe(r)">Delete</button>
                  </td>
                </tr>
              </tbody>
            </table>    
          </div>
        </section>
      </div>
    </div>
  </div>
</template>

<script setup>
    import { ref, computed } from 'vue'
    import { getJSON, send } from '../composables/request.js'

    import RecipeForm from '../components/Recipe/RecipeForm.vue'
    import RecipeDetail from '../components/Recipe/RecipeDetail.vue'

        // ── DATA from the API ────────────────────────────────────
    // Start empty; loadAll() fills them from the server.
    const recipes = ref([])
    const plans   = ref([])
    const entries = ref([])

    const loading = ref(true)
    const error   = ref(null)

    // Load all three lists at the same time
    async function loadAll() {
        loading.value = true
        error.value = null
        try {
            const [r, p, e] = await Promise.all([
                getJSON('/recipes'),
                getJSON('/plans'),
                getJSON('/entries'),
            ])
            recipes.value = r
            plans.value = p
            entries.value = e
        } catch (err) {
            error.value = err.message
        } finally {
            loading.value = false
        }
    }

    loadAll()

    // ── LEFT DRAWER: the add / edit form ─────────────────────
    const showForm = ref(false)   // is the form drawer open?
    const editing  = ref(null)    // the recipe being edited, or null when adding
    const formKey  = ref(0)       // a new key = a brand-new form (clears old text)

    function openAdd() {
    formError.value = ''
    editing.value = null
    formKey.value++
    showDetail.value = false    // only one drawer at a time
    showForm.value = true
    }

    function openEdit(recipe) {
    formError.value = ''
    editing.value = recipe
    formKey.value++
    showDetail.value = false
    showForm.value = true
    }

    // We only hide the drawer. We do NOT reset "editing" here, otherwise the
    // title would flip to "New recipe" while the drawer is still sliding out.
    function closeForm() {
    showForm.value = false
    }

    // ── RIGHT DRAWER: the details ────────────────────────────
    const showDetail = ref(false)   // is the details drawer open?
    const selectedId = ref(null)    // which recipe is shown
    const entryError = ref('')      // message shown under the "Add to a plan" form

    const selectedRecipe = computed(() =>
    recipes.value.find(r => r.id === selectedId.value) || null
    )

    // This recipe's entries, each with its plan's name added for display
    const selectedEntries = computed(() =>
    entries.value
        .filter(e => e.recipeId === selectedId.value)
        .map(e => ({ ...e, planName: planName(e.planId) }))
    )

    function openDetail(recipe) {
    selectedId.value = recipe.id
    entryError.value = ''
    showForm.value = false      // only one drawer at a time
    showDetail.value = true
    }

    function closeDetail() {
    showDetail.value = false
    }

    function planName(planId) {
    const plan = plans.value.find(p => p.id === planId)
    return plan ? plan.name : '(deleted plan)'
    }

    // How many DIFFERENT plans use this recipe.
    // A Set keeps each plan only once, even if the recipe is in it twice.
    function planCount(recipeId) {
    const planIds = entries.value.filter(e => e.recipeId === recipeId).map(e => e.planId)
    return new Set(planIds).size
    }

    // // ── ADD / REMOVE A RECIPE FROM A PLAN ────────────────────
    // function nextEntryId() {
    // return Math.max(0, ...entries.value.map(e => e.id)) + 1
    // }

    async function addEntry(data) {
      entryError.value = ''
      try {
          const created = await send('POST', '/entries', {
              ...data,                     // planId, day, mealType, servings (from RecipeDetail)
              recipeId: selectedId.value,  // the recipe whose drawer is open
          })
          entries.value.push(created)
      } catch (err) {
          entryError.value = err.message   // e.g. the server's 409 "already in that plan" message
      }
    }

    async function removeEntry(entry) {
      if (!confirm(`Remove from "${entry.planName}" (${entry.day} ${entry.mealType})?`)) return
      try {
          await send('DELETE', `/entries/${entry.id}`)
          entries.value = entries.value.filter(e => e.id !== entry.id)
      } catch (err) {
          entryError.value = err.message
      }
    }

    // // ── ADD / EDIT / DELETE A RECIPE ─────────────────────────
    // function nextId() {
    // return Math.max(0, ...recipes.value.map(r => r.id)) + 1
    // }

    const formError = ref('')    // message shown at the bottom of the recipe form

    async function saveRecipe(data) {
        formError.value = ''
        try {
            if (editing.value) {
                // EDIT: PUT the changes, then swap in the server's version
                const updated = await send('PUT', `/recipes/${editing.value.id}`, data)
                recipes.value = recipes.value.map(r => r.id === updated.id ? updated : r)
            } else {
                // ADD: POST it; the server sends it back WITH its new id
                const created = await send('POST', '/recipes', data)
                recipes.value.push(created)
            }
            closeForm()
        } catch (err) {
            formError.value = err.message   // keep the drawer open and show why
        }
    }

    async function deleteRecipe(recipe) {
      const count = planCount(recipe.id)
      const warning = count > 0 ? ` It will also be removed from ${count} plan(s).` : ''
      if (!confirm(`Delete "${recipe.title}"?${warning}`)) return

      try {
          await send('DELETE', `/recipes/${recipe.id}`)
      } catch (err) {
          alert(`Could not delete: ${err.message}`)
          return                                   // keep the screen as it was
      }

      // The SERVER already removed the recipe AND its entries (cascade).
      // Do the same on screen, so we don't have to reload everything.
      recipes.value = recipes.value.filter(r => r.id !== recipe.id)
      entries.value = entries.value.filter(e => e.recipeId !== recipe.id)

      if (selectedId.value === recipe.id) {
          closeDetail()
          selectedId.value = null
      }
      if (editing.value && editing.value.id === recipe.id) closeForm()
    }
</script>

<style scoped>
    .recipes { max-width: 1000px; margin: 0 auto; padding: 1.75rem 1.25rem 3rem; }
    .header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 1.25rem; }
    h1 { font-size: 1.6rem; margin: 0; }

    .panel { background: white; border-radius: 8px; padding: 1rem 1.25rem; box-shadow: 0 1px 4px rgba(0, 0, 0, 0.07); }
    .table-wrap { overflow-x: auto; }
    table { width: 100%; border-collapse: collapse; }
    th, td { text-align: left; padding: 0.65rem 0.7rem; border-bottom: 1px solid #f0f2f0; }
    th { font-size: 0.82rem; color: #6b7280; }
    .num { text-align: right; }
    .actions { display: flex; gap: 0.4rem; justify-content: flex-end; white-space: nowrap; }
    tr.selected { background: #f1f7f3; }

    /* A button that looks like a link */
    .title-link {
    background: none; border: none; padding: 0; font: inherit; font-weight: 700;
    color: #1f4f3a; cursor: pointer; text-align: left;
    }
    .title-link:hover { text-decoration: underline; }

    .state { color: #9ca3af; }
    .error { color: #dc2626; }
    .empty { color: #9ca3af; font-style: italic; }
</style>