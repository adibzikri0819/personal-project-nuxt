<template>
  <div class="recipe-detail-page">
    <div v-if="loading" class="loading">
      <p>Loading recipe...</p>
    </div>
    
    <div v-else-if="!recipe" class="not-found">
      <h1>Recipe Not Found</h1>
      <p>The recipe you're looking for doesn't exist.</p>
      <NuxtLink to="/" class="back-button">Back to Home</NuxtLink>
    </div>
    
    <div v-else class="recipe-content">
      <!-- Recipe Header -->
      <div class="recipe-header">
        <div class="recipe-image-container">
          <img :src="recipe.image" :alt="recipe.name" class="recipe-image" />
        </div>
        <div class="recipe-info">
          <h1 class="recipe-title">{{ recipe.name }}</h1>
          <p class="recipe-description">{{ recipe.description }}</p>
          
          <div class="recipe-meta">
            <div class="meta-item">
              <span class="meta-icon">⏱️</span>
              <span class="meta-label">Cooking Time</span>
              <span class="meta-value">{{ recipe.cookingTime }} minutes</span>
            </div>
            <div class="meta-item">
              <span class="meta-icon">👥</span>
              <span class="meta-label">Servings</span>
              <span class="meta-value">{{ recipe.servings }} people</span>
            </div>
            <div class="meta-item">
              <span class="meta-icon">⭐</span>
              <span class="meta-label">Difficulty</span>
              <span class="meta-value">{{ recipe.difficulty }}</span>
            </div>
            <div class="meta-item">
              <span class="meta-icon">🏷️</span>
              <span class="meta-label">Category</span>
              <span class="meta-value">{{ recipe.category }}</span>
            </div>
          </div>
        </div>
      </div>

      <!-- Recipe Content -->
      <div class="recipe-body">
        <div class="ingredients-section">
          <h2>Ingredients</h2>
          <ul class="ingredients-list">
            <li v-for="ingredient in recipe.ingredients" :key="ingredient" class="ingredient-item">
              {{ ingredient }}
            </li>
          </ul>
        </div>

        <div class="instructions-section">
          <h2>Instructions</h2>
          <ol class="instructions-list">
            <li v-for="(instruction, index) in recipe.instructions" :key="index" class="instruction-item">
              {{ instruction }}
            </li>
          </ol>
        </div>
      </div>

      <!-- Nutrition Info -->
      <div v-if="recipe.nutrition" class="nutrition-section">
        <h2>Nutrition Information</h2>
        <div class="nutrition-grid">
          <div class="nutrition-item">
            <span class="nutrition-label">Calories</span>
            <span class="nutrition-value">{{ recipe.nutrition.calories }}</span>
          </div>
          <div class="nutrition-item">
            <span class="nutrition-label">Protein</span>
            <span class="nutrition-value">{{ recipe.nutrition.protein }}g</span>
          </div>
          <div class="nutrition-item">
            <span class="nutrition-label">Carbs</span>
            <span class="nutrition-value">{{ recipe.nutrition.carbs }}g</span>
          </div>
          <div class="nutrition-item">
            <span class="nutrition-label">Fat</span>
            <span class="nutrition-value">{{ recipe.nutrition.fat }}g</span>
          </div>
        </div>
      </div>

      <!-- Action Buttons -->
      <div class="action-buttons">
        <button @click="printRecipe" class="action-button print-button">
          🖨️ Print Recipe
        </button>
        <button @click="shareRecipe" class="action-button share-button">
          📤 Share Recipe
        </button>
        <NuxtLink to="/search" class="action-button back-button">
          ← Back to Search
        </NuxtLink>
      </div>
    </div>
  </div>
</template>

<script setup>
const route = useRoute()
const router = useRouter()

const loading = ref(true)
const recipe = ref(null)

