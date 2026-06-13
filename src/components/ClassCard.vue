<template>
  <div class="card">
    <div class="card-body">
      <h3 class="card-title">{{ session.name }}</h3>
      <p class="coach">🧑‍🏫 Coach: {{ session.coach }}</p>
      <p class="datetime">📅 {{ session.date }} | ⏰ {{ session.time }}</p>
      <p class="capacity">👥 Capacity: {{ session.capacity }}</p>
      <button class="delete-btn" @click="$emit('delete', session.id)">
        🗑️ Delete
      </button>
    </div>
  </div>
</template>

<script setup>
defineProps({
  session: {
    type: Object,
    required: true,
  },
});

defineEmits(["delete"]);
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
  transform: translateY(-4px);
  box-shadow: 0 10px 24px rgba(0, 0, 0, 0.4);
}

.card-title {
  font-family: "Playfair Display", serif;
  font-size: 1.3rem;
  color: white;
  margin-bottom: 10px;
}

.coach,
.datetime,
.capacity {
  color: #aaa;
  font-size: 0.9rem;
  margin-bottom: 6px;
}

.delete-btn {
  margin-top: 12px;
  width: 100%;
  padding: 10px;
  border: none;
  border-radius: 8px;
  background-color: rgba(231, 76, 60, 0.15);
  color: #e74c3c;
  cursor: pointer;
  font-size: 0.9rem;
  font-family: "Inter", sans-serif;
  transition: background-color 0.2s ease;
}

.delete-btn:hover {
  background-color: #e74c3c;
  color: white;
}
</style>
