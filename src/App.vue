<template>
  <NavBar @navigate="handleNavigate" />
  <main>
    <EmployeeManager v-if="currentView === 'employees'" :employees="employees" />
    <PayrollSection v-else-if="currentView === 'payroll'" :employees="employees" />
    <TimeOffSection v-else-if="currentView === 'timeoff'" :employees="employees" />
    <AttendanceSection v-else-if="currentView === 'attendance'" :employees="employees" />
  </main>
</template>

<script setup>
import { ref } from "vue"
import { employees } from "./data.js"
import NavBar from "./components/NavBar.vue"
import EmployeeManager from "./components/EmployeeManager.vue"
import PayrollSection from "./components/PayrollSection.vue"
import TimeOffSection from "./components/TimeOffSection.vue"
import AttendanceSection from "./components/AttendanceSection.vue"

const currentView = ref("employees")

function handleNavigate(view) {
  currentView.value = view
}
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700&family=Inter:wght@300;400;500&display=swap');

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Inter', sans-serif;
  background-color: #f5f5f5;
  color: #333;
  min-height: 100vh;
}

main {
  padding: 40px;
  width: 100%;
  background-color: #f5f5f5;
  min-height: 100vh;
}
</style>