// Mock recipe data - in a real app, this would come from an API
const recipeData = {
  1: {
    id: 1,
    name: "Classic Spaghetti Carbonara",
    description: "A creamy Italian pasta dish with eggs, cheese, and pancetta. This traditional Roman recipe is simple yet incredibly flavorful.",
    image: "https://images.unsplash.com/photo-1621996346565-e3dbc353d2e5?w=800&h=600&fit=crop",
    cookingTime: 20,
    servings: 4,
    difficulty: "Medium",
    category: "Italian",
    ingredients: [
      "400g spaghetti",
      "200g pancetta or guanciale, diced",
      "4 large eggs",
      "100g Pecorino Romano cheese, grated",
      "2 cloves garlic, minced",
      "Black pepper, freshly ground",
      "Salt to taste",
      "2 tbsp olive oil"
    ],
    instructions: [
      "Bring a large pot of salted water to boil and cook spaghetti according to package directions until al dente.",
      "While pasta cooks, heat olive oil in a large skillet over medium heat. Add pancetta and cook until crispy, about 5-7 minutes.",
      "Add minced garlic to the skillet and cook for 1 minute until fragrant.",
      "In a bowl, whisk together eggs, grated cheese, and a generous amount of black pepper.",
      "Drain pasta, reserving 1 cup of pasta water. Add hot pasta to the skillet with pancetta.",
      "Remove skillet from heat and quickly toss pasta with the egg mixture, adding pasta water gradually until creamy.",
      "Serve immediately with extra cheese and black pepper on top."
    ],
    nutrition: {
      calories: 520,
      protein: 28,
      carbs: 45,
      fat: 24
    }
  },
  4: {
    id: 4,
    name: "Beef Tacos",
    description: "Spicy ground beef tacos with fresh vegetables and salsa. Perfect for a quick and tasty meal.",
    image: "https://images.unsplash.com/photo-1565299624946-b28f40a0ca4b?w=800&h=600&fit=crop",
    cookingTime: 25,
    servings: 4,
    difficulty: "Easy",
    category: "Mexican",
    ingredients: [
      "500g ground beef",
      "1 tbsp olive oil",
      "1 small onion, finely chopped",
      "2 cloves garlic, minced",
      "2 tbsp taco seasoning",
      "8 small corn or flour tortillas",
      "1 cup shredded lettuce",
      "1 cup diced tomatoes",
      "1/2 cup shredded cheddar",
      "Salsa and sour cream, to serve",
      "Salt and pepper to taste"
    ],
    instructions: [
      "Heat olive oil in a skillet over medium heat. Add onion and cook until softened, about 3 minutes.",
      "Add garlic and cook for 30 seconds until fragrant.",
      "Add ground beef, season with salt and pepper, and cook until browned, breaking it up, about 6–8 minutes.",
      "Stir in taco seasoning and a splash of water; simmer 2 minutes until coated.",
      "Warm tortillas in a dry pan or microwave.",
      "Assemble tacos with beef, lettuce, tomatoes, cheese, salsa, and sour cream. Serve immediately."
    ],
    nutrition: {
      calories: 420,
      protein: 24,
      carbs: 35,
      fat: 20
    }
  },
  5: {
    id: 5,
    name: "Caesar Salad",
    description: "Fresh romaine lettuce tossed with creamy Caesar dressing, homemade croutons, and parmesan.",
    image: "https://images.unsplash.com/photo-1546793665-c74683f339c1?w=800&h=600&fit=crop",
    cookingTime: 15,
    servings: 4,
    difficulty: "Easy",
    category: "Healthy",
    ingredients: [
      "1 large head romaine lettuce, chopped",
      "2 cups croutons",
      "1/2 cup grated Parmesan",
      "1/3 cup mayonnaise",
      "1 tbsp lemon juice",
      "1 tsp Dijon mustard",
      "1 small garlic clove, minced",
      "2 tbsp olive oil",
      "Salt and black pepper to taste"
    ],
    instructions: [
      "Whisk together mayonnaise, lemon juice, Dijon, garlic, olive oil, salt, and pepper to make the dressing.",
      "In a large bowl, toss romaine with enough dressing to coat.",
      "Add croutons and Parmesan, toss again, and serve immediately."
    ],
    nutrition: {
      calories: 250,
      protein: 8,
      carbs: 16,
      fat: 17
    }
  },
  6: {
    id: 6,
    name: "Beef Wellington",
    description: "Tender beef fillet wrapped in puff pastry with mushroom duxelles and prosciutto.",
    image: "https://images.unsplash.com/photo-1546833999-b9f581a1996d?w=800&h=600&fit=crop",
    cookingTime: 120,
    servings: 6,
    difficulty: "Hard",
    category: "American",
    ingredients: [
      "1kg beef tenderloin",
      "2 tbsp olive oil",
      "500g mushrooms, finely chopped",
      "2 shallots, finely chopped",
      "2 cloves garlic, minced",
      "2 tbsp butter",
      "6-8 slices prosciutto",
      "2 tbsp Dijon mustard",
      "1 sheet puff pastry",
      "1 egg, beaten (egg wash)",
      "Salt and black pepper"
    ],
    instructions: [
      "Season beef generously; sear on all sides in hot oil. Cool, then brush with Dijon.",
      "Cook mushrooms, shallots, and garlic with butter until dry to make duxelles; cool.",
      "Lay prosciutto on plastic wrap, spread duxelles, place beef on top, and roll tightly. Chill 20 minutes.",
      "Wrap in puff pastry, seal edges, brush with egg wash, and chill 15 minutes.",
      "Bake at 200°C/400°F for 25–35 minutes until pastry is golden and center is 50–55°C/125–130°F for medium-rare.",
      "Rest 10 minutes, slice, and serve."
    ],
    nutrition: {
      calories: 680,
      protein: 42,
      carbs: 32,
      fat: 41
    }
  },
  7: {
    id: 7,
    name: "Pad Thai",
    description: "Stir-fried rice noodles with shrimp, tofu, egg, and tamarind sauce.",
    image: "https://images.unsplash.com/photo-1565557623262-b51c2513a641?w=800&h=600&fit=crop",
    cookingTime: 30,
    servings: 4,
    difficulty: "Medium",
    category: "Asian",
    ingredients: [
      "200g flat rice noodles",
      "200g shrimp, peeled",
      "150g firm tofu, cubed",
      "2 eggs, lightly beaten",
      "2 tbsp vegetable oil",
      "2 cloves garlic, minced",
      "2 tbsp fish sauce",
      "2 tbsp tamarind paste",
      "1 tbsp brown sugar",
      "1 cup bean sprouts",
      "2 green onions, sliced",
      "1/4 cup roasted peanuts, chopped",
      "Lime wedges, to serve"
    ],
    instructions: [
      "Soak noodles in warm water until pliable; drain.",
      "Whisk fish sauce, tamarind paste, and brown sugar to make the sauce.",
      "Heat oil in a wok; sauté garlic 15 seconds, add tofu and shrimp, cook until shrimp are pink.",
      "Push to one side, add eggs, scramble until just set, then add noodles and sauce.",
      "Toss until noodles are coated; add bean sprouts and green onions. Top with peanuts and serve with lime."
    ],
    nutrition: {
      calories: 520,
      protein: 28,
      carbs: 66,
      fat: 16
    }
  },
  8: {
    id: 8,
    name: "Margherita Pizza",
    description: "Classic Italian pizza with tomato sauce, fresh mozzarella, and basil.",
    image: "https://images.unsplash.com/photo-1565299624946-b28f40a0ca4b?w=800&h=600&fit=crop",
    cookingTime: 35,
    servings: 2,
    difficulty: "Medium",
    category: "Italian",
    ingredients: [
      "1 pizza dough (250–300g)",
      "1/2 cup tomato sauce",
      "200g fresh mozzarella, sliced",
      "Fresh basil leaves",
      "1 tbsp olive oil",
      "Salt and pepper to taste"
    ],
    instructions: [
      "Preheat oven and pizza stone to 250°C/480°F (or highest setting).",
      "Stretch dough on a floured surface to a 10–12 inch round.",
      "Spread tomato sauce thinly, top with mozzarella and a drizzle of olive oil.",
      "Bake 7–10 minutes until crust is puffed and cheese is bubbling.",
      "Top with fresh basil, season, slice, and serve."
    ],
    nutrition: {
      calories: 620,
      protein: 26,
      carbs: 72,
      fat: 24
    }
  },
  2: {
    id: 2,
    name: "Chicken Tikka Masala",
    description: "Tender chicken in a rich and creamy tomato-based curry. This popular Indian dish is perfect served with basmati rice or naan bread.",
    image: "https://images.unsplash.com/photo-1563379091339-03246963d4d0?w=800&h=600&fit=crop",
    cookingTime: 45,
    servings: 6,
    difficulty: "Medium",
    category: "Asian",
    ingredients: [
      "1.5 lbs chicken breast, cut into cubes",
      "1 cup plain yogurt",
      "2 tbsp lemon juice",
      "2 tsp ground cumin",
      "2 tsp paprika",
      "1 tsp turmeric",
      "1 tsp garam masala",
      "2 tbsp vegetable oil",
      "1 large onion, diced",
      "4 cloves garlic, minced",
      "1 tbsp fresh ginger, grated",
      "1 can (14 oz) crushed tomatoes",
      "1 cup heavy cream",
      "Salt and pepper to taste",
      "Fresh cilantro for garnish"
    ],
    instructions: [
      "Marinate chicken with yogurt, lemon juice, cumin, paprika, turmeric, and garam masala for at least 30 minutes.",
      "Heat oil in a large skillet over medium-high heat. Cook chicken until golden and cooked through, about 6-8 minutes. Remove and set aside.",
      "In the same skillet, add onion and cook until softened, about 5 minutes.",
      "Add garlic and ginger, cook for 1 minute until fragrant.",
      "Add crushed tomatoes and bring to a simmer. Cook for 10 minutes until sauce thickens.",
      "Return chicken to the skillet and add heavy cream. Simmer for 5 minutes.",
      "Season with salt and pepper. Garnish with fresh cilantro and serve with rice or naan."
    ],
    nutrition: {
      calories: 380,
      protein: 35,
      carbs: 12,
      fat: 22
    }
  },
  3: {
    id: 3,
    name: "Chocolate Chip Cookies",
    description: "Soft and chewy homemade chocolate chip cookies. These classic cookies are perfect for any occasion and always a crowd favorite.",
    image: "https://images.unsplash.com/photo-1499636136210-6f4ee915583e?w=800&h=600&fit=crop",
    cookingTime: 30,
    servings: 24,
    difficulty: "Easy",
    category: "Desserts",
    ingredients: [
      "2 1/4 cups all-purpose flour",
      "1 tsp baking soda",
      "1 tsp salt",
      "1 cup butter, softened",
      "3/4 cup granulated sugar",
      "3/4 cup brown sugar",
      "2 large eggs",
      "2 tsp vanilla extract",
      "2 cups chocolate chips",
      "1 cup chopped nuts (optional)"
    ],
    instructions: [
      "Preheat oven to 375°F (190°C). Line baking sheets with parchment paper.",
      "In a medium bowl, whisk together flour, baking soda, and salt. Set aside.",
      "In a large bowl, cream together butter and both sugars until light and fluffy, about 3-4 minutes.",
      "Beat in eggs one at a time, then add vanilla extract.",
      "Gradually mix in the flour mixture until just combined.",
      "Fold in chocolate chips and nuts (if using).",
      "Drop rounded tablespoons of dough onto prepared baking sheets, spacing 2 inches apart.",
      "Bake for 9-11 minutes until edges are golden brown. Cool on baking sheet for 2 minutes before transferring to wire rack."
    ],
    nutrition: {
      calories: 180,
      protein: 2,
      carbs: 22,
      fat: 9
    }
  },
  4: {
    id: 4,
    name: "Beef Tacos",
    description: "Spicy ground beef tacos with fresh vegetables and salsa. A quick and delicious Mexican classic that's perfect for weeknight dinners.",
    image: "https://images.unsplash.com/photo-1565299624946-b28f40a0ca4b?w=800&h=600&fit=crop",
    cookingTime: 25,
    servings: 4,
    difficulty: "Easy",
    category: "Mexican",
    ingredients: [
      "1 lb ground beef",
      "1 packet taco seasoning",
      "8 taco shells or tortillas",
      "1 cup shredded lettuce",
      "1 cup diced tomatoes",
      "1/2 cup shredded cheddar cheese",
      "1/2 cup sour cream",
      "1/4 cup diced onions",
      "1/4 cup sliced black olives",
      "1 jalapeño, sliced (optional)",
      "2 tbsp olive oil",
      "Salt and pepper to taste"
    ],
    instructions: [
      "Heat olive oil in a large skillet over medium-high heat. Add ground beef and cook until browned, breaking it up with a spoon.",
      "Drain excess fat and add taco seasoning according to package directions. Simmer for 5 minutes.",
      "Warm taco shells in the oven according to package directions.",
      "Fill each taco shell with seasoned beef.",
      "Top with lettuce, tomatoes, cheese, onions, olives, and jalapeños.",
      "Add a dollop of sour cream and serve immediately."
    ],
    nutrition: {
      calories: 420,
      protein: 28,
      carbs: 32,
      fat: 22
    }
  },
  5: {
    id: 5,
    name: "Caesar Salad",
    description: "Fresh romaine lettuce with homemade croutons, parmesan cheese, and a classic Caesar dressing. A timeless salad that never goes out of style.",
    image: "https://images.unsplash.com/photo-1546793665-c74683f339c1?w=800&h=600&fit=crop",
    cookingTime: 15,
    servings: 4,
    difficulty: "Easy",
    category: "Healthy",
    ingredients: [
      "2 heads romaine lettuce, chopped",
      "1/2 cup parmesan cheese, grated",
      "1 cup croutons",
      "2 cloves garlic, minced",
      "2 tbsp lemon juice",
      "1 tsp Dijon mustard",
      "1/2 cup olive oil",
      "2 anchovy fillets, minced",
      "1/4 cup mayonnaise",
      "Salt and pepper to taste"
    ],
    instructions: [
      "Wash and dry romaine lettuce, then chop into bite-sized pieces.",
      "Make the dressing by whisking together garlic, lemon juice, mustard, anchovies, and mayonnaise.",
      "Slowly whisk in olive oil until emulsified. Season with salt and pepper.",
      "Toss lettuce with dressing until well coated.",
      "Add croutons and half of the parmesan cheese, toss gently.",
      "Divide among plates and top with remaining parmesan cheese."
    ],
    nutrition: {
      calories: 280,
      protein: 8,
      carbs: 12,
      fat: 24
    }
  },
  6: {
    id: 6,
    name: "Beef Wellington",
    description: "Tender beef fillet wrapped in puff pastry with mushroom duxelles. An elegant and impressive dish perfect for special occasions.",
    image: "https://images.unsplash.com/photo-1546833999-b9f581a1996d?w=800&h=600&fit=crop",
    cookingTime: 120,
    servings: 6,
    difficulty: "Hard",
    category: "American",
    ingredients: [
      "2 lb beef tenderloin",
      "1 lb puff pastry",
      "1 lb mixed mushrooms, finely chopped",
      "2 shallots, minced",
      "3 cloves garlic, minced",
      "2 tbsp fresh thyme",
      "1/2 cup dry white wine",
      "2 tbsp Dijon mustard",
      "8 slices prosciutto",
      "2 egg yolks",
      "2 tbsp olive oil",
      "Salt and pepper to taste"
    ],
    instructions: [
      "Season beef tenderloin with salt and pepper. Sear in olive oil on all sides until golden brown. Let cool.",
      "Brush beef with Dijon mustard and wrap with prosciutto slices.",
      "Sauté mushrooms, shallots, and garlic until all liquid evaporates. Add thyme and wine, cook until dry.",
      "Roll out puff pastry and place mushroom mixture in center. Place beef on top and wrap tightly.",
      "Brush with egg yolk and bake at 400°F (200°C) for 25-30 minutes until golden brown.",
      "Let rest for 10 minutes before slicing and serving."
    ],
    nutrition: {
      calories: 680,
      protein: 45,
      carbs: 28,
      fat: 42
    }
  },
  7: {
    id: 7,
    name: "Pad Thai",
    description: "Stir-fried rice noodles with shrimp, tofu, and tamarind sauce. A classic Thai street food dish that's both sweet and savory.",
    image: "https://images.unsplash.com/photo-1565557623262-b51c2513a641?w=800&h=600&fit=crop",
    cookingTime: 30,
    servings: 4,
    difficulty: "Medium",
    category: "Asian",
    ingredients: [
      "8 oz rice noodles",
      "1/2 lb shrimp, peeled and deveined",
      "8 oz firm tofu, cubed",
      "2 eggs, beaten",
      "1/4 cup tamarind paste",
      "3 tbsp fish sauce",
      "2 tbsp brown sugar",
      "2 tbsp vegetable oil",
      "3 cloves garlic, minced",
      "1 shallot, sliced",
      "2 cups bean sprouts",
      "4 green onions, chopped",
      "1/4 cup chopped peanuts",
      "Lime wedges for serving"
    ],
    instructions: [
      "Soak rice noodles in warm water for 20 minutes until soft but not mushy.",
      "Mix tamarind paste, fish sauce, and brown sugar to make the sauce.",
      "Heat oil in a wok or large skillet. Add garlic and shallot, stir-fry for 1 minute.",
      "Add shrimp and tofu, cook until shrimp is pink and tofu is golden.",
      "Push ingredients to one side, add beaten eggs and scramble.",
      "Add noodles and sauce, toss everything together for 2-3 minutes.",
      "Add bean sprouts and green onions, toss for 1 minute.",
      "Serve with chopped peanuts and lime wedges."
    ],
    nutrition: {
      calories: 450,
      protein: 28,
      carbs: 55,
      fat: 14
    }
  },
  8: {
    id: 8,
    name: "Margherita Pizza",
    description: "Classic Italian pizza with tomato sauce, mozzarella, and fresh basil. Simple ingredients that create an unforgettable flavor combination.",
    image: "https://images.unsplash.com/photo-1565299624946-b28f40a0ca4b?w=800&h=600&fit=crop",
    cookingTime: 35,
    servings: 4,
    difficulty: "Medium",
    category: "Italian",
    ingredients: [
      "1 lb pizza dough",
      "1/2 cup tomato sauce",
      "8 oz fresh mozzarella, sliced",
      "1/4 cup fresh basil leaves",
      "2 tbsp olive oil",
      "2 cloves garlic, minced",
      "1/4 cup parmesan cheese, grated",
      "Salt and pepper to taste",
      "Cornmeal for dusting"
    ],
    instructions: [
      "Preheat oven to 500°F (260°C) with a pizza stone if available.",
      "Roll out pizza dough on a floured surface to desired thickness.",
      "Transfer to a cornmeal-dusted pizza pan or stone.",
      "Brush dough with olive oil and minced garlic.",
      "Spread tomato sauce evenly over the dough.",
      "Arrange mozzarella slices on top of the sauce.",
      "Bake for 12-15 minutes until crust is golden and cheese is bubbly.",
      "Remove from oven and top with fresh basil leaves and parmesan cheese.",
      "Let cool for 2-3 minutes before slicing and serving."
    ],
    nutrition: {
      calories: 380,
      protein: 18,
      carbs: 45,
      fat: 16
    }
  }
}

