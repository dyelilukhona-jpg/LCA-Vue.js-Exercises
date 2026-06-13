<template>
  <div class="card">
    <div class="card-body">
      <h3 class="card-title">{{ course.title }}</h3>
      <p class="chef">👨‍🍳 {{ course.chef }}</p>
      <p class="level">📊 {{ course.level }}</p>
      <p class="price">R{{ course.price }}</p>
      <span v-if="course.soldOut" class="sold-out-badge">Sold Out</span>
      <span v-else class="available-badge">Available</span>
      <br />
      <button
        v-if="!course.soldOut"
        @click="$emit('add-to-cart', course)"
        class="add-btn"
      >
        Add to Cart
      </button>
    </div>
  </div>
</template>

<script setup>
defineProps({
  course: {
    type: Object,
    required: true,
  },
});

defineEmits(["add-to-cart"]);
</script>

<style scoped>
.card {
  border-radius: 16px;
  padding: 20px;
  background-color: #1a1a1a;
  border: 1px solid #2a2a2a;
  transition:
    transform 0.2s ease,
    box-shadow 0.2s ease;
}

.card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 24px rgba(0, 0, 0, 0.4);
}

.card-title {
  font-family: "Playfair Display", serif;
  font-size: 1.2rem;
  color: white;
  margin-bottom: 8px;
}

.chef,
.level {
  color: #aaa;
  font-size: 0.9rem;
  margin-bottom: 4px;
}

.price {
  font-size: 1.4rem;
  font-weight: bold;
  color: #e67e22;
  margin: 8px 0;
}

.sold-out-badge {
  background-color: #e74c3c;
  color: white;
  padding: 4px 12px;
  border-radius: 20px;
  font-size: 0.75rem;
}

.available-badge {
  background-color: #2ecc71;
  color: white;
  padding: 4px 12px;
  border-radius: 20px;
  font-size: 0.75rem;
}

.add-btn {
  margin-top: 12px;
  width: 100%;
  padding: 10px;
  border: none;
  border-radius: 8px;
  background-color: #e67e22;
  color: white;
  cursor: pointer;
  font-size: 0.9rem;
  font-family: "Inter", sans-serif;
  transition: background-color 0.2s ease;
}

.add-btn:hover {
  background-color: #cf6c1a;
}
</style>
