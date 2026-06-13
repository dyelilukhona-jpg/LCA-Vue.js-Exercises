<template>
  <div class="cart-item">
    <div class="cart-item-info">
      <h4>{{ item.title }}</h4>
      <p class="unit-price">R{{ item.price }} each</p>
    </div>
    <div class="cart-item-controls">
      <button class="qty-btn" @click="$emit('decrease', item.id)">−</button>
      <span class="qty">{{ item.quantity }}</span>
      <button class="qty-btn" @click="$emit('increase', item.id)">+</button>
    </div>
    <div class="cart-item-total">
      R{{ (item.price * item.quantity).toFixed(2) }}
    </div>
    <button class="remove-btn" @click="$emit('remove', item.id)">🗑️</button>
  </div>
</template>

<script setup>
defineProps({
  item: {
    type: Object,
    required: true,
  },
});

defineEmits(["increase", "decrease", "remove"]);
</script>

<style scoped>
.cart-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 14px 0;
  border-bottom: 1px solid #2a2a2a;
  gap: 10px;
}

.cart-item-info h4 {
  font-size: 0.95rem;
  color: white;
  margin-bottom: 4px;
}

.unit-price {
  font-size: 0.8rem;
  color: #aaa;
}

.cart-item-controls {
  display: flex;
  align-items: center;
  gap: 8px;
}

.qty-btn {
  width: 28px;
  height: 28px;
  border: 1px solid #333;
  background-color: #1a1a1a;
  color: white;
  border-radius: 6px;
  cursor: pointer;
  font-size: 1rem;
}

.qty-btn:hover {
  background-color: #e67e22;
  border-color: #e67e22;
}

.qty {
  min-width: 24px;
  text-align: center;
  color: white;
}

.cart-item-total {
  font-weight: bold;
  color: #e67e22;
  min-width: 70px;
  text-align: right;
}

.remove-btn {
  background: none;
  border: none;
  cursor: pointer;
  font-size: 1rem;
}
</style>
