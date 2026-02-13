<template>
  <div class="forms-page">
    <!-- Background layer: gradient + floating shapes -->
    <div class="forms-bg" aria-hidden="true">
      <div class="forms-bg-shape forms-bg-shape-1"></div>
      <div class="forms-bg-shape forms-bg-shape-2"></div>
      <div class="forms-bg-shape forms-bg-shape-3"></div>
      <div class="forms-bg-shape forms-bg-shape-4"></div>
      <div class="forms-bg-shape forms-bg-shape-5"></div>
      <div class="forms-bg-shape forms-bg-shape-6"></div>
    </div>

    <!-- Title and progress over background (like Dashboard) -->
    <div class="forms-header">
      <h1 class="forms-title">Vaccine Demand Questionnaire</h1>
      <p class="section-progress">Section {{ currentSection + 1 }} of {{ sections.length }}</p>
    </div>

    <div class="forms-container">
      <!-- Scrollable form content for long sections (4/5) -->
      <div class="forms-card-inner">
      <!-- Section 1: Hospital and Officer information -->
      <div v-show="currentSection === 0" class="form-section">
        <h2>Hospital and Officer information</h2>
        <div class="form-group">
          <label>hospital/veterinary center name <span class="required">*</span></label>
          <input v-model="form.hospital_name" type="text" placeholder="Enter name" />
        </div>
        <div class="form-group">
          <label>State <span class="required">*</span></label>
          <select v-model="form.state_id" required>
            <option value="">Select State/UT</option>
            <option v-for="s in states" :key="s.id" :value="s.id">{{ s.name }}</option>
          </select>
        </div>
        <div class="form-group">
          <label>district</label>
          <input v-model="form.district" type="text" placeholder="Enter district" />
        </div>
        <div class="form-group">
          <label>name of reporting officer <span class="required">*</span></label>
          <input v-model="form.reporting_officer_name" type="text" placeholder="Enter name" />
        </div>
        <div class="form-group">
          <label>mobile number of reporting officer <span class="required">*</span></label>
          <input v-model="form.mobile_number" type="text" placeholder="Enter mobile number" />
        </div>
      </div>

      <!-- Section 2: Key Livestock Population -->
      <div v-show="currentSection === 1" class="form-section">
        <h2>Key Livestock Population</h2>
        <div class="form-group">
          <label>population of cattle <span class="required">*</span></label>
          <input v-model.number="form.population_cattle" type="number" min="0" placeholder="0" />
        </div>
        <div class="form-group">
          <label>population of Buffalo <span class="required">*</span></label>
          <input v-model.number="form.population_buffalo" type="number" min="0" placeholder="0" />
        </div>
        <div class="form-group">
          <label>population of Sheep + Goat <span class="required">*</span></label>
          <input v-model.number="form.population_sheep_goat" type="number" min="0" placeholder="0" />
        </div>
        <div class="form-group">
          <label>population of Pig <span class="required">*</span></label>
          <input v-model.number="form.population_pig" type="number" min="0" placeholder="0" />
        </div>
        <div class="form-group">
          <label>Estimated Annual New Birth (all species combined) <span class="required">*</span></label>
          <input v-model.number="form.estimated_annual_new_birth" type="number" min="0" placeholder="0" />
        </div>
      </div>

      <!-- Section 3: Operational inputs -->
      <div v-show="currentSection === 2" class="form-section">
        <h2>Operational inputs</h2>
        <div class="form-group">
          <label>coverage % (target of vaccine coverage) <span class="required">*</span></label>
          <input v-model.number="form.coverage_percent" type="number" min="0" max="100" step="1" placeholder="95" />
        </div>
        <div class="form-group">
          <label>Wastage % (wastage during operation and in-transit) <span class="required">*</span></label>
          <input v-model.number="form.wastage_percent" type="number" min="0" max="100" step="1" placeholder="10" />
        </div>
        <div class="form-group">
          <label>Buffer % <span class="required">*</span></label>
          <input v-model.number="form.buffer_percent" type="number" min="0" max="100" step="1" placeholder="15" />
        </div>
      </div>

      <!-- Section 4: Infra and Cold Chain Capacity -->
      <div v-show="currentSection === 3" class="form-section">
        <h2>Infra and Cold Chain Capacity</h2>
        <div class="form-group">
          <label>What is the current maximum vaccine storage capacity (in doses)</label>
          <input v-model="form.max_storage_capacity_doses" type="number" min="0" placeholder="Optional" />
        </div>
        <div class="form-group">
          <label>What is the maximum number of vaccine vials your warehouse can store at one time</label>
          <input v-model="form.max_vials" type="number" min="0" placeholder="Optional" />
        </div>
        <div class="form-group">
          <label>Do you have automated alarms for temperature excursions?</label>
          <select v-model="form.automated_alarms">
            <option value="">Select</option>
            <option value="yes">Yes</option>
            <option value="no">No</option>
          </select>
        </div>
        <div class="form-group">
          <label>Number of mobile vaccine vans available</label>
          <input v-model.number="form.mobile_vans_count" type="number" min="0" placeholder="Optional" />
        </div>
      </div>

      <!-- Section 5: Current Stock and Requirement -->
      <div v-show="currentSection === 4" class="form-section">
        <h2>Current Stock and Requirement</h2>
        <div class="form-group">
          <label>Existing Vaccine Stock - FMD <span class="required">*</span></label>
          <input v-model.number="form.stock_fmd" type="number" min="0" placeholder="0" />
        </div>
        <div class="form-group">
          <label>Existing Vaccine Stock - Brucellosis <span class="required">*</span></label>
          <input v-model.number="form.stock_brucellosis" type="number" min="0" placeholder="0" />
        </div>
        <div class="form-group">
          <label>Existing Vaccine Stock - PPR <span class="required">*</span></label>
          <input v-model.number="form.stock_ppr" type="number" min="0" placeholder="0" />
        </div>
        <div class="form-group">
          <label>Existing Vaccine Stock - CSF <span class="required">*</span></label>
          <input v-model.number="form.stock_csf" type="number" min="0" placeholder="0" />
        </div>
        <div class="form-group">
          <label>Existing Vaccine Stock - LSD <span class="required">*</span></label>
          <input v-model.number="form.stock_lsd" type="number" min="0" placeholder="0" />
        </div>
        <div class="form-group">
          <label>Vaccine Requirement - FMD</label>
          <input v-model="form.requirement_fmd" type="number" min="0" placeholder="Optional" />
        </div>
        <div class="form-group">
          <label>Vaccine Requirement - Brucellosis</label>
          <input v-model="form.requirement_brucellosis" type="number" min="0" placeholder="Optional" />
        </div>
        <div class="form-group">
          <label>Vaccine Requirement - PPR</label>
          <input v-model="form.requirement_ppr" type="number" min="0" placeholder="Optional" />
        </div>
        <div class="form-group">
          <label>Vaccine Requirement - CSF</label>
          <input v-model="form.requirement_csf" type="number" min="0" placeholder="Optional" />
        </div>
        <div class="form-group">
          <label>Vaccine Requirement - LSD</label>
          <input v-model="form.requirement_lsd" type="number" min="0" placeholder="Optional" />
        </div>
        <div class="form-group">
          <label>Remarks</label>
          <textarea v-model="form.remarks" placeholder="Optional" rows="3"></textarea>
        </div>
      </div>

      <div v-if="validationError" class="validation-error">{{ validationError }}</div>

      <div class="form-actions">
        <button v-if="currentSection > 0" type="button" class="btn btn-secondary" @click="prevSection">Previous</button>
        <button v-if="currentSection < sections.length - 1" type="button" class="btn btn-primary" @click="nextSection">Next</button>
        <button v-if="currentSection === sections.length - 1" type="button" class="btn btn-primary" :disabled="submitting" @click="submitForm">
          {{ submitting ? 'Submitting...' : 'Submit' }}
        </button>
      </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Forms',
  data() {
    return {
      currentSection: 0,
      states: [],
      validationError: '',
      submitting: false,
      sections: [
        'Hospital and Officer information',
        'Key Livestock Population',
        'Operational inputs',
        'Infra and Cold Chain Capacity',
        'Current Stock and Requirement'
      ],
      form: {
        hospital_name: '',
        state_id: '',
        district: '',
        reporting_officer_name: '',
        mobile_number: '',
        population_cattle: null,
        population_buffalo: null,
        population_sheep_goat: null,
        population_pig: null,
        estimated_annual_new_birth: null,
        coverage_percent: 95,
        wastage_percent: 10,
        buffer_percent: 15,
        max_storage_capacity_doses: '',
        max_vials: '',
        automated_alarms: '',
        mobile_vans_count: null,
        stock_fmd: 0,
        stock_brucellosis: 0,
        stock_ppr: 0,
        stock_csf: 0,
        stock_lsd: 0,
        requirement_fmd: '',
        requirement_brucellosis: '',
        requirement_ppr: '',
        requirement_csf: '',
        requirement_lsd: '',
        remarks: ''
      }
    }
  },
  mounted() {
    this.fetchStates()
  },
  methods: {
    fetchStates() {
      this.$http.secured.get('/states')
        .then(res => {
          if (res.data && res.data.data) {
            this.states = res.data.data
          } else {
            this.states = []
          }
        })
        .catch(err => {
          console.error('Failed to fetch states', err)
          this.$toast.error('Could not load states. Please try again.')
        })
    },
    validateSection(sectionIndex) {
      this.validationError = ''
      const f = this.form

      if (sectionIndex === 0) {
        if (!(f.hospital_name && f.hospital_name.trim())) {
          this.validationError = 'hospital/veterinary center name is required.'
          return false
        }
        if (!f.state_id) {
          this.validationError = 'State is required.'
          return false
        }
        if (!(f.reporting_officer_name && f.reporting_officer_name.trim())) {
          this.validationError = 'name of reporting officer is required.'
          return false
        }
        if (!(f.mobile_number && f.mobile_number.trim())) {
          this.validationError = 'mobile number of reporting officer is required.'
          return false
        }
      }

      if (sectionIndex === 1) {
        const numFields = [
          f.population_cattle,
          f.population_buffalo,
          f.population_sheep_goat,
          f.population_pig,
          f.estimated_annual_new_birth
        ]
        if (numFields.some(v => v === null || v === undefined || v === '' || (typeof v === 'number' && isNaN(v)) || (typeof v === 'number' && v < 0))) {
          this.validationError = 'All livestock population fields are required and must be non-negative numbers.'
          return false
        }
      }

      if (sectionIndex === 2) {
        if (f.coverage_percent === null || f.coverage_percent === undefined || f.coverage_percent === '' || f.coverage_percent < 0 || f.coverage_percent > 100) {
          this.validationError = 'coverage % is required (0–100).'
          return false
        }
        if (f.wastage_percent === null || f.wastage_percent === undefined || f.wastage_percent === '' || f.wastage_percent < 0 || f.wastage_percent > 100) {
          this.validationError = 'Wastage % is required (0–100).'
          return false
        }
        if (f.buffer_percent === null || f.buffer_percent === undefined || f.buffer_percent === '' || f.buffer_percent < 0 || f.buffer_percent > 100) {
          this.validationError = 'Buffer % is required (0–100).'
          return false
        }
      }

      if (sectionIndex === 4) {
        const stocks = [f.stock_fmd, f.stock_brucellosis, f.stock_ppr, f.stock_csf, f.stock_lsd]
        if (stocks.some(v => v === null || v === undefined || v === '' || (typeof v === 'number' && isNaN(v)) || (typeof v === 'number' && v < 0))) {
          this.validationError = 'All Existing Vaccine Stock fields are required and must be non-negative numbers.'
          return false
        }
      }

      return true
    },
    nextSection() {
      if (!this.validateSection(this.currentSection)) return
      this.currentSection++
    },
    prevSection() {
      this.validationError = ''
      this.currentSection--
    },
    buildFormData() {
      const f = this.form
      return {
        hospital_name: f.hospital_name,
        district: f.district,
        reporting_officer_name: f.reporting_officer_name,
        mobile_number: f.mobile_number,
        population_cattle: f.population_cattle,
        population_buffalo: f.population_buffalo,
        population_sheep_goat: f.population_sheep_goat,
        population_pig: f.population_pig,
        estimated_annual_new_birth: f.estimated_annual_new_birth,
        coverage_percent: f.coverage_percent,
        wastage_percent: f.wastage_percent,
        buffer_percent: f.buffer_percent,
        max_storage_capacity_doses: f.max_storage_capacity_doses === '' ? null : f.max_storage_capacity_doses,
        max_vials: f.max_vials === '' ? null : f.max_vials,
        automated_alarms: f.automated_alarms || null,
        mobile_vans_count: f.mobile_vans_count,
        stock_fmd: f.stock_fmd,
        stock_brucellosis: f.stock_brucellosis,
        stock_ppr: f.stock_ppr,
        stock_csf: f.stock_csf,
        stock_lsd: f.stock_lsd,
        requirement_fmd: f.requirement_fmd === '' ? null : f.requirement_fmd,
        requirement_brucellosis: f.requirement_brucellosis === '' ? null : f.requirement_brucellosis,
        requirement_ppr: f.requirement_ppr === '' ? null : f.requirement_ppr,
        requirement_csf: f.requirement_csf === '' ? null : f.requirement_csf,
        requirement_lsd: f.requirement_lsd === '' ? null : f.requirement_lsd,
        remarks: f.remarks || null
      }
    },
    submitForm() {
      if (!this.validateSection(4)) return
      const stateId = parseInt(this.form.state_id, 10)
      if (!stateId) {
        this.validationError = 'State is required.'
        return
      }
      this.submitting = true
      this.validationError = ''
      const formData = this.buildFormData()
      const payload = {
        form_submission: {
          state_id: stateId,
          form_data: formData
        }
      }
      this.$http.secured.post('/form_submissions', payload)
        .then(res => {
          this.submitting = false
          if (res.data && res.data.success) {
            this.$toast.success(res.data.message || 'Form submitted successfully.')
            this.$router.push('/')
          } else {
            this.$toast.error('Submission succeeded but unexpected response.')
          }
        })
        .catch(err => {
          this.submitting = false
          const msg = (err.response && err.response.data && err.response.data.error && err.response.data.error.message) || err.message || 'Failed to submit form.'
          this.validationError = msg
          this.$toast.error(msg)
        })
    }
  }
}
</script>

