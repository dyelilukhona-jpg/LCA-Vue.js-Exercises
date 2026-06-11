<template>
  <header>
    <div class="header-content">
      <h1>🏡 Homes & Beyond</h1>
      <p class="tagline">Discover short-term rentals in Cape Town</p>
      <p class="property-count">
        {{ filteredProperties.length }} properties found
      </p>
    </div>
  </header>

  <section class="controls">
    <div class="container">
      <input
        v-model="searchQuery"
        type="text"
        placeholder="Search by title or location..."
        class="search-input"
      />
      <button class="sort-btn" @click="toggleSort">
        Price: {{ sortOrder === "asc" ? "Low to High ↑" : "High to Low ↓" }}
      </button>
    </div>
  </section>

  <main>
    <div class="container">
      <div class="properties-grid">
        <PropertyCard
          v-for="property in filteredProperties"
          :key="property.id"
          :property="property"
          @bookmark="toggleBookmark"
        />
      </div>
      <p v-if="filteredProperties.length === 0" class="no-results">
        No properties found matching your search.
      </p>
    </div>
  </main>
</template>

<script setup>
import { ref, computed } from "vue";
import PropertyCard from "./components/PropertyCard.vue";

const searchQuery = ref("");
const sortOrder = ref("asc");

const properties = ref([
  {
    id: 1,
    title: "Beachfront Studio in Sea Point",
    location: "Sea Point, Cape Town",
    price: 1200,
    type: "Studio",
    bedrooms: 1,
    image: 'https://images.unsplash.com/photo-1522708323590-d24dbb6b0267?w=400&h=200&fit=crop',
    available: true,
    bookmarked: false,
  },
  {
    id: 2,
    title: "Modern Apartment in Green Point",
    location: "Green Point, Cape Town",
    price: 1800,
    type: "Apartment",
    bedrooms: 2,
    image: 'https://images.unsplash.com/photo-1502672260266-1c1ef2d93688?w=400&h=200&fit=crop',
    available: true,
    bookmarked: false,
  },
  {
    id: 3,
    title: "Luxury Villa in Camps Bay",
    location: "Camps Bay, Cape Town",
    price: 5500,
    type: "Villa",
    bedrooms: 4,
    image: 'https://images.unsplash.com/photo-1613490493576-7fde63acd811?w=400&h=200&fit=crop',
    available: false,
    bookmarked: false,
  },
  {
    id: 4,
    title: "Cosy Cottage in Constantia",
    location: "Constantia, Cape Town",
    price: 950,
    type: "Cottage",
    bedrooms: 2,
    image: 'https://images.unsplash.com/photo-1518780664697-55e3ad937233?w=400&h=200&fit=crop',
    available: true,
    bookmarked: false,
  },
  {
    id: 5,
    title: "City Loft in Cape Town CBD",
    location: "Cape Town CBD",
    price: 1400,
    type: "Loft",
    bedrooms: 1,
    image: 'https://images.unsplash.com/photo-1560448204-e02f11c3d0e2?w=400&h=200&fit=crop',
    available: true,
    bookmarked: false,
  },
  {
    id: 6,
    title: "Garden Flat in Claremont",
    location: "Claremont, Cape Town",
    price: 800,
    type: "Flat",
    bedrooms: 2,
    image: 'https://images.unsplash.com/photo-1493809842364-78817add7ffb?w=400&h=200&fit=crop',
    available: false,
    bookmarked: false,
  },
  {
    id: 7,
    title: "Penthouse in De Waterkant",
    location: "De Waterkant, Cape Town",
    price: 3800,
    type: "Penthouse",
    bedrooms: 3,
    image: 'https://images.unsplash.com/photo-1512917774080-9991f1c4c750?w=400&h=200&fit=crop',
    available: true,
    bookmarked: false,
  },
  {
    id: 8,
    title: "Townhouse in Bloubergstrand",
    location: "Bloubergstrand, Cape Town",
    price: 2200,
    type: "Townhouse",
    bedrooms: 3,
    image: 'https://images.unsplash.com/photo-1523217582562-09d0def993a6?w=400&h=200&fit=crop',
    available: true,
    bookmarked: false,
  },
]);

const filteredProperties = computed(() => {
  let result = properties.value.filter((p) => {
    const query = searchQuery.value.toLowerCase();
    return (
      p.title.toLowerCase().includes(query) ||
      p.location.toLowerCase().includes(query)
    );
  });

  result.sort((a, b) => {
    return sortOrder.value === "asc" ? a.price - b.price : b.price - a.price;
  });

  return result;
});

function toggleSort() {
  sortOrder.value = sortOrder.value === "asc" ? "desc" : "asc";
}

function toggleBookmark(property) {
  const found = properties.value.find((p) => p.id === property.id);
  if (found) {
    found.bookmarked = !found.bookmarked;
  }
}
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
  padding: 80px 20px;
  text-align: center;
  border-bottom: 1px solid #333;
}

header h1 {
  font-family: "Playfair Display", serif;
  font-size: 3.5rem;
  margin-bottom: 16px;
  letter-spacing: 2px;
  color: white;
}

.tagline {
  font-size: 1.1rem;
  color: #aaa;
  margin-bottom: 8px;
  font-weight: 300;
}

.property-count {
  color: #e67e22;
  font-weight: 500;
}

.controls {
  background-color: #111;
  padding: 20px;
  border-bottom: 1px solid #222;
}

.controls .container {
  display: flex;
  gap: 16px;
  flex-wrap: wrap;
  align-items: center;
}

.search-input {
  flex: 1;
  padding: 12px 16px;
  border-radius: 8px;
  border: 1px solid #333;
  background-color: #1a1a1a;
  color: white;
  font-family: "Inter", sans-serif;
  font-size: 0.95rem;
  min-width: 200px;
}

.search-input:focus {
  outline: none;
  border-color: #e67e22;
}

.sort-btn {
  padding: 12px 20px;
  border-radius: 8px;
  border: 1px solid #e67e22;
  background-color: transparent;
  color: #e67e22;
  cursor: pointer;
  font-family: "Inter", sans-serif;
  font-size: 0.95rem;
  transition: all 0.2s ease;
}

.sort-btn:hover {
  background-color: #e67e22;
  color: white;
}

main {
  padding: 50px 20px;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
}

.properties-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 24px;
}

.no-results {
  text-align: center;
  color: #aaa;
  font-size: 1.1rem;
  margin-top: 40px;
}
</style>
