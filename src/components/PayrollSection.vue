<template>
  <div class="payroll-section">
    <div class="section-header">
      <h2>Payroll Management</h2>
      <p>{{ props.employees.length }} employees on payroll</p>
    </div>

    <!-- Employee Payroll List -->
    <div v-if="!selectedEmployee">
      <table class="data-table">
        <thead>
          <tr>
            <th>Employee</th>
            <th>Department</th>
            <th>Job Title</th>
            <th>Bank Account</th>
            <th>Tax Number</th>
            <th>Monthly Salary</th>
            <th>Annual Salary</th>
            <th>Action</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="emp in props.employees" :key="emp.id">
            <td>{{ emp.name }}</td>
            <td>{{ emp.department }}</td>
            <td>{{ emp.jobTitle }}</td>
            <td>{{ emp.bankAccount }}</td>
            <td>{{ emp.taxNumber }}</td>
            <td>R{{ emp.salary.toLocaleString() }}</td>
            <td>R{{ (emp.salary * 12).toLocaleString() }}</td>
            <td>
              <button class="view-btn" @click="selectedEmployee = emp">
                View Payslip
              </button>
            </td>
          </tr>
        </tbody>
      </table>
    </div>

    <!-- Payslip View -->
    <div v-else class="payslip">
      <button class="back-btn" @click="selectedEmployee = null">← Back to Payroll</button>
      
      <div class="payslip-document">
        <div class="payslip-header">
          <div>
            <h2>ModernTech Solutions</h2>
            <p>HR Management System</p>
          </div>
          <div class="payslip-title">
            <h3>PAYSLIP</h3>
            <p>{{ currentMonth }}</p>
          </div>
        </div>

        <div class="payslip-employee-info">
          <div class="info-row">
            <span class="info-label">Employee Name</span>
            <span>{{ selectedEmployee.name }}</span>
          </div>
          <div class="info-row">
            <span class="info-label">Job Title</span>
            <span>{{ selectedEmployee.jobTitle }}</span>
          </div>
          <div class="info-row">
            <span class="info-label">Department</span>
            <span>{{ selectedEmployee.department }}</span>
          </div>
          <div class="info-row">
            <span class="info-label">Tax Number</span>
            <span>{{ selectedEmployee.taxNumber }}</span>
          </div>
          <div class="info-row">
            <span class="info-label">Bank Account</span>
            <span>{{ selectedEmployee.bankAccount }}</span>
          </div>
          <div class="info-row">
            <span class="info-label">Employment Status</span>
            <span>{{ selectedEmployee.employmentStatus }}</span>
          </div>
        </div>

        <div class="payslip-earnings">
          <h4>Earnings</h4>
          <div class="info-row">
            <span>Basic Salary</span>
            <span>R{{ selectedEmployee.salary.toLocaleString() }}</span>
          </div>
          <div class="info-row">
            <span>Bonus</span>
            <span>R{{ selectedEmployee.bonus.toLocaleString() }}</span>
          </div>
          <div class="info-row total">
            <span>Gross Pay</span>
            <span>R{{ grossPay.toLocaleString() }}</span>
          </div>
        </div>

        <div class="payslip-deductions">
          <h4>Deductions</h4>
          <div class="info-row">
            <span>Income Tax (25%)</span>
            <span>- R{{ tax.toLocaleString() }}</span>
          </div>
          <div class="info-row">
            <span>UIF (1%)</span>
            <span>- R{{ uif.toLocaleString() }}</span>
          </div>
          <div class="info-row total">
            <span>Total Deductions</span>
            <span>- R{{ totalDeductions.toLocaleString() }}</span>
          </div>
        </div>

        <div class="payslip-net">
          <span>NET PAY</span>
          <span>R{{ netPay.toLocaleString() }}</span>
        </div>
      </div>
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

const selectedEmployee = ref(null)

const currentMonth = new Date().toLocaleString('default', { month: 'long', year: 'numeric' })

const grossPay = computed(() => {
  if (!selectedEmployee.value) return 0
  return selectedEmployee.value.salary + selectedEmployee.value.bonus
})

const tax = computed(() => {
  return Math.round(grossPay.value * 0.25)
})

const uif = computed(() => {
  return Math.round(grossPay.value * 0.01)
})

const totalDeductions = computed(() => {
  return tax.value + uif.value
})

const netPay = computed(() => {
  return grossPay.value - totalDeductions.value
})
</script>

<style scoped>
.payroll-section {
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

.view-btn {
  padding: 6px 14px;
  border: none;
  border-radius: 8px;
  background-color: #1a1a2e;
  color: white;
  cursor: pointer;
  font-size: 0.85rem;
  transition: background-color 0.2s ease;
}

.view-btn:hover {
  background-color: #add8e6;
  color: #1a1a2e;
}

.back-btn {
  background: none;
  border: none;
  color: #1a1a2e;
  cursor: pointer;
  font-size: 0.95rem;
  margin-bottom: 20px;
  padding: 0;
  font-family: 'Inter', sans-serif;
}

.payslip-document {
  border: 1px solid #e0e0e0;
  border-radius: 16px;
  padding: 32px;
  max-width: 700px;
  margin: 0 auto;
}

.payslip-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 24px;
  padding-bottom: 16px;
  border-bottom: 2px solid #1a1a2e;
}

.payslip-header h2 {
  font-family: 'Playfair Display', serif;
  color: #1a1a2e;
  font-size: 1.4rem;
}

.payslip-header p {
  color: #888;
  font-size: 0.85rem;
}

.payslip-title {
  text-align: right;
}

.payslip-title h3 {
  color: #1a1a2e;
  font-size: 1.2rem;
  letter-spacing: 2px;
}

.payslip-employee-info,
.payslip-earnings,
.payslip-deductions {
  margin-bottom: 24px;
  padding-bottom: 16px;
  border-bottom: 1px solid #f0f0f0;
}

.payslip-earnings h4,
.payslip-deductions h4 {
  color: #1a1a2e;
  margin-bottom: 12px;
  font-size: 1rem;
}

.info-row {
  display: flex;
  justify-content: space-between;
  padding: 6px 0;
  font-size: 0.9rem;
  color: #333;
}

.info-label {
  color: #888;
  font-size: 0.85rem;
}

.info-row.total {
  font-weight: 600;
  color: #1a1a2e;
  border-top: 1px solid #e0e0e0;
  margin-top: 8px;
  padding-top: 8px;
}

.payslip-net {
  display: flex;
  justify-content: space-between;
  background-color: #1a1a2e;
  color: white;
  padding: 16px 24px;
  border-radius: 10px;
  font-size: 1.2rem;
  font-weight: 700;
}
</style>