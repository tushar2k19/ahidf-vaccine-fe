<template>
  <div class="forms-page">
    <div class="forms-container">
      <h1 class="forms-title">Vaccine Demand Questionnaire</h1>
      <p class="section-progress">Section {{ currentSection + 1 }} of {{ sections.length }}</p>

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
.forms-page {
  padding: 24px;
  max-width: 640px;
  margin: 0 auto;
}
.forms-container {
  background: #fff;
  border-radius: 8px;
  padding: 24px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.08);
}
.forms-title {
  margin: 0 0 8px 0;
  font-size: 1.5rem;
}
.section-progress {
  color: #666;
  margin-bottom: 20px;
  font-size: 0.9rem;
}
.form-section h2 {
  font-size: 1.1rem;
  margin-bottom: 16px;
  color: #333;
}
.form-group {
  margin-bottom: 16px;
}
.form-group label {
  display: block;
  margin-bottom: 4px;
  font-weight: 500;
  color: #333;
}
.required {
  color: #c00;
}
.form-group input,
.form-group select,
.form-group textarea {
  width: 100%;
  padding: 8px 12px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 1rem;
}
.form-group input:focus,
.form-group select:focus,
.form-group textarea:focus {
  outline: none;
  border-color: #1a73e8;
}
.validation-error {
  color: #c00;
  margin: 12px 0;
  font-size: 0.9rem;
}
.form-actions {
  margin-top: 24px;
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
}
.btn {
  padding: 10px 20px;
  border-radius: 4px;
  font-size: 1rem;
  cursor: pointer;
  border: none;
}
.btn-primary {
  background: #1a73e8;
  color: #fff;
}
.btn-primary:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}
.btn-secondary {
  background: #e0e0e0;
  color: #333;
}
</style>
