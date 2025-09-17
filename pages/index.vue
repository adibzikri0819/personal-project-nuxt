<template>
  <div class="home-page">
    <div class="hero-section">
      <h1 class="hero-title">Find Your Perfect Recipe</h1>
      <p class="hero-subtitle">Discover delicious recipes from around the world</p>
      <div class="search-container">
        <input 
          v-model="searchQuery" 
          type="text" 
          placeholder="Search for recipes..." 
          class="search-input"
          @keyup.enter="searchRecipes"
        />
        <button @click="searchRecipes" class="search-button">Search</button>
      </div>
    </div>

    <div class="featured-section">
      <h2>Featured Recipes</h2>
      <div class="recipe-grid">
        <div 
          v-for="recipe in featuredRecipes" 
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
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="categories-section">
      <h2>Browse by Category</h2>
      <div class="category-grid">
        <div 
          v-for="category in categories" 
          :key="category.name" 
          class="category-card"
          @click="searchByCategory(category.name)"
        >
          <div class="category-icon">{{ category.icon }}</div>
          <h3>{{ category.name }}</h3>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
const searchQuery = ref('')
const router = useRouter()

const featuredRecipes = ref([
  {
    id: 1,
    name: "Classic Spaghetti Carbonara",
    description: "A creamy Italian pasta dish with eggs, cheese, and pancetta",
    image: "https://images.unsplash.com/photo-1621996346565-e3dbc353d2e5?w=400&h=300&fit=crop",
    cookingTime: 20,
    difficulty: "Medium"
  },
  {
    id: 2,
    name: "Chicken Tikka Masala",
    description: "Tender chicken in a rich and creamy tomato-based curry",
    image: "https://images.unsplash.com/photo-1563379091339-03246963d4d0?w=400&h=300&fit=crop",
    cookingTime: 45,
    difficulty: "Medium"
  },
  {
    id: 3,
    name: "Chocolate Chip Cookies",
    description: "Soft and chewy homemade chocolate chip cookies",
    image: "https://images.unsplash.com/photo-1499636136210-6f4ee915583e?w=400&h=300&fit=crop",
    cookingTime: 30,
    difficulty: "Easy"
  }
])

const categories = ref([
  { name: "Italian", icon: "🍝" },
  { name: "Asian", icon: "🍜" },
  { name: "Mexican", icon: "🌮" },
  { name: "Desserts", icon: "🍰" },
  { name: "Healthy", icon: "🥗" },
  { name: "Quick", icon: "⚡" }
])

const searchRecipes = () => {
  if (searchQuery.value.trim()) {
    router.push(`/search?q=${encodeURIComponent(searchQuery.value)}`)
  }
}

const searchByCategory = (category) => {
  router.push(`/search?category=${encodeURIComponent(category)}`)
}

const goToRecipe = (recipeId) => {
  router.push(`/recipe/${recipeId}`)
}
</script>

<style scoped>
.home-page {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.hero-section {
  text-align: center;
  padding: 4rem 2rem;
  background: rgba(0, 0, 0, 0.3);
}

.hero-title {
  font-size: 3rem;
  font-weight: bold;
  margin-bottom: 1rem;
}

.hero-subtitle {
  font-size: 1.2rem;
  margin-bottom: 2rem;
  opacity: 0.9;
}

.search-container {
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

.featured-section, .categories-section {
  padding: 4rem 2rem;
  background: white;
  color: #333;
}

.featured-section h2, .categories-section h2 {
  text-align: center;
  font-size: 2.5rem;
  margin-bottom: 3rem;
  color: #333;
}

.recipe-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
  max-width: 1200px;
  margin: 0 auto;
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
}

.cooking-time::before {
  content: "⏱️ ";
}

.difficulty::before {
  content: "⭐ ";
}

.category-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  gap: 1.5rem;
  max-width: 800px;
  margin: 0 auto;
}

.category-card {
  background: #f8f9fa;
  padding: 2rem 1rem;
  border-radius: 12px;
  text-align: center;
  cursor: pointer;
  transition: all 0.3s;
  border: 2px solid transparent;
}

.category-card:hover {
  background: #e9ecef;
  border-color: #667eea;
  transform: translateY(-3px);
}

.category-icon {
  font-size: 2.5rem;
  margin-bottom: 1rem;
}

.category-card h3 {
  font-size: 1.1rem;
  color: #333;
  margin: 0;
}

@media (max-width: 768px) {
  .hero-title {
    font-size: 2rem;
  }
  
  .search-container {
    flex-direction: column;
  }
  
  .recipe-grid {
    grid-template-columns: 1fr;
  }
}
</style>
