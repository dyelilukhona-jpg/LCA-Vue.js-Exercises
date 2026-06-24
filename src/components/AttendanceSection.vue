<template>
  <div class="attendance-section">
    <div class="section-header">
      <h2>Attendance Tracking</h2>
      <p>Track and manage employee attendance</p>
    </div>

    <!-- Attendance Summary -->
    <div class="subsection">
      <h3>Attendance Summary</h3>
      <table class="data-table">
        <thead>
          <tr>
            <th>Employee</th>
            <th>Department</th>
            <th>Status</th>
            <th>Check In</th>
            <th>Check Out</th>
            <th>Hours Worked</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="record in attendanceRecords" :key="record.id">
            <td>{{ record.name }}</td>
            <td>{{ record.department }}</td>
            <td>
              <span :class="['status-badge', record.status.toLowerCase().replace(' ', '-')]">
                {{ record.status }}
              </span>
            </td>
            <td>{{ record.checkIn }}</td>
            <td>{{ record.checkOut }}</td>
            <td>{{ record.hoursWorked }}</td>
          </tr>
        </tbody>
      </table>
    </div>

    <!-- Mark Attendance -->
    <div class="subsection">
      <h3>Mark Attendance</h3>
      <div class="form-grid">
        <select v-model="newAttendance.employeeId" class="input">
          <option value="">Select Employee</option>
          <option v-for="emp in props.employees" :key="emp.id" :value="emp.id">
            {{ emp.name }}
          </option>
        </select>
        <select v-model="newAttendance.status" class="input">
          <option value="">Status</option>
          <option value="Present">Present</option>
          <option value="Absent">Absent</option>
          <option value="Late">Late</option>
          <option value="On Leave">On Leave</option>
        </select>
        <input v-model="newAttendance.checkIn" type="time" class="input">
        <input v-model="newAttendance.checkOut" type="time" class="input">
        <button class="submit-btn" @click="markAttendance">Mark Attendance</button>
      </div>
      <p v-if="formError" class="error-message">{{ formError }}</p>
      <p v-if="formSuccess" class="success-message">{{ formSuccess }}</p>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
  employees: {
    type: Array,
    required: true
  }
})

const formError = ref('')
const formSuccess = ref('')

const newAttendance = ref({
  employeeId: '',
  status: '',
  checkIn: '',
  checkOut: ''
})

// Generate dummy attendance records for all employees
const attendanceRecords = ref(
  props.employees.map(emp => ({
    id: emp.id,
    name: emp.name,
    department: emp.department,
    status: ['Present', 'Present', 'Present', 'Late', 'On Leave'][Math.floor(Math.random() * 5)],
    checkIn: '08:' + String(Math.floor(Math.random() * 59)).padStart(2, '0'),
    checkOut: '17:' + String(Math.floor(Math.random() * 59)).padStart(2, '0'),
    hoursWorked: (Math.random() * 3 + 7).toFixed(1) + ' hrs'
  }))
)

function markAttendance() {
  if (!newAttendance.value.employeeId || !newAttendance.value.status) {
    formError.value = 'Please select an employee and status.'
    formSuccess.value = ''
    return
  }

  formError.value = ''
  const emp = props.employees.find(e => e.id === parseInt(newAttendance.value.employeeId))
  
  const existing = attendanceRecords.value.find(r => r.id === parseInt(newAttendance.value.employeeId))
  if (existing) {
    existing.status = newAttendance.value.status
    existing.checkIn = newAttendance.value.checkIn || existing.checkIn
    existing.checkOut = newAttendance.value.checkOut || existing.checkOut
  }

  formSuccess.value = `Attendance marked for ${emp.name}`
  newAttendance.value = {
    employeeId: '',
    status: '',
    checkIn: '',
    checkOut: ''
  }
}
</script>

<style scoped>
.attendance-section {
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

.status-badge {
  padding: 4px 12px;
  border-radius: 20px;
  font-size: 0.78rem;
  font-weight: 600;
}

.status-badge.present {
  background-color: #e8f5e9;
  color: #2e7d32;
}

.status-badge.absent {
  background-color: #ffebee;
  color: #c62828;
}

.status-badge.late {
  background-color: #fff3e0;
  color: #e65100;
}

.status-badge.on-leave {
  background-color: #e3f2fd;
  color: #1565c0;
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
</style>