<style scoped>
/* ============================================================
   FORMS PAGE – Layout, background, typography (Dashboard-consistent)
   ============================================================ */

.forms-page {
  position: relative;
  min-height: 100vh;
  width: 100%;
  max-width: 100vw;
  padding: 24px 24px 48px;
  margin: 0;
  overflow-x: hidden;
  box-sizing: border-box;
  background: linear-gradient(-45deg, #f0f4f8 0%, #e2e8f0 25%, #f8fafc 50%, #f1f5f9 75%, #e8eef4 100%);
  background-size: 400% 400%;
  animation: formsGradientShift 14s ease infinite;
}

.forms-page *,
.forms-page *::before,
.forms-page *::after {
  box-sizing: border-box;
}

@keyframes formsGradientShift {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}

/* Background floating shapes (Signin-inspired, subtle) */
.forms-bg {
  position: absolute;
  inset: 0;
  pointer-events: none;
  overflow: hidden;
  z-index: 0;
}

.forms-bg-shape {
  position: absolute;
  border-radius: 50%;
  background: rgba(46, 125, 50, 0.12);
  backdrop-filter: blur(2px);
  animation: formsFloatShape 22s ease-in-out infinite;
  box-shadow: 0 0 40px rgba(46, 125, 50, 0.08);
}

.forms-bg-shape-1 {
  width: 120px;
  height: 120px;
  top: 12%;
  left: 8%;
  animation-delay: 0s;
  animation-duration: 28s;
}
.forms-bg-shape-2 {
  width: 80px;
  height: 80px;
  top: 55%;
  right: 12%;
  animation-delay: -6s;
  animation-duration: 24s;
}
.forms-bg-shape-3 {
  width: 100px;
  height: 100px;
  top: 35%;
  right: 25%;
  animation-delay: -12s;
  animation-duration: 26s;
}
.forms-bg-shape-4 {
  width: 60px;
  height: 60px;
  top: 75%;
  left: 18%;
  animation-delay: -4s;
  animation-duration: 20s;
}
.forms-bg-shape-5 {
  width: 90px;
  height: 90px;
  top: 8%;
  right: 15%;
  animation-delay: -8s;
  animation-duration: 30s;
}
.forms-bg-shape-6 {
  width: 70px;
  height: 70px;
  top: 65%;
  left: 5%;
  animation-delay: -10s;
  animation-duration: 25s;
}

@keyframes formsFloatShape {
  0%, 100% { transform: translate(0, 0) scale(1); opacity: 0.6; }
  25% { transform: translate(15px, -20px) scale(1.05); opacity: 0.85; }
  50% { transform: translate(-10px, 10px) scale(0.95); opacity: 0.7; }
  75% { transform: translate(-20px, -15px) scale(1.02); opacity: 0.9; }
}

/* Header: title and progress over background (like Dashboard) */
.forms-header {
  position: relative;
  z-index: 1;
  margin-bottom: 24px;
  max-width: 900px;
  margin-left: auto;
  margin-right: auto;
}

.forms-title {
  font-size: 1.75rem;
  font-weight: 800;
  letter-spacing: -0.02em;
  color: #1e293b;
  margin: 0 0 6px 0;
  line-height: 1.2;
}

.section-progress {
  font-size: 0.95rem;
  color: #64748b;
  margin: 0;
  font-weight: 500;
}

/* Form container (card): glassmorphism, scrollable inner */
.forms-container {
  position: relative;
  z-index: 1;
  max-width: 900px;
  margin: 0 auto;
  background: rgba(255, 255, 255, 0.85);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border-radius: 20px;
  padding: 0;
  box-shadow:
    0 4px 6px -1px rgba(0, 0, 0, 0.06),
    0 10px 30px -10px rgba(0, 0, 0, 0.12),
    0 0 0 1px rgba(255, 255, 255, 0.5);
  border: 1px solid rgba(226, 232, 240, 0.9);
  animation: formsCardEntrance 0.5s ease-out;
}

@keyframes formsCardEntrance {
  from {
    opacity: 0;
    transform: translateY(12px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Scrollable inner area for long sections (4/5) */
.forms-card-inner {
  max-height: min(75vh, 680px);
  overflow-y: auto;
  padding: 28px 32px 32px;
  scroll-behavior: smooth;
}

.forms-card-inner::-webkit-scrollbar {
  width: 8px;
}

.forms-card-inner::-webkit-scrollbar-track {
  background: #f1f5f9;
  border-radius: 4px;
}

.forms-card-inner::-webkit-scrollbar-thumb {
  background: #cbd5e1;
  border-radius: 4px;
}

.forms-card-inner::-webkit-scrollbar-thumb:hover {
  background: #94a3b8;
}

/* Section and typography */
.form-section {
  animation: formsSectionFade 0.35s ease-out;
}

@keyframes formsSectionFade {
  from { opacity: 0; }
  to { opacity: 1; }
}

.form-section h2 {
  font-size: 1.2rem;
  font-weight: 700;
  letter-spacing: -0.01em;
  color: #1e293b;
  margin: 0 0 20px 0;
  padding-bottom: 10px;
  border-bottom: 2px solid #e2e8f0;
}

.form-group {
  margin-bottom: 20px;
}

.form-group label {
  display: block;
  margin-bottom: 8px;
  font-weight: 600;
  font-size: 0.95rem;
  color: #334155;
}

.required {
  color: #dc2626;
}

/* ============================================================
   Form controls: inputs, select, textarea (world-class)
   ============================================================ */

.form-group input,
.form-group select,
.form-group textarea {
  width: 100%;
  padding: 12px 16px;
  border: 1.5px solid #e2e8f0;
  border-radius: 10px;
  font-size: 1rem;
  color: #1e293b;
  background: #fff;
  transition: border-color 0.2s ease, box-shadow 0.2s ease, background 0.2s ease;
}

.form-group input::placeholder,
.form-group textarea::placeholder {
  color: #94a3b8;
}

.form-group input:hover,
.form-group select:hover,
.form-group textarea:hover {
  border-color: #cbd5e1;
  background: #fafbfd;
}

.form-group input:focus,
.form-group select:focus,
.form-group textarea:focus {
  outline: none;
  border-color: #2E7D32;
  box-shadow: 0 0 0 3px rgba(46, 125, 50, 0.18);
  background: #fff;
}

.form-group select {
  cursor: pointer;
  appearance: none;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' fill='none' viewBox='0 0 24 24' stroke='%23475569'%3E%3Cpath stroke-linecap='round' stroke-linejoin='round' stroke-width='2' d='M19 9l-7 7-7-7'%3E%3C/path%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 12px center;
  background-size: 20px;
  padding-right: 44px;
}

.form-group textarea {
  min-height: 88px;
  resize: vertical;
}

/* Validation message */
.validation-error {
  color: #b91c1c;
  margin: 16px 0;
  font-size: 0.95rem;
  padding: 12px 16px;
  background: #fef2f2;
  border-radius: 10px;
  border: 1px solid #fecaca;
}

/* ============================================================
   Buttons (Signin-style: gradient, shadow, hover)
   ============================================================ */

.form-actions {
  margin-top: 28px;
  padding-top: 20px;
  border-top: 1px solid #e2e8f0;
  display: flex;
  gap: 14px;
  flex-wrap: wrap;
}

.btn {
  padding: 12px 24px;
  border-radius: 10px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  border: none;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.btn-primary {
  background: linear-gradient(135deg, #2E7D32, #388E3C);
  color: #fff;
  box-shadow: 0 4px 14px rgba(46, 125, 50, 0.35);
}

.btn-primary:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(46, 125, 50, 0.4);
}

.btn-primary:focus {
  outline: none;
  box-shadow: 0 0 0 3px rgba(46, 125, 50, 0.35);
}

.btn-primary:disabled {
  opacity: 0.65;
  cursor: not-allowed;
  transform: none;
}

.btn-secondary {
  background: #f1f5f9;
  color: #334155;
  border: 1.5px solid #e2e8f0;
}

.btn-secondary:hover {
  background: #e2e8f0;
  border-color: #cbd5e1;
  transform: translateY(-1px);
}

.btn-secondary:focus {
  outline: none;
  box-shadow: 0 0 0 2px rgba(100, 116, 139, 0.3);
}

/* Responsive */
@media (max-width: 768px) {
  .forms-page {
    padding: 16px 16px 32px;
  }
  .forms-header {
    margin-bottom: 20px;
  }
  .forms-title {
    font-size: 1.5rem;
  }
  .forms-container {
    border-radius: 16px;
  }
  .forms-card-inner {
    max-height: min(70vh, 520px);
    padding: 20px 20px 24px;
  }
  .form-section h2 {
    font-size: 1.1rem;
  }
  .form-actions {
    flex-direction: column;
  }
  .btn {
    width: 100%;
  }
}
</style>