const loadRecipe = () => {
  const recipeId = parseInt(route.params.id)
  loading.value = true
  
  // Simulate API call
  setTimeout(() => {
    recipe.value = recipeData[recipeId] || null
    loading.value = false
  }, 500)
}

const printRecipe = () => {
  window.print()
}

const shareRecipe = async () => {
  if (navigator.share) {
    try {
      await navigator.share({
        title: recipe.value.name,
        text: recipe.value.description,
        url: window.location.href
      })
    } catch (err) {
      console.log('Error sharing:', err)
    }
  } else {
    // Fallback: copy to clipboard
    navigator.clipboard.writeText(window.location.href)
    alert('Recipe link copied to clipboard!')
  }
}

onMounted(() => {
  loadRecipe()
})

// Watch for route changes
watch(() => route.params.id, () => {
  loadRecipe()
})
</script>

<style scoped>
.recipe-detail-page {
  min-height: 100vh;
  background: #f8f9fa;
}

.loading, .not-found {
  text-align: center;
  padding: 4rem 2rem;
  color: #666;
}

.not-found h1 {
  color: #333;
  margin-bottom: 1rem;
}

.back-button {
  display: inline-block;
  padding: 0.75rem 1.5rem;
  background: #667eea;
  color: white;
  text-decoration: none;
  border-radius: 8px;
  margin-top: 1rem;
  transition: background 0.3s;
}

