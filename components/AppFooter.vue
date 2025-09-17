<template>
  <footer class="app-footer">
    <div class="container">
      <div class="footer-content">
        <div class="footer-section">
          <h3>RecipeFinder</h3>
          <p>Discover amazing recipes from around the world. Find your next favorite dish with our easy-to-use search and filtering system.</p>
        </div>
        
        <div class="footer-section">
          <h4>Quick Links</h4>
          <ul>
            <li><NuxtLink to="/">Home</NuxtLink></li>
            <li><NuxtLink to="/search">Search Recipes</NuxtLink></li>
            <li><NuxtLink to="/search?category=Italian">Italian Recipes</NuxtLink></li>
            <li><NuxtLink to="/search?category=Asian">Asian Recipes</NuxtLink></li>
            <li><NuxtLink to="/search?category=Desserts">Desserts</NuxtLink></li>
          </ul>
        </div>
        
        <div class="footer-section">
          <h4>Categories</h4>
          <ul>
            <li><NuxtLink to="/search?category=Healthy">Healthy</NuxtLink></li>
            <li><NuxtLink to="/search?category=Quick">Quick Meals</NuxtLink></li>
            <li><NuxtLink to="/search?category=Mexican">Mexican</NuxtLink></li>
            <li><NuxtLink to="/search?category=Mediterranean">Mediterranean</NuxtLink></li>
            <li><NuxtLink to="/search?category=American">American</NuxtLink></li>
          </ul>
        </div>
        
        <div class="footer-section">
          <h4>Connect</h4>
          <div class="social-links">
            <a href="#" class="social-link">📘 Facebook</a>
            <a href="#" class="social-link">📷 Instagram</a>
            <a href="#" class="social-link">🐦 Twitter</a>
            <a href="#" class="social-link">📌 Pinterest</a>
          </div>
        </div>
      </div>
      
      <div class="footer-bottom">
        <p>&copy; 2024 RecipeFinder. Made with ❤️ using Nuxt.js</p>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.app-footer {
  background: #2c3e50;
  color: white;
  margin-top: auto;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 2rem;
}

.footer-content {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
  padding: 3rem 0;
}

.footer-section h3 {
  font-size: 1.5rem;
  margin-bottom: 1rem;
  color: #ecf0f1;
}

.footer-section h4 {
  font-size: 1.2rem;
  margin-bottom: 1rem;
  color: #bdc3c7;
}

.footer-section p {
  line-height: 1.6;
  color: #95a5a6;
  margin-bottom: 1rem;
}

.footer-section ul {
  list-style: none;
  padding: 0;
}

.footer-section li {
  margin-bottom: 0.5rem;
}

.footer-section a {
  color: #95a5a6;
  text-decoration: none;
  transition: color 0.3s;
}

.footer-section a:hover {
  color: #ecf0f1;
}

.social-links {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.social-link {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.5rem 0;
  transition: all 0.3s;
}

.social-link:hover {
  color: #ecf0f1;
  transform: translateX(5px);
}

.footer-bottom {
  border-top: 1px solid #34495e;
  padding: 1.5rem 0;
  text-align: center;
  color: #95a5a6;
}

@media (max-width: 768px) {
  .footer-content {
    grid-template-columns: 1fr;
    text-align: center;
  }
  
  .social-links {
    align-items: center;
  }
  
  .container {
    padding: 0 1rem;
  }
}
</style>
