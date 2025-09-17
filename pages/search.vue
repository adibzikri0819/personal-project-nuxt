<template>
  <div class="search-page">
    <div class="search-header">
      <div class="container">
        <h1>Search Recipes</h1>
        <div class="search-form">
          <input 
            v-model="searchQuery" 
            type="text" 
            placeholder="Search for recipes..." 
            class="search-input"
            @keyup.enter="performSearch"
          />
          <button @click="performSearch" class="search-button">Search</button>
        </div>
      </div>
    </div>

    <div class="filters-section">
      <div class="container">
        <div class="filters">
          <select v-model="selectedCategory" class="filter-select">
            <option value="">All Categories</option>
            <option v-for="category in categories" :key="category" :value="category">
              {{ category }}
            </option>
          </select>
          
          <select v-model="selectedDifficulty" class="filter-select">
            <option value="">All Difficulties</option>
            <option value="Easy">Easy</option>
            <option value="Medium">Medium</option>
            <option value="Hard">Hard</option>
          </select>
          
          <select v-model="maxCookingTime" class="filter-select">
            <option value="">Any Time</option>
            <option value="15">Under 15 min</option>
            <option value="30">Under 30 min</option>
            <option value="60">Under 1 hour</option>
          </select>
        </div>
      </div>
    </div>

    <div class="results-section">
      <div class="container">
        <div v-if="loading" class="loading">
          <p>Searching for recipes...</p>
        </div>
        
        <div v-else-if="filteredRecipes.length === 0" class="no-results">
          <h2>No recipes found</h2>
          <p>Try adjusting your search criteria or browse our featured recipes.</p>
        </div>
        
        <div v-else>
          <div class="results-header">
            <h2>{{ filteredRecipes.length }} recipe{{ filteredRecipes.length !== 1 ? 's' : '' }} found</h2>
            <div class="sort-options">
              <select v-model="sortBy" class="sort-select">
                <option value="name">Sort by Name</option>
                <option value="cookingTime">Sort by Cooking Time</option>
                <option value="difficulty">Sort by Difficulty</option>
              </select>
            </div>
          </div>
          
          <div class="recipe-grid">
            <div 
              v-for="recipe in sortedRecipes" 
              :key="recipe.id" 
              class="recipe-card"
              @click="goToRecipe(recipe.id)"
            >
              <img :src="recipe.image" :alt="recipe.name" class="recipe-image" />
              <div class="recipe-info">
                <h3 class="recipe-name">{{ recipe.name }}</h3>
                <p class="recipe-description">{{ recipe.description }}</p>
                <div class="recipe-meta">
                  <span class="cooking-time">{{ recipe.cookingTime }} min</span>
                  <span class="difficulty">{{ recipe.difficulty }}</span>
                  <span class="category">{{ recipe.category }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
const route = useRoute()
const router = useRouter()

const searchQuery = ref(route.query.q || '')
const selectedCategory = ref(route.query.category || '')
const selectedDifficulty = ref('')
const maxCookingTime = ref('')
const sortBy = ref('name')
const loading = ref(false)

const categories = ref(['Italian', 'Asian', 'Mexican', 'Desserts', 'Healthy', 'Quick', 'Mediterranean', 'American'])

const allRecipes = ref([
  {
    id: 1,
    name: "Classic Spaghetti Carbonara",
    description: "A creamy Italian pasta dish with eggs, cheese, and pancetta",
    image: "https://images.unsplash.com/photo-1621996346565-e3dbc353d2e5?w=400&h=300&fit=crop",
    cookingTime: 20,
    difficulty: "Medium",
    category: "Italian"
  },
  {
    id: 2,
    name: "Chicken Tikka Masala",
    description: "Tender chicken in a rich and creamy tomato-based curry",
    image: "https://images.unsplash.com/photo-1563379091339-03246963d4d0?w=400&h=300&fit=crop",
    cookingTime: 45,
    difficulty: "Medium",
    category: "Asian"
  },
  {
    id: 3,
    name: "Chocolate Chip Cookies",
    description: "Soft and chewy homemade chocolate chip cookies",
    image: "https://images.unsplash.com/photo-1499636136210-6f4ee915583e?w=400&h=300&fit=crop",
    cookingTime: 30,
    difficulty: "Easy",
    category: "Desserts"
  },
  {
    id: 4,
    name: "Beef Tacos",
    description: "Spicy ground beef tacos with fresh vegetables and salsa",
    image: "https://images.unsplash.com/photo-1565299624946-b28f40a0ca4b?w=400&h=300&fit=crop",
    cookingTime: 25,
    difficulty: "Easy",
    category: "Mexican"
  },
  {
    id: 5,
    name: "Caesar Salad",
    description: "Fresh romaine lettuce with homemade croutons and parmesan",
    image: "https://images.unsplash.com/photo-1546793665-c74683f339c1?w=400&h=300&fit=crop",
    cookingTime: 15,
    difficulty: "Easy",
    category: "Healthy"
  },
  {
    id: 6,
    name: "Beef Wellington",
    description: "Tender beef fillet wrapped in puff pastry with mushroom duxelles",
    image: "https://images.unsplash.com/photo-1546833999-b9f581a1996d?w=400&h=300&fit=crop",
    cookingTime: 120,
    difficulty: "Hard",
    category: "American"
  },
  {
    id: 7,
    name: "Pad Thai",
    description: "Stir-fried rice noodles with shrimp, tofu, and tamarind sauce",
    image: "https://images.unsplash.com/photo-1565557623262-b51c2513a641?w=400&h=300&fit=crop",
    cookingTime: 30,
    difficulty: "Medium",
    category: "Asian"
  },
  {
    id: 8,
    name: "Margherita Pizza",
    description: "Classic Italian pizza with tomato sauce, mozzarella, and basil",
    image: "https://images.unsplash.com/photo-1565299624946-b28f40a0ca4b?w=400&h=300&fit=crop",
    cookingTime: 35,
    difficulty: "Medium",
    category: "Italian"
  }
])

const filteredRecipes = computed(() => {
  let filtered = allRecipes.value

  if (searchQuery.value) {
    filtered = filtered.filter(recipe => 
      recipe.name.toLowerCase().includes(searchQuery.value.toLowerCase()) ||
      recipe.description.toLowerCase().includes(searchQuery.value.toLowerCase())
    )
  }

  if (selectedCategory.value) {
    filtered = filtered.filter(recipe => recipe.category === selectedCategory.value)
  }

  if (selectedDifficulty.value) {
    filtered = filtered.filter(recipe => recipe.difficulty === selectedDifficulty.value)
  }

  if (maxCookingTime.value) {
    filtered = filtered.filter(recipe => recipe.cookingTime <= parseInt(maxCookingTime.value))
  }

  return filtered
})

const sortedRecipes = computed(() => {
  const sorted = [...filteredRecipes.value]
  
  switch (sortBy.value) {
    case 'name':
      return sorted.sort((a, b) => a.name.localeCompare(b.name))
    case 'cookingTime':
      return sorted.sort((a, b) => a.cookingTime - b.cookingTime)
    case 'difficulty':
      const difficultyOrder = { 'Easy': 1, 'Medium': 2, 'Hard': 3 }
      return sorted.sort((a, b) => difficultyOrder[a.difficulty] - difficultyOrder[b.difficulty])
    default:
      return sorted
  }
})

const performSearch = () => {
  loading.value = true
  // Simulate API call
  setTimeout(() => {
    loading.value = false
  }, 500)
}

const goToRecipe = (recipeId) => {
  router.push(`/recipe/${recipeId}`)
}

// Watch for filter changes and update URL
watch([searchQuery, selectedCategory, selectedDifficulty, maxCookingTime], () => {
  const query = {}
  if (searchQuery.value) query.q = searchQuery.value
  if (selectedCategory.value) query.category = selectedCategory.value
  if (selectedDifficulty.value) query.difficulty = selectedDifficulty.value
  if (maxCookingTime.value) query.time = maxCookingTime.value
  
  router.replace({ query })
})

// Perform search on mount if there's a query
onMounted(() => {
  if (searchQuery.value || selectedCategory.value) {
    performSearch()
  }
})
</script>

<style scoped>
.search-page {
  min-height: 100vh;
  background: #f8f9fa;
}

.search-header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 3rem 0;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 2rem;
}