.back-button:hover {
  background: #5a6fd8;
}

.recipe-content {
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem;
}

.recipe-header {
  background: white;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  margin-bottom: 2rem;
}

.recipe-image-container {
  width: 100%;
  height: 400px;
  overflow: hidden;
}

.recipe-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.recipe-info {
  padding: 2rem;
}

.recipe-title {
  font-size: 2.5rem;
  color: #333;
  margin-bottom: 1rem;
}

.recipe-description {
  font-size: 1.2rem;
  color: #666;
  line-height: 1.6;
  margin-bottom: 2rem;
}

.recipe-meta {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1rem;
}

.meta-item {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 1rem;
  background: #f8f9fa;
  border-radius: 8px;
}

.meta-icon {
  font-size: 1.5rem;
}

.meta-label {
  font-weight: 600;
  color: #333;
}

.meta-value {
  color: #666;
  margin-left: auto;
}

.recipe-body {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2rem;
  margin-bottom: 2rem;
}

.ingredients-section, .instructions-section {
  background: white;
  padding: 2rem;
  border-radius: 12px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.ingredients-section h2, .instructions-section h2 {
  color: #333;
  margin-bottom: 1.5rem;
  font-size: 1.8rem;
}

.ingredients-list {
  list-style: none;
  padding: 0;
}

.ingredient-item {
  padding: 0.75rem 0;
  border-bottom: 1px solid #eee;
  color: #555;
  line-height: 1.5;
}

.ingredient-item:last-child {
  border-bottom: none;
}

.instructions-list {
  counter-reset: step-counter;
}

.instruction-item {
  counter-increment: step-counter;
  padding: 1rem 0;
  border-bottom: 1px solid #eee;
  color: #555;
  line-height: 1.6;
  position: relative;
  padding-left: 3rem;
}

.instruction-item:last-child {
  border-bottom: none;
}

.instruction-item::before {
  content: counter(step-counter);
  position: absolute;
  left: 0;
  top: 1rem;
  background: #667eea;
  color: white;
  width: 2rem;
  height: 2rem;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  font-size: 0.9rem;
}

.nutrition-section {
  background: white;
  padding: 2rem;
  border-radius: 12px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  margin-bottom: 2rem;
}

.nutrition-section h2 {
  color: #333;
  margin-bottom: 1.5rem;
  font-size: 1.8rem;
}

.nutrition-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  gap: 1rem;
}

