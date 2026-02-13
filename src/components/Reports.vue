<template>
  <div class="reports-page">
    <div class="reports-container">
      <div class="reports-header">
        <h1 class="reports-title">Vaccine Demand Reports</h1>
        <div class="header-actions">
          <button class="btn btn-secondary" @click="refreshData" :disabled="loading">
            {{ loading ? 'Refreshing...' : 'Refresh Data' }}
          </button>
          <button class="btn btn-outline" @click="downloadExcel">Download Excel</button>
        </div>
      </div>

      <div class="filters">
        <div class="filter-group">
          <label>Filter by State/UT:</label>
          <select v-model="selectedState">
            <option value="">All States</option>
            <option v-for="s in states" :key="s.id" :value="s.id">{{ s.name }}</option>
          </select>
        </div>
      </div>

      <div class="tabs">
        <button 
          v-for="tab in tabs" 
          :key="tab" 
          :class="['tab-btn', { active: activeTab === tab }]"
          @click="activeTab = tab"
        >
          {{ tab }}
        </button>
      </div>

      <div class="table-responsive">
        <table class="report-table">
          <thead>
            <tr>
              <th>State/UT</th>
              <th>Eligible Animals</th>
              <th>New Birth Eligible</th>
              <th>Adjusted Eligible (Coverage)</th>
              <th>Current Inventory</th>
              <th>Annual Dose Req</th>
              <th>After Losses</th>
              <th>After Buffer & Campaign</th>
              <th>Monthly Demand</th>
              <th>Half-Yearly Demand</th>
              <th>Annual Demand</th>
            </tr>
          </thead>
          <tbody>
            <tr v-if="loadingData">
              <td colspan="11" class="text-center">Loading data...</td>
            </tr>
            <tr v-else-if="filteredData.length === 0">
              <td colspan="11" class="text-center">No data available. Click "Refresh Data" to generate reports.</td>
            </tr>
            <tr v-for="(row, index) in filteredData" :key="index">
              <td>{{ row.state_name }}</td>
              <td>{{ formatNumber(row.eligible_animals) }}</td>
              <td>{{ formatNumber(row.new_birth_eligible) }}</td>
              <td>{{ formatNumber(row.adjusted_eligible) }}</td>
              <td>{{ formatNumber(row.current_inventory) }}</td>
              <td>{{ formatNumber(row.annual_dose_requirement) }}</td>
              <td>{{ formatNumber(row.after_losses) }}</td>
              <td>{{ formatNumber(row.after_buffer) }}</td>
              <td>{{ formatNumber(row.monthly_demand) }}</td>
              <td>{{ formatNumber(row.half_yearly_demand) }}</td>
              <td>{{ formatNumber(row.annual_demand) }}</td>
            </tr>
             <!-- Summary Row if multiple states shown -->
             <tr v-if="filteredData.length > 0" class="summary-row">
              <td><strong>Total</strong></td>
              <td><strong>{{ formatNumber(totalRow.eligible_animals) }}</strong></td>
              <td><strong>{{ formatNumber(totalRow.new_birth_eligible) }}</strong></td>
              <td><strong>{{ formatNumber(totalRow.adjusted_eligible) }}</strong></td>
              <td><strong>{{ formatNumber(totalRow.current_inventory) }}</strong></td>
              <td><strong>{{ formatNumber(totalRow.annual_dose_requirement) }}</strong></td>
              <td><strong>{{ formatNumber(totalRow.after_losses) }}</strong></td>
              <td><strong>{{ formatNumber(totalRow.after_buffer) }}</strong></td>
              <td><strong>{{ formatNumber(totalRow.monthly_demand) }}</strong></td>
              <td><strong>{{ formatNumber(totalRow.half_yearly_demand) }}</strong></td>
              <td><strong>{{ formatNumber(totalRow.annual_demand) }}</strong></td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Reports',
  data() {
    return {
      loading: false,
      loadingData: false,
      states: [],
      reports: [],
      selectedState: '',
      activeTab: 'FMD',
      tabs: ['FMD', 'Brucellosis', 'PPR', 'CSF', 'LSD', 'Total']
    }
  },
  computed: {
    filteredData() {
      if (!this.reports.length) return []

      let data = this.reports

      // Filter by State (coerce to number for comparison; option value may be string)
      if (this.selectedState) {
        const stateId = Number(this.selectedState)
        data = data.filter(r => Number(r.state_id) === stateId)
      }

      // Filter by Vaccine / Aggregate for Total
      if (this.activeTab === 'Total') {
        // Group by state and sum up columns
        const stateMap = {}
        data.forEach(r => {
          const stateId = r.state_id
          const stateName = (r.state && r.state.name) ? r.state.name : '-'
          if (!stateMap[stateId]) {
            stateMap[stateId] = {
              state_name: stateName,
              state_id: stateId,
              eligible_animals: 0,
              new_birth_eligible: 0,
              adjusted_eligible: 0,
              current_inventory: 0,
              annual_dose_requirement: 0,
              after_losses: 0,
              after_buffer: 0,
              monthly_demand: 0,
              half_yearly_demand: 0,
              annual_demand: 0
            }
          }
          const s = stateMap[stateId]
          s.eligible_animals += parseFloat(r.eligible_animals || 0)
          s.new_birth_eligible += parseFloat(r.new_birth_eligible || 0)
          s.adjusted_eligible += parseFloat(r.adjusted_eligible || 0)
          s.current_inventory += parseFloat(r.current_inventory || 0)
          s.annual_dose_requirement += parseFloat(r.annual_dose_requirement || 0)
          s.after_losses += parseFloat(r.after_losses || 0)
          s.after_buffer += parseFloat(r.after_buffer || 0)
          s.monthly_demand += parseFloat(r.monthly_demand || 0)
          s.half_yearly_demand += parseFloat(r.half_yearly_demand || 0)
          s.annual_demand += parseFloat(r.annual_demand || 0)
        })
        return Object.values(stateMap).sort((a, b) => a.state_name.localeCompare(b.state_name))
      } else {
        return data
          .filter(r => r.vaccine === this.activeTab)
          .map(r => ({
            ...r,
            state_name: (r.state && r.state.name) ? r.state.name : '-'
          }))
          .sort((a, b) => (a.state_name || '').localeCompare(b.state_name || ''))
      }
    },
    totalRow() {
      const total = {
        eligible_animals: 0,
        new_birth_eligible: 0,
        adjusted_eligible: 0,
        current_inventory: 0,
        annual_dose_requirement: 0,
        after_losses: 0,
        after_buffer: 0,
        monthly_demand: 0,
        half_yearly_demand: 0,
        annual_demand: 0
      }
      this.filteredData.forEach(row => {
        total.eligible_animals += parseFloat(row.eligible_animals || 0)
        total.new_birth_eligible += parseFloat(row.new_birth_eligible || 0)
        total.adjusted_eligible += parseFloat(row.adjusted_eligible || 0)
        total.current_inventory += parseFloat(row.current_inventory || 0)
        total.annual_dose_requirement += parseFloat(row.annual_dose_requirement || 0)
        total.after_losses += parseFloat(row.after_losses || 0)
        total.after_buffer += parseFloat(row.after_buffer || 0)
        total.monthly_demand += parseFloat(row.monthly_demand || 0)
        total.half_yearly_demand += parseFloat(row.half_yearly_demand || 0)
        total.annual_demand += parseFloat(row.annual_demand || 0)
      })
      return total
    }
  },
  mounted() {
    this.fetchStates()
    this.fetchReports()
    this.$root.$on('app-refresh', this.handleAppRefresh)
  },
  beforeDestroy() {
    this.$root.$off('app-refresh', this.handleAppRefresh)
  },
  methods: {
    formatNumber(val) {
      if (val === null || val === undefined) return '-'
      return Math.round(parseFloat(val)).toLocaleString()
    },
    fetchStates() {
      this.$http.secured.get('/states')
        .then(res => {
          this.states = (res.data && res.data.data) ? res.data.data : []
        })
        .catch(err => {
          console.error('Failed to fetch states', err)
          this.states = []
        })
    },
    fetchReports() {
      this.loadingData = true
      this.$http.secured.get('/reports')
        .then(res => {
          // Backend returns raw array (not wrapped in { data })
          this.reports = Array.isArray(res.data) ? res.data : (res.data && res.data.data) ? res.data.data : []
          this.loadingData = false
        })
        .catch(err => {
          console.error(err)
          this.loadingData = false
          this.$toast.error('Failed to load reports')
        })
    },
    handleAppRefresh() {
      this.refreshData()
    },
    refreshData() {
      this.loading = true
      this.$root.$emit('app-refreshing', true)
      this.$http.secured.post('/reports/refresh')
        .then(() => {
          this.$toast.success('Data refreshed successfully')
          this.fetchReports()
          this.loading = false
          this.$root.$emit('app-refreshing', false)
        })
        .catch(err => {
          console.error(err)
          this.$toast.error('Failed to refresh data')
          this.loading = false
          this.$root.$emit('app-refreshing', false)
        })
    },
    downloadExcel() {
      this.$toast.info('Excel download not implemented yet')
    }
  }
}
</script>

