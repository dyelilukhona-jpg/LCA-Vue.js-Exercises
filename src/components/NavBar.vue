<template> 
   <nav class="navbar">
    <div class="navbar-brand">
      <h1>ModernTech Solutions</h1>
      <span class="subtitle">HR Management System</span>
    </div>
    <div class="navbar-links">
      <button @click="$emit('navigate', 'employees')" class="nav-btn">Employees</button>
      <button @click="$emit('navigate', 'payroll')" class="nav-btn">Payroll</button>
      <button @click="$emit('navigate', 'timeoff')" class="nav-btn">TimeOff</button>
      <button @click="$emit('navigate', 'attendance')" class="btn">Attendance</button>
    </div>
   </nav>
</template>

<script setup>
defineEmits(['navigate'])
</script>

<style scoped>
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 40px;
  background-color: #ffffff;
  border-bottom: 2px solid #e8e8e8;
  box-shadow: 0 2px 10px rgba(0,0,0,0,0.08);
}

.navbar-brand h1 {
  font-family: 'Playfair Display', serif;
  font-size: 1.5rem;
  color: #1a1a2e;
  margin-bottom: 2px;
}

.subtitle {
  font-size: 0.8rem;
  color: #888;
}

.navbar-links {
  display: flex;
  gap: 12px;
}

.nav-btn {
  padding: 10px 20px;
  border: none;
  border-radius: 8px;
  background-color: #f0f0f0;
  color: #333;
  cursor: pointer;
  font-family: 'Inter', sans-serif;
  font-size: 0.9rem;
  transition: all 0.2s ease;
}

.nav-btn:hover {
  background-color: #1a1a2e;
  color: white;
}
</style>