.nutrition-item {
  text-align: center;
  padding: 1rem;
  background: #f8f9fa;
  border-radius: 8px;
}

.nutrition-label {
  display: block;
  font-weight: 600;
  color: #333;
  margin-bottom: 0.5rem;
}

.nutrition-value {
  font-size: 1.5rem;
  color: #667eea;
  font-weight: bold;
}

.action-buttons {
  display: flex;
  gap: 1rem;
  justify-content: center;
  flex-wrap: wrap;
}

.action-button {
  padding: 1rem 2rem;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  cursor: pointer;
  transition: all 0.3s;
  text-decoration: none;
  display: inline-block;
  text-align: center;
}

.print-button {
  background: #28a745;
  color: white;
}

.print-button:hover {
  background: #218838;
}

.share-button {
  background: #17a2b8;
  color: white;
}

.share-button:hover {
  background: #138496;
}

@media (max-width: 768px) {
  .recipe-body {
    grid-template-columns: 1fr;
  }
  
  .recipe-meta {
    grid-template-columns: 1fr;
  }
  
  .nutrition-grid {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .action-buttons {
    flex-direction: column;
    align-items: center;
  }
  
  .action-button {
    width: 100%;
    max-width: 300px;
  }
}

@media print {
  .action-buttons {
    display: none;
  }
  
  .recipe-detail-page {
    background: white;
  }
  
  .recipe-header, .ingredients-section, .instructions-section, .nutrition-section {
    box-shadow: none;
    border: 1px solid #ddd;
  }
}
</style>