<style scoped>
.reports-page {
  padding: 24px;
}
.reports-container {
  background: #fff;
  border-radius: 8px;
  padding: 24px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.08);
}
.reports-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 24px;
}
.reports-title {
  margin: 0;
  font-size: 1.5rem;
  color: #333;
}
.header-actions {
  display: flex;
  gap: 12px;
}
.filters {
  margin-bottom: 20px;
}
.filter-group label {
  font-weight: 500;
  margin-right: 8px;
}
.filter-group select {
  padding: 6px 12px;
  border-radius: 4px;
  border: 1px solid #ccc;
}
.tabs {
  display: flex;
  gap: 4px;
  margin-bottom: 16px;
  border-bottom: 1px solid #ddd;
}
.tab-btn {
  padding: 10px 20px;
  border: none;
  background: none;
  cursor: pointer;
  font-size: 1rem;
  color: #666;
  border-bottom: 2px solid transparent;
}
.tab-btn.active {
  color: #1a73e8;
  border-bottom-color: #1a73e8;
  font-weight: 600;
}
.tab-btn:hover {
  background: #f5f5f5;
}
.table-responsive {
  overflow-x: auto;
}
.report-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.9rem;
}
.report-table th, .report-table td {
  padding: 10px 12px;
  border: 1px solid #eee;
  text-align: right;
}
.report-table th {
  background: #f9f9f9;
  font-weight: 600;
  text-align: center;
  color: #444;
}
.report-table td:first-child {
  text-align: left;
  font-weight: 500;
}
.summary-row {
  background-color: #f0f7ff;
}
.btn {
  padding: 8px 16px;
  border-radius: 4px;
  font-size: 0.9rem;
  cursor: pointer;
  border: none;
}
.btn-secondary {
  background: #1a73e8;
  color: #fff;
}
.btn-secondary:disabled {
  opacity: 0.7;
}
.btn-outline {
  background: #fff;
  border: 1px solid #ccc;
  color: #333;
}
.text-center {
  text-align: center;
}
</style>
