<template>
  <div class="card" :class="{ unavailable: !property.available }">
    <div class="card-image">
      <img :src="property.image" :alt="property.title" />
      <span v-if="!property.available" class="not-available-badge"
        >Not Available</span
      >
      <span class="type-badge">{{ property.type }}</span>
    </div>
    <div class="card-body">
      <h3 class="card-title">{{ property.title }}</h3>
      <p class="location">📍 {{ property.location }}</p>
      <p class="price">R{{ property.price.toLocaleString() }} / night</p>
      <div class="card-footer">
        <span class="bedrooms">🛏️ {{ property.bedrooms }} Bedrooms</span>
        <button class="bookmark-btn" @click="$emit('bookmark', property)">
          {{ property.bookmarked ? "🔖 Saved" : "🤍 Save" }}
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  property: {
    type: Object,
    required: true,
  },
});

defineEmits(["bookmark"]);
</script>

<style scoped>
.card {
  border-radius: 16px;
  overflow: hidden;
  background-color: #1a1a1a;
  border: 1px solid #2a2a2a;
  transition:
    transform 0.2s ease,
    box-shadow 0.2s ease;
}

.card:hover {
  transform: translateY(-6px);
  box-shadow: 0 12px 30px rgba(0, 0, 0, 0.4);
}

.card.unavailable {
  opacity: 0.6;
}

.card-image {
  position: relative;
  width: 100%;
  height: 200px;
  overflow: hidden;
}

.card-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.not-available-badge {
  position: absolute;
  top: 12px;
  left: 12px;
  background-color: #e74c3c;
  color: white;
  padding: 4px 12px;
  border-radius: 20px;
  font-size: 0.75rem;
  font-weight: bold;
}

.type-badge {
  position: absolute;
  top: 12px;
  right: 12px;
  background-color: rgba(0, 0, 0, 0.7);
  color: white;
  padding: 4px 12px;
  border-radius: 20px;
  font-size: 0.75rem;
}

.card-body {
  padding: 16px;
}

.card-title {
  font-family: "Playfair Display", serif;
  font-size: 1.1rem;
  color: white;
  margin-bottom: 6px;
}

.location {
  color: #aaa;
  font-size: 0.85rem;
  margin-bottom: 8px;
}

.price {
  color: #e67e22;
  font-size: 1.2rem;
  font-weight: bold;
  margin-bottom: 12px;
}

.card-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.bedrooms {
  color: #aaa;
  font-size: 0.85rem;
}

.bookmark-btn {
  background-color: rgba(255, 255, 255, 0.1);
  color: white;
  border: none;
  padding: 6px 14px;
  border-radius: 8px;
  cursor: pointer;
  font-size: 0.85rem;
  transition: background-color 0.2s ease;
}

.bookmark-btn:hover {
  background-color: rgba(255, 255, 255, 0.2);
}
</style>
