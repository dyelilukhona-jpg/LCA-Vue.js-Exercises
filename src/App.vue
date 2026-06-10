<template>
  <header>
    <div class="header-content">
      <h1>🍽️ Cape Town Food Fest</h1>
      <p class="tagline">
        A weekend of food, fun, and community in the heart of Cape Town
      </p>
      <p class="event-date">
        📅 14 - 16 August 2026 | Green Point Park, Cape Town
      </p>
    </div>
  </header>

  <main>
    <div class="container">
      <h2 class="section-title">Choose Your Ticket</h2>
      <div class="tickets-grid">
        <TicketCard
          v-for="ticket in tickets"
          :key="ticket.id"
          :ticket="ticket"
          @favourite="toggleFavourite"
        />
      </div>
    </div>
  </main>
</template>

<script setup>
import { ref } from "vue";
import TicketCard from "./components/TicketCard.vue";

const tickets = ref([
  {
    id: 1,
    tier: "Bronze",
    name: "Bronze Pass",
    price: 250,
    description:
      "Perfect for first-time attendees looking to explore the festival.",
    benefits: ["General entry", "Access to food stalls", "Live music access"],
    featured: false,
    favourited: false,
  },
  {
    id: 2,
    tier: "Silver",
    name: "Silver Pass",
    price: 500,
    description: "The most popular choice for food lovers who want more.",
    benefits: [
      "General entry",
      "Access to food stalls",
      "Live music access",
      "Chef demo access",
      "One complimentary drink",
    ],
    featured: true,
    favourited: false,
  },
  {
    id: 3,
    tier: "Gold",
    name: "Gold Pass",
    price: 950,
    description: "The ultimate Food Fest experience with exclusive VIP perks.",
    benefits: [
      "VIP entry",
      "Access to all areas",
      "Meet and greet with chefs",
      "Three complimentary drinks",
      "Exclusive VIP lounge",
      "Goodie bag",
    ],
    featured: false,
    favourited: false,
  },
]);

function toggleFavourite(ticket) {
  const found = tickets.value.find((t) => t.id === ticket.id);
  if (found) {
    found.favourited = !found.favourited;
  }
}
</script>

<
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
  font-family: 'Playfair Display', serif;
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

.event-date {
  font-size: 1rem;
  color: #e67e22;
  font-weight: 500;
}

main {
  padding: 60px 20px;
}

.container {
  max-width: 1100px;
  margin: 0 auto;
}

.section-title {
  font-family: "Playfair Display", serif;
  font-size: 2.2rem;
  color: white;
  text-align: center;
  margin-bottom: 50px;
  letter-spacing: 1px;
}

.tickets-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 28px;
}
</style>
