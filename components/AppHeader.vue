<template>
  <header class="app-header">
    <div class="container">
      <div class="header-content">
        <NuxtLink to="/" class="logo">
          <span class="logo-icon">🍳</span>
          <span class="logo-text">RecipeFinder</span>
        </NuxtLink>
        
        <nav class="nav">
          <NuxtLink to="/" class="nav-link" :class="{ active: $route.path === '/' }">
            Home
          </NuxtLink>
          <NuxtLink to="/search" class="nav-link" :class="{ active: $route.path === '/search' }">
            Search
          </NuxtLink>
        </nav>
        
        <div class="search-bar">
          <input 
            v-model="searchQuery" 
            type="text" 
            placeholder="Quick search..." 
            class="search-input"
            @keyup.enter="performSearch"
          />
          <button @click="performSearch" class="search-button">
            🔍
          </button>
        </div>
      </div>
    </div>
  </header>
</template>

<script setup>
const router = useRouter()
const searchQuery = ref('')

const performSearch = () => {
  if (searchQuery.value.trim()) {
    router.push(`/search?q=${encodeURIComponent(searchQuery.value)}`)
    searchQuery.value = ''
  }
}
</script>

<style scoped>
.app-header {
  background: white;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  position: sticky;
  top: 0;
  z-index: 100;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 2rem;
}

.header-content {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1rem 0;
  gap: 2rem;
}

.logo {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  text-decoration: none;
  color: #333;
  font-size: 1.5rem;
  font-weight: bold;
  transition: color 0.3s;
}

.logo:hover {
  color: #667eea;
}

.logo-icon {
  font-size: 2rem;
}

.nav {
  display: flex;
  gap: 2rem;
}

.nav-link {
  text-decoration: none;
  color: #666;
  font-weight: 500;
  padding: 0.5rem 1rem;
  border-radius: 6px;
  transition: all 0.3s;
}

.nav-link:hover {
  color: #667eea;
  background: #f8f9fa;
}

.nav-link.active {
  color: #667eea;
  background: #f0f2ff;
}

.search-bar {
  display: flex;
  align-items: center;
  background: #f8f9fa;
  border-radius: 25px;
  padding: 0.5rem;
  min-width: 250px;
}

.search-input {
  flex: 1;
  border: none;
  background: transparent;
  padding: 0.5rem 1rem;
  outline: none;
  font-size: 0.9rem;
}

.search-button {
  background: #667eea;
  border: none;
  border-radius: 50%;
  width: 35px;
  height: 35px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: background 0.3s;
}

.search-button:hover {
  background: #5a6fd8;
}

@media (max-width: 768px) {
  .header-content {
    flex-direction: column;
    gap: 1rem;
  }
  
  .nav {
    gap: 1rem;
  }
  
  .search-bar {
    min-width: 200px;
  }
}

@media (max-width: 480px) {
  .container {
    padding: 0 1rem;
  }
  
  .header-content {
    flex-direction: column;
    align-items: stretch;
  }
  
  .nav {
    justify-content: center;
  }
  
  .search-bar {
    min-width: auto;
    width: 100%;
  }
}
</style>