.search-header h1 {
  font-size: 2.5rem;
  text-align: center;
  margin-bottom: 2rem;
}

.search-form {
  display: flex;
  max-width: 600px;
  margin: 0 auto;
  gap: 1rem;
}

.search-input {
  flex: 1;
  padding: 1rem;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
}

.search-button {
  padding: 1rem 2rem;
  background: #ff6b6b;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  cursor: pointer;
  transition: background 0.3s;
}

.search-button:hover {
  background: #ff5252;
}

.filters-section {
  background: white;
  padding: 2rem 0;
  border-bottom: 1px solid #e9ecef;
}

.filters {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
  justify-content: center;
}

.filter-select, .sort-select {
  padding: 0.75rem 1rem;
  border: 1px solid #ddd;
  border-radius: 8px;
  font-size: 1rem;
  background: white;
  min-width: 150px;
}

.results-section {
  padding: 3rem 0;
}

.loading, .no-results {
  text-align: center;
  padding: 3rem;
  color: #666;
}

.results-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
  flex-wrap: wrap;
  gap: 1rem;
}

.results-header h2 {
  color: #333;
  margin: 0;
}

.recipe-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 2rem;
}

.recipe-card {
  background: white;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  cursor: pointer;
  transition: transform 0.3s, box-shadow 0.3s;
}

.recipe-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
}

.recipe-image {
  width: 100%;
  height: 200px;
  object-fit: cover;
}

.recipe-info {
  padding: 1.5rem;
}

.recipe-name {
  font-size: 1.3rem;
  font-weight: bold;
  margin-bottom: 0.5rem;
  color: #333;
}

.recipe-description {
  color: #666;
  margin-bottom: 1rem;
  line-height: 1.5;
}

.recipe-meta {
  display: flex;
  justify-content: space-between;
  font-size: 0.9rem;
  color: #888;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.cooking-time::before {
  content: "⏱️ ";
}

.difficulty::before {
  content: "⭐ ";
}

.category::before {
  content: "🏷️ ";
}

@media (max-width: 768px) {
  .search-form {
    flex-direction: column;
  }
  
  .filters {
    flex-direction: column;
    align-items: center;
  }
  
  .results-header {
    flex-direction: column;
    align-items: flex-start;
  }
  
  .recipe-grid {
    grid-template-columns: 1fr;
  }
}
</style>
