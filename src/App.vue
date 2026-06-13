<template>
  <header>
    <div class="header-content">
      <h1>💪 FlexZone Fitness</h1>
      <p class="tagline">Class Schedule Manager</p>
      <p class="session-count">{{ sessions.length }} session(s) scheduled</p>
    </div>
  </header>

  <section class="form-section">
    <div class="container">
      <h2 class="section-title">Add a Class</h2>
      <div class="form-grid">
        <input
          v-model="form.name"
          type="text"
          placeholder="Class Name (e.g. Yoga)"
          class="input"
        />
        <input
          v-model="form.coach"
          type="text"
          placeholder="Coach Name"
          class="input"
        />
        <input v-model="form.date" type="date" class="input" />
        <input v-model="form.time" type="time" class="input" />
        <input
          v-model="form.capacity"
          type="number"
          placeholder="Capacity"
          class="input"
          min="1"
        />
        <button class="add-btn" @click="addSession">Add Class</button>
      </div>
      <p v-if="errorMessage" class="error-message">{{ errorMessage }}</p>
    </div>
  </section>

  <main>
    <div class="container">
      <h2 class="section-title">Scheduled Classes</h2>
      <div v-if="sessions.length > 0" class="sessions-grid">
        <ClassCard
          v-for="session in sessions"
          :key="session.id"
          :session="session"
          @delete="deleteSession"
        />
      </div>
      <p v-else class="empty-state">
        No sessions scheduled yet. Add your first class above!
      </p>
    </div>
  </main>
</template>

<script setup>
import { ref } from "vue";
import ClassCard from "./components/ClassCard.vue";

const sessions = ref([
  {
    id: 1,
    name: "Morning Yoga",
    coach: "Lindiwe Mokoena",
    date: "2026-06-15",
    time: "07:00",
    capacity: 20,
  },
  {
    id: 2,
    name: "Spin Class",
    coach: "Marco van Wyk",
    date: "2026-06-15",
    time: "17:30",
    capacity: 15,
  },
]);

const form = ref({
  name: "",
  coach: "",
  date: "",
  time: "",
  capacity: "",
});

const errorMessage = ref("");

function addSession() {
  if (
    !form.value.name ||
    !form.value.coach ||
    !form.value.date ||
    !form.value.time ||
    !form.value.capacity
  ) {
    errorMessage.value = "Please fill in all fields before adding a class.";
    return;
  }

  if (form.value.capacity <= 0) {
    errorMessage.value = "Capacity must be a positive number.";
    return;
  }

  errorMessage.value = "";

  sessions.value.push({
    id: Date.now(),
    name: form.value.name,
    coach: form.value.coach,
    date: form.value.date,
    time: form.value.time,
    capacity: form.value.capacity,
  });

  form.value = {
    name: "",
    coach: "",
    date: "",
    time: "",
    capacity: "",
  };
}

function deleteSession(id) {
  sessions.value = sessions.value.filter((session) => session.id !== id);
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

.session-count {
  color: #e67e22;
  font-weight: 500;
}

.form-section {
  background-color: #111;
  padding: 40px 20px;
  border-bottom: 1px solid #222;
}

.container {
  max-width: 1100px;
  margin: 0 auto;
}

.section-title {
  font-family: "Playfair Display", serif;
  font-size: 1.8rem;
  color: white;
  margin-bottom: 24px;
  text-align: center;
}

.form-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 16px;
}

.input {
  padding: 12px 16px;
  border-radius: 8px;
  border: 1px solid #333;
  background-color: #1a1a1a;
  color: white;
  font-family: "Inter", sans-serif;
  font-size: 0.95rem;
}

.input:focus {
  outline: none;
  border-color: #e67e22;
}

.add-btn {
  padding: 12px 20px;
  border-radius: 8px;
  border: none;
  background-color: #e67e22;
  color: white;
  cursor: pointer;
  font-size: 0.95rem;
  font-family: "Inter", sans-serif;
  transition: background-color 0.2s ease;
}

.add-btn:hover {
  background-color: #cf6c1a;
}

.error-message {
  color: #e74c3c;
  margin-top: 16px;
  text-align: center;
}

main {
  padding: 50px 20px;
}

.sessions-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 24px;
}

.empty-state {
  text-align: center;
  color: #aaa;
  font-size: 1.1rem;
  margin-top: 40px;
}
</style>
