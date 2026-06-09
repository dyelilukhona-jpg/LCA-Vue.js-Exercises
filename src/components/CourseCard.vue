<template>
  <div class="card">
    <div class="card-body">
      <h3 class="card-title">{{ course.title }}</h3>
      <p class="chef">{{ course.chef }}</p>
      <p class="level">{{ course.level }}</p>
      <p class="price">R{{ course.price }}</p>
      <span v-if="course.soldOut" class="sold-out-badge">Sold Out</span>
      <span v-else class="available-badge">Available</span>
      <br>
      <button 
        v-if="!course.soldOut" 
        @click="$emit('save', course)"
        class="save-btn">
        Save to Wishlist
      </button>
    </div>
  </div>
</template>

<script setup>
defineProps({
  course: {
    type: Object,
    required: true
  }
})

defineEmits(['save'])
</script>

<style scoped>
.card {
  border: 1px solid #ddd;
  border-radius: 12px;
  padding: 20px;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
  background-color: white;
}

.card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 20px rgba(0,0,0,0.1);
}

.card-title {
  font-size: 1.2rem;
  font-weight: bold;
  color: #2c3e50;
}

.chef, .level, .price {
  margin: 5px 0;
  color: #555;
}

.sold-out-badge {
  background-color: #e74c3c;
  color: white;
  padding: 4px 10px;
  border-radius: 20px;
  font-size: 0.8rem;
}

.available-badge {
  background-color: #2ecc71;
  color: white;
  padding: 4px 10px;
  border-radius: 20px;
  font-size: 0.8rem;
}

.save-btn {
  margin-top: 10px;
  background-color: #e67e22;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 8px;
  cursor: pointer;
  width: 100%;
}

.save-btn:hover {
  background-color: #d35400;
}
</style>