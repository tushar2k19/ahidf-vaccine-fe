<template>
  <div class="content-page">
    <div class="content-page-bg" aria-hidden="true">
      <div class="content-page-bg-shape content-page-bg-shape-1"></div>
      <div class="content-page-bg-shape content-page-bg-shape-2"></div>
      <div class="content-page-bg-shape content-page-bg-shape-3"></div>
      <div class="content-page-bg-shape content-page-bg-shape-4"></div>
      <div class="content-page-bg-shape content-page-bg-shape-5"></div>
      <div class="content-page-bg-shape content-page-bg-shape-6"></div>
    </div>

    <div class="content-page-header">
      <div class="content-page-header-left">
        <h1 class="content-page-title">Total Eligible Animals</h1>
        <p class="content-page-subtitle">Livestock population per state from form submissions. Use this to verify figures used in Reports.</p>
      </div>
    </div>

    <div class="content-page-card">
      <div class="content-page-card-inner">
        <div class="content-filter-row">
          <label class="content-filter-label" for="livestock-state-filter">Filter by State/UT:</label>
          <select id="livestock-state-filter" v-model="selectedState" class="content-filter-select" @change="fetchData">
            <option value="">All States</option>
            <option v-for="s in states" :key="s.id" :value="s.id">{{ s.name }}</option>
          </select>
        </div>

        <div v-if="errorMessage" class="content-error">{{ errorMessage }}</div>

        <div class="content-table-wrap">
          <table class="content-table">
            <thead>
              <tr>
                <th class="col-state">State/UT</th>
                <th class="col-num">Cattle</th>
                <th class="col-num">Buffalo</th>
                <th class="col-num">Sheep + Goat</th>
                <th class="col-num">Pig</th>
                <th class="col-num">Total Eligible Animals</th>
              </tr>
            </thead>
            <tbody>
              <tr v-if="loading">
                <td colspan="6" class="no-data-cell">Loading...</td>
              </tr>
              <tr v-else-if="!loading && summarizedData.length === 0">
                <td colspan="6" class="no-data-cell empty-message">
                  No livestock data yet. Submit forms from the Forms page; data here is aggregated from form submissions per state.
                </td>
              </tr>
              <tr v-for="(row, index) in summarizedData" :key="row.state_id || index">
                <td class="col-state">{{ row.state_name }}</td>
                <td class="col-num">{{ formatNumber(row.cattle) }}</td>
                <td class="col-num">{{ formatNumber(row.buffalo) }}</td>
                <td class="col-num">{{ formatNumber(row.sheep_goat) }}</td>
                <td class="col-num">{{ formatNumber(row.pig) }}</td>
                <td class="col-num">{{ formatNumber(row.total_eligible_animals) }}</td>
              </tr>
              <tr v-if="summarizedData.length > 0" class="summary-row">
                <td class="col-state"><strong>Total</strong></td>
                <td class="col-num"><strong>{{ formatNumber(totals.cattle) }}</strong></td>
                <td class="col-num"><strong>{{ formatNumber(totals.buffalo) }}</strong></td>
                <td class="col-num"><strong>{{ formatNumber(totals.sheep_goat) }}</strong></td>
                <td class="col-num"><strong>{{ formatNumber(totals.pig) }}</strong></td>
                <td class="col-num"><strong>{{ formatNumber(totals.total_eligible_animals) }}</strong></td>
              </tr>
            </tbody>
          </table>
        </div>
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

