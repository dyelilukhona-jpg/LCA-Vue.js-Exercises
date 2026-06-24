<script setup>
import { ref, computed } from "vue";

const props = defineProps({
  employees: {
    type: Array,
    required: true,
  },
});

const activeTab = ref("departments");

const departments = [
  "Human Resources",
  "Software Development",
  "Quality Assurance",
  "Customer Support",
  "Marketing",
  "Sales",
];

const departmentStats = computed(() => {
  return departments.map((dept) => {
    return {
      name: dept,
      count: props.employees.filter((emp) => emp.department === dept).length,
    };
  });
});

const searchQuery = ref("");
const selectedEmployee = ref(null);

const filteredEmployees = computed(() => {
  return props.employees.filter((emp) => {
    const query = searchQuery.value.toLowerCase();
    return (
      emp.name.toLowerCase().includes(query) ||
      emp.department.toLowerCase().includes(query) ||
      emp.jobTitle.toLowerCase().includes(query)
    );
  });
});
</script>

<template>
  <div class="employee-manager">
    <div class="tab-links">
      <button
        :class="{ active: activeTab === 'departments' }"
        @click="activeTab = 'departments'"
      >
        Departments
      </button>
      <button
        :class="{ active: activeTab === 'organization' }"
        @click="activeTab = 'organization'"
      >
        Organization
      </button>
      <button
        :class="{ active: activeTab === 'employees' }"
        @click="activeTab = 'employees'"
      >
        Employees
      </button>
    </div>

    <div class="tab-content">
      <div v-if="activeTab === 'departments'">
        <div class="tab-header">
          <h2>Departments</h2>
          <p>
            {{ props.employees.length }} total employees across
            {{ departments.length }} departments
          </p>
        </div>
        <table class="data-table">
          <thead>
            <tr>
              <th>Department</th>
              <th>Employee Count</th>
              <th>Status</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="dept in departmentStats" :key="dept.name">
              <td>{{ dept.name }}</td>
              <td>{{ dept.count }}</td>
              <td><span class="status-badge active">Active</span></td>
            </tr>
          </tbody>
        </table>
      </div>

      <div v-else-if="activeTab === 'organization'">
        <div class="tab-header">
          <h2>Organizational Structure</h2>
          <p>ModernTech Solutions | 2026</p>
        </div>
        <div class="org-chart">
          <div class="org-level ceo">
            <div class="org-card">
              <p class="org-title">CEO</p>
              <p class="org-name">ModernTech Solutions</p>
            </div>
          </div>
          <div class="org-departments">
            <div
              v-for="dept in departmentStats"
              :key="dept.name"
              class="org-dept-card"
            >
              <p class="org-dept-name">{{ dept.name }}</p>
              <p class="org-dept-count">{{ dept.count }} employees</p>
              <ul class="org-emp-list">
                <li
                  v-for="emp in props.employees.filter(
                    (e) => e.department === dept.name,
                  )"
                  :key="emp.id"
                >
                  {{ emp.name }} - {{ emp.jobTitle }}
                </li>
              </ul>
            </div>
          </div>
        </div>
      </div>

      <div v-else-if="activeTab === 'employees'">
        <div class="tab-header">
          <h2>Employees</h2>
          <input
            v-model="searchQuery"
            type="text"
            placeholder="Search by name, department, or job title..."
            class="search-input"
          />
        </div>

        <div v-if="!selectedEmployee">
          <table class="data-table">
            <thead>
              <tr>
                <th>Name</th>
                <th>Department</th>
                <th>Job Title</th>
                <th>Status</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="emp in filteredEmployees"
                :key="emp.id"
                @click="selectedEmployee = emp"
                class="clickable-row"
              >
                <td>{{ emp.name }}</td>
                <td>{{ emp.department }}</td>
                <td>{{ emp.jobTitle }}</td>
                <td>
                  <span class="status-badge active">{{
                    emp.employmentStatus
                  }}</span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>

        <div v-else class="employee-detail">
          <button @click="selectedEmployee = null" class="back-btn">
            Back to Employees
          </button>
          <h3>{{ selectedEmployee.name }}</h3>
          <div class="detail-grid">
            <div class="detail-item">
              <span class="detail-label">Job Title</span>
              <span>{{ selectedEmployee.jobTitle }}</span>
            </div>
            <div class="detail-item">
              <span class="detail-label">Department</span>
              <span>{{ selectedEmployee.department }}</span>
            </div>
            <div class="detail-item">
              <span class="detail-label">Email</span>
              <span>{{ selectedEmployee.email }}</span>
            </div>
            <div class="detail-item">
              <span class="detail-label">Phone</span>
              <span>{{ selectedEmployee.phone }}</span>
            </div>
            <div class="detail-item">
              <span class="detail-label">Address</span>
              <span>{{ selectedEmployee.address }}</span>
            </div>
            <div class="detail-item">
              <span class="detail-label">Date Of Birth</span>
              <span>{{ selectedEmployee.dateOfBirth }}</span>
            </div>
            <div class="detail-item">
              <span class="detail-label">Start Date</span>
              <span>{{ selectedEmployee.startDate }}</span>
            </div>
            <div class="detail-item">
              <span class="detail-label">Reporting Manager</span>
              <span>{{ selectedEmployee.reportingManager }}</span>
            </div>
            <div class="detail-item">
              <span class="detail-label">Emergency Contact</span>
              <span>{{ selectedEmployee.emergencyContact }}</span>
            </div>
            <div class="detail-item">
              <span class="detail-label">Sick Leave Balance</span>
              <span>{{ selectedEmployee.sickLeaveBalance }} days</span>
            </div>
            <div class="detail-item">
              <span class="detail-label">Available Leave</span>
              <span>{{ selectedEmployee.availableLeave }} days</span>
            </div>
            <div class="detail-item">
              <span class="detail-label">Salary</span>
              <span>{{ selectedEmployee.salary.toLocaleString() }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.employee-manager {
  background-color: #ffffff;
  border-radius: 16px;
  padding: 24px;
  box-shadow: 0 4px 20px rgba(0,0,0,0.08);
  width: 100%;
}

.tab-links {
  display: flex;
  gap: 8px;
  margin-bottom: 24px;
  border-bottom: 2px solid #f0f0f0;
  padding-bottom: 12px;
}

.tab-links button {
  padding: 10px 24px;
  border: none;
  border-radius: 8px;
  background-color: #f0f0f0;
  color: #555;
  cursor: pointer;
  font-family: "Inter", sans-serif;
  font-size: 0.9rem;
  transition: all 0.2s ease;
}

.tab-links button.active {
  background-color: #add8e6;
  color: #1a1a2e;
  font-weight: 600;
}

.tab-links button:hover {
  background-color: #add8e6;
  color: #1a1a2e;
}

.tab-header {
  margin-bottom: 20px;
}

.tab-header h2 {
  font-family: "Playfair Display", serif;
  font-size: 1.6rem;
  color: #1a1a2e;
  margin-bottom: 6px;
}

.tab-header p {
  color: #888;
  font-size: 0.9rem;
}

.search-input {
  width: 100%;
  padding: 12px 16px;
  border-radius: 8px;
  border: 1px solid #e0e0e0;
  font-family: "Inter", sans-serif;
  font-size: 0.95rem;
  margin-top: 12px;
  outline: none;
}

.search-input:focus {
  border-color: #add8e6;
}

.data-table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 16px;
}

