<template>
  <div class="livestock-page">
    <div class="livestock-container">
      <div class="livestock-header">
        <h1 class="livestock-title">Total Eligible Animals</h1>
        <p class="livestock-subtitle">Livestock population per state from form submissions. Use this to verify figures used in Reports.</p>
      </div>

      <div class="filters">
        <div class="filter-group">
          <label>Filter by State/UT:</label>
          <select v-model="selectedState" @change="fetchData">
            <option value="">All States</option>
            <option v-for="s in states" :key="s.id" :value="s.id">{{ s.name }}</option>
          </select>
        </div>
      </div>

      <div v-if="errorMessage" class="error-message">{{ errorMessage }}</div>

      <div class="table-responsive">
        <table class="livestock-table">
          <thead>
            <tr>
              <th>State/UT</th>
              <th>Cattle</th>
              <th>Buffalo</th>
              <th>Sheep + Goat</th>
              <th>Pig</th>
              <th>Total Eligible Animals</th>
            </tr>
          </thead>
          <tbody>
            <tr v-if="loading">
              <td colspan="6" class="text-center">Loading...</td>
            </tr>
            <tr v-else-if="!loading && summarizedData.length === 0">
              <td colspan="6" class="text-center empty-message">
                No livestock data yet. Submit forms from the Forms page; data here is aggregated from form submissions per state.
              </td>
            </tr>
            <tr v-for="(row, index) in summarizedData" :key="row.state_id || index">
              <td>{{ row.state_name }}</td>
              <td>{{ formatNumber(row.cattle) }}</td>
              <td>{{ formatNumber(row.buffalo) }}</td>
              <td>{{ formatNumber(row.sheep_goat) }}</td>
              <td>{{ formatNumber(row.pig) }}</td>
              <td>{{ formatNumber(row.total_eligible_animals) }}</td>
            </tr>
            <tr v-if="summarizedData.length > 0" class="summary-row">
              <td><strong>Total</strong></td>
              <td><strong>{{ formatNumber(totals.cattle) }}</strong></td>
              <td><strong>{{ formatNumber(totals.buffalo) }}</strong></td>
              <td><strong>{{ formatNumber(totals.sheep_goat) }}</strong></td>
              <td><strong>{{ formatNumber(totals.pig) }}</strong></td>
              <td><strong>{{ formatNumber(totals.total_eligible_animals) }}</strong></td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'LivestockSummary',
  data() {
    return {
      loading: false,
      errorMessage: '',
      states: [],
      summarizedData: [],
      selectedState: ''
    }
  },
  computed: {
    totals() {
      const t = { cattle: 0, buffalo: 0, sheep_goat: 0, pig: 0, total_eligible_animals: 0 }
      this.summarizedData.forEach(row => {
        t.cattle += parseFloat(row.cattle) || 0
        t.buffalo += parseFloat(row.buffalo) || 0
        t.sheep_goat += parseFloat(row.sheep_goat) || 0
        t.pig += parseFloat(row.pig) || 0
        t.total_eligible_animals += parseFloat(row.total_eligible_animals) || 0
      })
      return t
    }
  },
  mounted() {
    this.fetchStates()
    this.fetchData()
  },
  methods: {
    formatNumber(val) {
      if (val === null || val === undefined) return '0'
      return Math.round(parseFloat(val)).toLocaleString()
    },
    fetchStates() {
      this.$http.secured.get('/states')
        .then(res => {
          this.states = (res.data && res.data.data) ? res.data.data : []
        })
        .catch(() => {
          this.states = []
        })
    },
    fetchData() {
      this.loading = true
      this.errorMessage = ''
      const query = this.selectedState ? `?state_id=${this.selectedState}` : ''
      this.$http.secured.get(`/livestock_summaries${query}`)
        .then(res => {
          const data = res.data
          this.summarizedData = Array.isArray(data) ? data : []
          this.loading = false
        })
        .catch(err => {
          this.loading = false
          const msg = (err.response && err.response.data && err.response.data.error && err.response.data.error.message) || err.message || 'Failed to load livestock summary.'
          this.errorMessage = msg
          this.summarizedData = []
          if (this.$toast) this.$toast.error(msg)
        })
    }
  }
}
</script>

<style scoped>
.livestock-page {
  padding: 24px;
}
.livestock-container {
  background: #fff;
  border-radius: 8px;
  padding: 24px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.08);
}
.livestock-header {
  margin-bottom: 24px;
}
.livestock-title {
  margin: 0 0 8px 0;
  font-size: 1.5rem;
  color: #333;
}
.livestock-subtitle {
  margin: 0;
  color: #666;
  font-size: 0.9rem;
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
.error-message {
  color: #c00;
  margin-bottom: 16px;
  padding: 10px;
  background: #fff0f0;
  border-radius: 4px;
}
.table-responsive {
  overflow-x: auto;
}
.livestock-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.9rem;
}
.livestock-table th,
.livestock-table td {
  padding: 10px 12px;
  border: 1px solid #eee;
  text-align: right;
}
.livestock-table th {
  background: #f9f9f9;
  font-weight: 600;
  text-align: center;
  color: #444;
}
.livestock-table td:first-child {
  text-align: left;
  font-weight: 500;
}
.summary-row {
  background-color: #f0f7ff;
}
.text-center {
  text-align: center;
}
.empty-message {
  color: #666;
  padding: 24px;
  font-style: italic;
}
</style>
