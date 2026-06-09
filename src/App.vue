<template>
  <header>
    <div class="header-content">
      <h1>Cooking Masterclass</h1>
      <p class="tagline">Learn from the best chefs in the world</p>
      <div class="wishlist-counter">
         Wishlist: {{ wishlistCount }} course(s) saved
      </div>
    </div>
  </header>

  <main>
    <div class="container">
      <h2 class="section-title">Available Courses</h2>
      <div class="courses-grid">
        <CourseCard
          v-for="course in courses"
          :key="course.id"
          :course="course"
          @save="addToWishlist"
        />
      </div>
    </div>
  </main>
</template>

<script setup>
import { ref } from 'vue'
import CourseCard from './components/CourseCard.vue'

const wishlistCount = ref(0)

const courses = ref([
  { id: 1, title: "Italian Pasta Masterclass", chef: "Chef Marco Rossi", level: "Beginner", price: 499, soldOut: false },
  { id: 2, title: "French Pastry Secrets", chef: "Chef Claire Dubois", level: "Intermediate", price: 750, soldOut: false },
  { id: 3, title: "Japanese Sushi Workshop", chef: "Chef Hiro Tanaka", level: "Advanced", price: 899, soldOut: true },
  { id: 4, title: "Cape Malay Cooking", chef: "Chef Fatima Adams", level: "Beginner", price: 350, soldOut: false },
  { id: 5, title: "BBQ and Braai Techniques", chef: "Chef Johan van der Berg", level: "Intermediate", price: 550, soldOut: false },
  { id: 6, title: "Vegan Baking Essentials", chef: "Chef Priya Naidoo", level: "Beginner", price: 420, soldOut: true },
])

function addToWishlist(course) {
  wishlistCount.value++
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', sans-serif;
  background-color: #f9f4ef;
}

header {
  background: linear-gradient(135deg, #e67e22, #d35400);
  color: white;
  padding: 40px 20px;
  text-align: center;
}

header h1 {
  font-size: 2.5rem;
  margin-bottom: 8px;
}

.tagline {
  font-size: 1.1rem;
  opacity: 0.9;
  margin-bottom: 15px;
}

.wishlist-counter {
  display: inline-block;
  background-color: white;
  color: #e67e22;
  padding: 8px 20px;
  border-radius: 20px;
  font-weight: bold;
}

main {
  padding: 40px 20px;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
}

.section-title {
  font-size: 1.8rem;
  color: #2c3e50;
  margin-bottom: 30px;
  text-align: center;
}

.courses-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 24px;
}
</style>