.data-table th {
  background-color: #f8f9fa;
  padding: 12px 16px;
  text-align: left;
  font-size: 0.85rem;
  color: #555;
  border-bottom: 2px solid #e0e0e0;
}

.data-table td {
  padding: 12px 16px;
  border-bottom: 1px solid #f0f0f0;
  font-size: 0.9rem;
  color: #333;
}

.clickable-row {
  cursor: pointer;
  transition: background-color 0.2s ease;
}

.clickable-row:hover {
  background-color: #f0f8ff;
}

.status-badge {
  padding: 4px 12px;
  border-radius: 20px;
  font-size: 0.78rem;
  font-weight: 600;
}

.status-badge.active {
  background: none;
  border: none;
  color: #add8e6;
  font-size: 0.9rem;
  margin-bottom: 20px;
  padding: 0;
  font-family: "Inter", sans-serif;
}

.back-btn:hover {
  color: #1a1a2e;
}

.employee-detail h3 {
  font-family: "Playfair Display", serif;
  font-size: 1.8rem;
  color: #1a1a2e;
  margin-bottom: 20px;
}

.detail-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 16px;
}

.detail-item {
  background-color: #f8f9fa;
  border-radius: 10px;
  padding: 14px 18px;
  display: flex;
  flex-direction: column;
  gap: 4px;
  color: #1a1a2e;
  font-weight: 500;
}

.detail-label {
  font-size: 0.78rem;
  color: #888;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.org-chart {
  margin-top: 20px;
}

.org-level {
  text-align: center;
  margin-bottom: 30px;
}

.org-card {
  display: inline-block;
  background-color: #1a1a2e;
  color: white;
  padding: 16px 32px;
  border-radius: 12px;
}

.org-titl {
  font-size: 0.8rem;
  opacity: 0.7;
  margin-bottom: 4px;
}

.org-name {
  font-weight: 600;
}

.org-departments {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 16px;
}

.org-dept-card {
  background-color: #f8f9fa;
  border-radius: 12px;
  padding: 16px;
  border-left: 4px solid #add8e6;
}

.org-dept-name {
  font-weight: 600;
  color: #1a1a2e;
  margin-bottom: 4px;
}

.org-dept-count {
  font-size: 0.85rem;
  color: #888;
  margin-bottom: 10px;
}

.org-emp-list {
  list-style: none;
  padding: 0;
}

.org-emp-list li {
  font-size: 0.85rem;
  color: #555;
  padding: 4px 0;
  border-bottom: 1px solid #e0e0e0;
}
</style>
