<template>
  <div
    class="card"
    :class="[{ featured: ticket.featured }, ticket.tier.toLowerCase()]"
  >
    <div class="card-body">
      <div class="tier-badge">{{ ticket.tier }}</div>
      <h3 class="card-title">{{ ticket.name }}</h3>
      <p class="price">R{{ ticket.price }}</p>
      <p class="description">{{ ticket.description }}</p>
      <ul class="benefits">
        <li v-for="benefit in ticket.benefits" :key="benefit">
          ✅ {{ benefit }}
        </li>
      </ul>
      <button class="fav-btn" @click="$emit('favourite', ticket)">
        {{ ticket.favourited ? "❤️ Favourited" : "🤍 Add to Favourites" }}
      </button>
    </div>
  </div>
</template>

<script setup>
defineProps({
  ticket: {
    type: Object,
    required: true,
  },
});

defineEmits(["favourite"]);
</script>

<style scoped>
.card {
  border: 1px solid #ddd;
  border-radius: 12px;
  padding: 24px;
  background-color: white;
  transition:
    transform 0.2s ease,
    box-shadow 0.2s ease;
}

.card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.1);
}

.card.featured {
  border: 3px solid #f39c12;
  background-color: #fffbf0;
  position: relative;
}

.tier-badge {
  display: inline-block;
  padding: 4px 12px;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: bold;
  background-color: #2c3e50;
  color: white;
  margin-bottom: 10px;
}

.card.featured .tier-badge {
  background-color: #f39c12;
}

.card-title {
  font-size: 1.3rem;
  font-weight: bold;
  color: #2c3e50;
  margin-bottom: 8px;
}

.price {
  font-size: 1.8rem;
  font-weight: bold;
  color: #e67e22;
  margin-bottom: 8px;
}

.description {
  color: #666;
  margin-bottom: 12px;
  font-size: 0.95rem;
}

.benefits {
  list-style: none;
  padding: 0;
  margin-bottom: 16px;
}

.benefits li {
  padding: 4px 0;
  color: #444;
  font-size: 0.9rem;
}

.fav-btn {
  width: 100%;
  padding: 10px;
  border: none;
  border-radius: 8px;
  background-color: #2c3e50;
  color: white;
  cursor: pointer;
  font-size: 0.95rem;
  transition: background-color 0.2s ease;
}

.fav-btn:hover {
  background-color: #e67e22;
}
</style>
