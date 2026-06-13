<template>
  <header>
    <div class="header-content">
      <h1>🍳 Cooking Masterclass</h1>
      <p class="tagline">Checkout Prototype</p>
    </div>
  </header>

  <main>
    <div class="container layout">
      <!-- Catalogue -->
      <section class="catalogue">
        <h2 class="section-title">Available Courses</h2>
        <div class="courses-grid">
          <CourseCard
            v-for="course in courses"
            :key="course.id"
            :course="course"
            @add-to-cart="addToCart"
          />
        </div>
      </section>

      <!-- Cart -->
      <aside class="cart-panel">
        <h2 class="section-title">Your Cart</h2>

        <div v-if="cart.length > 0">
          <CartItem
            v-for="item in cart"
            :key="item.id"
            :item="item"
            @increase="increaseQty"
            @decrease="decreaseQty"
            @remove="removeFromCart"
          />

          <div class="summary">
            <div class="summary-row">
              <span>Subtotal</span>
              <span>R{{ subtotal.toFixed(2) }}</span>
            </div>
            <div class="summary-row">
              <span>Tax (15%)</span>
              <span>R{{ tax.toFixed(2) }}</span>
            </div>
            <div class="summary-row total">
              <span>Total</span>
              <span>R{{ grandTotal.toFixed(2) }}</span>
            </div>
          </div>

          <button class="clear-btn" @click="clearCart">Clear Cart</button>
        </div>

        <p v-else class="empty-cart">
          Your cart is empty. Add a course to get started!
        </p>
      </aside>
    </div>
  </main>
</template>

<script setup>
import { ref, computed, watch } from "vue";
import CourseCard from "./components/CourseCard.vue";
import CartItem from "./components/CartItem.vue";

const courses = ref([
  {
    id: 1,
    title: "Italian Pasta Masterclass",
    chef: "Chef Marco Rossi",
    level: "Beginner",
    price: 499,
    soldOut: false,
  },
  {
    id: 2,
    title: "French Pastry Secrets",
    chef: "Chef Claire Dubois",
    level: "Intermediate",
    price: 750,
    soldOut: false,
  },
  {
    id: 3,
    title: "Japanese Sushi Workshop",
    chef: "Chef Hiro Tanaka",
    level: "Advanced",
    price: 899,
    soldOut: true,
  },
  {
    id: 4,
    title: "Cape Malay Cooking",
    chef: "Chef Fatima Adams",
    level: "Beginner",
    price: 350,
    soldOut: false,
  },
  {
    id: 5,
    title: "BBQ and Braai Techniques",
    chef: "Chef Johan van der Berg",
    level: "Intermediate",
    price: 550,
    soldOut: false,
  },
  {
    id: 6,
    title: "Vegan Baking Essentials",
    chef: "Chef Priya Naidoo",
    level: "Beginner",
    price: 420,
    soldOut: true,
  },
]);

// Load cart from localStorage if available
const savedCart = localStorage.getItem("cookingCart");
const cart = ref(savedCart ? JSON.parse(savedCart) : []);

// Save cart to localStorage whenever it changes
watch(
  cart,
  (newCart) => {
    localStorage.setItem("cookingCart", JSON.stringify(newCart));
  },
  { deep: true },
);

function addToCart(course) {
  const existing = cart.value.find((item) => item.id === course.id);
  if (existing) {
    existing.quantity++;
  } else {
    cart.value.push({
      id: course.id,
      title: course.title,
      price: course.price,
      quantity: 1,
    });
  }
}

function increaseQty(id) {
  const item = cart.value.find((i) => i.id === id);
  if (item) item.quantity++;
}

function decreaseQty(id) {
  const item = cart.value.find((i) => i.id === id);
  if (item) {
    if (item.quantity > 1) {
      item.quantity--;
    } else {
      removeFromCart(id);
    }
  }
}

function removeFromCart(id) {
  cart.value = cart.value.filter((i) => i.id !== id);
}

function clearCart() {
  cart.value = [];
}

const subtotal = computed(() => {
  return cart.value.reduce((sum, item) => sum + item.price * item.quantity, 0);
});

const tax = computed(() => subtotal.value * 0.15);

const grandTotal = computed(() => subtotal.value + tax.value);
</script>

<style>
@import url("https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700&family=Inter:wght@300;400;500&display=swap");

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: "Inter", sans-serif;
  background-color: #0a0a0a;
  color: white;
}

header {
  background: linear-gradient(135deg, #0a0a0a, #1a1a1a);
  color: white;
  padding: 60px 20px;
  text-align: center;
  border-bottom: 1px solid #333;
}

header h1 {
  font-family: "Playfair Display", serif;
  font-size: 3rem;
  margin-bottom: 12px;
  letter-spacing: 2px;
}

.tagline {
  font-size: 1.1rem;
  color: #aaa;
  font-weight: 300;
}

main {
  padding: 50px 20px;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
}

.layout {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 40px;
}

@media (max-width: 800px) {
  .layout {
    grid-template-columns: 1fr;
  }
}

.section-title {
  font-family: "Playfair Display", serif;
  font-size: 1.6rem;
  color: white;
  margin-bottom: 24px;
}

.courses-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
  gap: 20px;
}

.cart-panel {
  background-color: #111;
  border: 1px solid #222;
  border-radius: 16px;
  padding: 24px;
  align-self: start;
  position: sticky;
  top: 20px;
}

.summary {
  margin-top: 20px;
  padding-top: 16px;
  border-top: 1px solid #2a2a2a;
}

.summary-row {
  display: flex;
  justify-content: space-between;
  margin-bottom: 8px;
  color: #ccc;
  font-size: 0.95rem;
}

.summary-row.total {
  font-size: 1.2rem;
  font-weight: bold;
  color: #e67e22;
  border-top: 1px solid #2a2a2a;
  padding-top: 10px;
  margin-top: 10px;
}

.clear-btn {
  width: 100%;
  margin-top: 16px;
  padding: 12px;
  border: none;
  border-radius: 8px;
  background-color: rgba(231, 76, 60, 0.15);
  color: #e74c3c;
  cursor: pointer;
  font-size: 0.95rem;
  font-family: "Inter", sans-serif;
  transition: background-color 0.2s ease;
}

.clear-btn:hover {
  background-color: #e74c3c;
  color: white;
}

.empty-cart {
  color: #aaa;
  text-align: center;
  padding: 20px 0;
}
</style>
