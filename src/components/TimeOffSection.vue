<template>
  <div class="timeoff-section">
    <div class="section-header">
      <h2>Time Off Management</h2>
      <p>Manage employee leave requests</p>
    </div>

    <!-- Leave Balances Table -->
    <div class="subsection">
      <h3>Employee Leave Balances</h3>
      <table class="data-table">
        <thead>
          <tr>
            <th>Employee</th>
            <th>Department</th>
            <th>Available Leave (days)</th>
            <th>Sick Leave Balance (days)</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="emp in props.employees" :key="emp.id">
            <td>{{ emp.name }}</td>
            <td>{{ emp.department }}</td>
            <td>{{ emp.availableLeave }}</td>
            <td>{{ emp.sickLeaveBalance }}</td>
          </tr>
        </tbody>
      </table>
    </div>

    <!-- Submit Time Off Request -->
    <div class="subsection">
      <h3>Submit Time Off Request</h3>
      <div class="form-grid">
        <select v-model="newRequest.employeeId" class="input">
          <option value="">Select Employee</option>
          <option v-for="emp in props.employees" :key="emp.id" :value="emp.id">
            {{ emp.name }}
          </option>
        </select>
        <select v-model="newRequest.type" class="input">
          <option value="">Leave Type</option>
          <option value="Annual Leave">Annual Leave</option>
          <option value="Sick Leave">Sick Leave</option>
          <option value="Family Responsibility">Family Responsibility</option>
          <option value="Unpaid Leave">Unpaid Leave</option>
        </select>
        <input v-model="newRequest.startDate" type="date" class="input">
        <input v-model="newRequest.endDate" type="date" class="input">
        <input v-model="newRequest.reason" type="text" placeholder="Reason for leave" class="input">
        <button class="submit-btn" @click="submitRequest">Submit Request</button>
      </div>
      <p v-if="formError" class="error-message">{{ formError }}</p>
      <p v-if="formSuccess" class="success-message">{{ formSuccess }}</p>
    </div>

    <!-- Leave Requests -->
    <div class="subsection">
      <h3>Leave Requests</h3>
      <div v-if="requests.length === 0" class="empty-state">
        No leave requests submitted yet.
      </div>
      <table v-else class="data-table">
        <thead>
          <tr>
            <th>Employee</th>
            <th>Leave Type</th>
            <th>Start Date</th>
            <th>End Date</th>
            <th>Reason</th>
            <th>Status</th>
            <th>Actions</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="request in requests" :key="request.id">
            <td>{{ getEmployeeName(request.employeeId) }}</td>
            <td>{{ request.type }}</td>
            <td>{{ request.startDate }}</td>
            <td>{{ request.endDate }}</td>
            <td>{{ request.reason }}</td>
            <td>
              <span :class="['status-badge', request.status.toLowerCase()]">
                {{ request.status }}
              </span>
            </td>
            <td>
              <div v-if="request.status === 'Pending'" class="action-btns">
                <button class="approve-btn" @click="updateStatus(request.id, 'Approved')">
                  Approve
                </button>
                <button class="deny-btn" @click="updateStatus(request.id, 'Denied')">
                  Deny
                </button>
              </div>
              <span v-else>—</span>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const props = defineProps({
  employees: {
    type: Array,
    required: true
  }
})

const requests = ref([])
const formError = ref('')
const formSuccess = ref('')

const newRequest = ref({
  employeeId: '',
  type: '',
  startDate: '',
  endDate: '',
  reason: ''
})

function getEmployeeName(id) {
  const emp = props.employees.find(e => e.id === id)
  return emp ? emp.name : 'Unknown'
}

function submitRequest() {
  if (!newRequest.value.employeeId || !newRequest.value.type || 
      !newRequest.value.startDate || !newRequest.value.endDate || 
      !newRequest.value.reason) {
    formError.value = 'Please fill in all fields.'
    formSuccess.value = ''
    return
  }

  formError.value = ''
  requests.value.push({
    id: Date.now(),
    employeeId: newRequest.value.employeeId,
    type: newRequest.value.type,
    startDate: newRequest.value.startDate,
    endDate: newRequest.value.endDate,
    reason: newRequest.value.reason,
    status: 'Pending'
  })

  formSuccess.value = 'Leave request submitted successfully!'
  newRequest.value = {
    employeeId: '',
    type: '',
    startDate: '',
    endDate: '',
    reason: ''
  }
}

function updateStatus(id, status) {
  const request = requests.value.find(r => r.id === id)
  if (request) request.status = status
}
</script>

<style scoped>
.timeoff-section {
  background-color: #ffffff;
  border-radius: 16px;
  padding: 24px;
  box-shadow: 0 4px 20px rgba(0,0,0,0.08);
  width: 100%;
}

.section-header {
  margin-bottom: 24px;
}

.section-header h2 {
  font-family: 'Playfair Display', serif;
  font-size: 1.8rem;
  color: #1a1a2e;
  margin-bottom: 6px;
}

.section-header p {
  color: #888;
  font-size: 0.9rem;
}

.subsection {
  margin-bottom: 40px;
}

.subsection h3 {
  font-size: 1.1rem;
  color: #1a1a2e;
  margin-bottom: 16px;
  padding-bottom: 8px;
  border-bottom: 2px solid #f0f0f0;
}

.data-table {
  width: 100%;
  border-collapse: collapse;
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

.form-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 16px;
}

.input {
  padding: 12px 16px;
  border-radius: 8px;
  border: 1px solid #e0e0e0;
  font-family: 'Inter', sans-serif;
  font-size: 0.95rem;
  color: #333;
  background-color: white;
}

.input:focus {
  outline: none;
  border-color: #add8e6;
}

.submit-btn {
  padding: 12px 20px;
  border: none;
  border-radius: 8px;
  background-color: #1a1a2e;
  color: white;
  cursor: pointer;
  font-family: 'Inter', sans-serif;
  font-size: 0.95rem;
  transition: background-color 0.2s ease;
}

.submit-btn:hover {
  background-color: #add8e6;
  color: #1a1a2e;
}

.error-message {
  color: #e74c3c;
  margin-top: 12px;
  font-size: 0.9rem;
}

.success-message {
  color: #2e7d32;
  margin-top: 12px;
  font-size: 0.9rem;
}

.status-badge {
  padding: 4px 12px;
  border-radius: 20px;
  font-size: 0.78rem;
  font-weight: 600;
}

.status-badge.pending {
  background-color: #fff3e0;
  color: #e65100;
}

.status-badge.approved {
  background-color: #e8f5e9;
  color: #2e7d32;
}

.status-badge.denied {
  background-color: #ffebee;
  color: #c62828;
}

.action-btns {
  display: flex;
  gap: 8px;
}

.approve-btn {
  padding: 6px 12px;
  border: none;
  border-radius: 6px;
  background-color: #e8f5e9;
  color: #2e7d32;
  cursor: pointer;
  font-size: 0.85rem;
  transition: background-color 0.2s ease;
}

.approve-btn:hover {
  background-color: #2e7d32;
  color: white;
}

.deny-btn {
  padding: 6px 12px;
  border: none;
  border-radius: 6px;
  background-color: #ffebee;
  color: #c62828;
  cursor: pointer;
  font-size: 0.85rem;
  transition: background-color 0.2s ease;
}

.deny-btn:hover {
  background-color: #c62828;
  color: white;
}

.empty-state {
  text-align: center;
  color: #888;
  padding: 40px 0;
}
</style>