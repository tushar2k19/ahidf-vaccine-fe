<template>
  <div class="content-page" :class="{ 'export-menu-open': showExportMenu }">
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
        <h1 class="content-page-title">Vaccine Demand Reports</h1>
      </div>
      <div class="content-page-actions">
        <!-- <button type="button" class="btn-content-secondary" @click="refreshData" :disabled="loading">
          {{ loading ? 'Refreshing...' : 'Refresh Data' }}
        </button> -->
        <div class="export-wrap" v-click-outside="closeExportMenu">
          <button
            type="button"
            class="btn-content-outline"
            :class="{ active: showExportMenu }"
            @click="toggleExportMenu"
            aria-haspopup="true"
            :aria-expanded="showExportMenu"
          >
            Export
          </button>
          <div v-if="showExportMenu" class="export-menu" role="menu">
            <button type="button" class="export-menu-item" role="menuitem" @click="exportThisSection">
              This section
            </button>
            <button type="button" class="export-menu-item" role="menuitem" @click="exportComprehensive">
              Comprehensive
            </button>
          </div>
        </div>
      </div>
    </div>

    <div class="content-page-card">
      <div class="content-page-card-inner">
        <div class="content-filter-row">
          <label class="content-filter-label" for="reports-state-filter">Filter by State/UT:</label>
          <select id="reports-state-filter" v-model="selectedState" class="content-filter-select">
            <option value="">All States</option>
            <option v-for="s in states" :key="s.id" :value="s.id">{{ s.name }}</option>
          </select>
        </div>

        <div class="content-tabs">
          <button
            v-for="tab in tabs"
            :key="tab"
            type="button"
            :class="['content-tab-btn', { active: activeTab === tab }]"
            @click="activeTab = tab"
          >
            {{ tab }}
          </button>
        </div>

        <div class="content-table-wrap">
          <table class="content-table">
            <thead>
              <tr>
                <th class="col-state">State/UT</th>
                <th class="col-num">Eligible Animals</th>
                <th class="col-num">New Birth Eligible</th>
                <th class="col-num">Adjusted Eligible (Coverage)</th>
                <th class="col-num">Current Inventory</th>
                <th class="col-num">Annual Dose Req</th>
                <th class="col-num">After Losses</th>
                <th class="col-num">After Buffer & Campaign</th>
                <th class="col-num">Monthly Demand</th>
                <th class="col-num">Half-Yearly Demand</th>
                <th class="col-num">Annual Demand</th>
              </tr>
            </thead>
            <tbody>
              <tr v-if="loadingData">
                <td colspan="11" class="no-data-cell">Loading data...</td>
              </tr>
              <tr v-else-if="filteredData.length === 0">
                <td colspan="11" class="no-data-cell">No data available. Click "Refresh Data" to generate reports.</td>
              </tr>
              <tr v-for="(row, index) in filteredData" :key="index">
                <td class="col-state">{{ row.state_name }}</td>
                <td class="col-num">{{ formatNumber(row.eligible_animals) }}</td>
                <td class="col-num">{{ formatNumber(row.new_birth_eligible) }}</td>
                <td class="col-num">{{ formatNumber(row.adjusted_eligible) }}</td>
                <td class="col-num">{{ formatNumber(row.current_inventory) }}</td>
                <td class="col-num">{{ formatNumber(row.annual_dose_requirement) }}</td>
                <td class="col-num">{{ formatNumber(row.after_losses) }}</td>
                <td class="col-num">{{ formatNumber(row.after_buffer) }}</td>
                <td class="col-num">{{ formatNumber(row.monthly_demand) }}</td>
                <td class="col-num">{{ formatNumber(row.half_yearly_demand) }}</td>
                <td class="col-num">{{ formatNumber(row.annual_demand) }}</td>
              </tr>
              <tr v-if="filteredData.length > 0" class="summary-row">
                <td class="col-state"><strong>Total</strong></td>
                <td class="col-num"><strong>{{ formatNumber(totalRow.eligible_animals) }}</strong></td>
                <td class="col-num"><strong>{{ formatNumber(totalRow.new_birth_eligible) }}</strong></td>
                <td class="col-num"><strong>{{ formatNumber(totalRow.adjusted_eligible) }}</strong></td>
                <td class="col-num"><strong>{{ formatNumber(totalRow.current_inventory) }}</strong></td>
                <td class="col-num"><strong>{{ formatNumber(totalRow.annual_dose_requirement) }}</strong></td>
                <td class="col-num"><strong>{{ formatNumber(totalRow.after_losses) }}</strong></td>
                <td class="col-num"><strong>{{ formatNumber(totalRow.after_buffer) }}</strong></td>
                <td class="col-num"><strong>{{ formatNumber(totalRow.monthly_demand) }}</strong></td>
                <td class="col-num"><strong>{{ formatNumber(totalRow.half_yearly_demand) }}</strong></td>
                <td class="col-num"><strong>{{ formatNumber(totalRow.annual_demand) }}</strong></td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import * as XLSX from 'xlsx-js-style'
import clickOutside from '../directives/clickOutside'

// Header row style: black background, white text, bold, slightly larger font (xlsx-js-style format)
const HEADER_STYLE = {
  fill: {
    patternType: 'solid',
    fgColor: { rgb: '000000' }
  },
  font: {
    bold: true,
    color: { rgb: 'FFFFFF' },
    sz: 12
  }
}

// Column headers for Excel export (row 1). Order must match row data.
const EXPORT_HEADERS = [
  'State/UT',
  'Eligible Animals',
  'New Birth Eligible',
  'Adjusted Eligible (Coverage)',
  'Current Inventory',
  'Annual Dose Requirement',
  'After Losses',
  'After Buffer & Campaign',
  'Monthly Demand',
  'Half-Yearly Demand',
  'Annual Demand'
]

// Sheet names for comprehensive export (6 tabs: 5 vaccines + Total)
const COMPREHENSIVE_SHEETS = [
  { key: 'FMD', name: 'FMD Demand' },
  { key: 'Brucellosis', name: 'Brucellosis' },
  { key: 'PPR', name: 'PPR' },
  { key: 'CSF', name: 'CSF' },
  { key: 'LSD', name: 'LSD' },
  { key: 'Total', name: 'Total' }
]

export default {
  name: 'Reports',
  directives: { clickOutside },
  data() {
    return {
      loading: false,
      loadingData: false,
      states: [],
      reports: [],
      selectedState: '',
      activeTab: 'FMD',
      tabs: ['FMD', 'Brucellosis', 'PPR', 'CSF', 'LSD', 'Total'],
      showExportMenu: false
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
    toggleExportMenu() {
      this.showExportMenu = !this.showExportMenu
    },
    closeExportMenu() {
      this.showExportMenu = false
    },
    /**
     * Get rows and total for a given vaccine tab. Respects selectedState.
     * @param {string} vaccineKey - One of 'FMD' | 'Brucellosis' | 'PPR' | 'CSF' | 'LSD' | 'Total'
     * @returns {{ rows: Array, totalRow: Object }}
     */
    getSheetData(vaccineKey) {
      let data = this.reports
      if (this.selectedState) {
        const stateId = Number(this.selectedState)
        data = data.filter(r => Number(r.state_id) === stateId)
      }
      let rows
      if (vaccineKey === 'Total') {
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
        rows = Object.values(stateMap).sort((a, b) => a.state_name.localeCompare(b.state_name))
      } else {
        rows = data
          .filter(r => r.vaccine === vaccineKey)
          .map(r => ({
            ...r,
            state_name: (r.state && r.state.name) ? r.state.name : '-'
          }))
          .sort((a, b) => (a.state_name || '').localeCompare(b.state_name || ''))
      }
      const totalRow = {
        state_name: 'Total',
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
      rows.forEach(row => {
        totalRow.eligible_animals += parseFloat(row.eligible_animals || 0)
        totalRow.new_birth_eligible += parseFloat(row.new_birth_eligible || 0)
        totalRow.adjusted_eligible += parseFloat(row.adjusted_eligible || 0)
        totalRow.current_inventory += parseFloat(row.current_inventory || 0)
        totalRow.annual_dose_requirement += parseFloat(row.annual_dose_requirement || 0)
        totalRow.after_losses += parseFloat(row.after_losses || 0)
        totalRow.after_buffer += parseFloat(row.after_buffer || 0)
        totalRow.monthly_demand += parseFloat(row.monthly_demand || 0)
        totalRow.half_yearly_demand += parseFloat(row.half_yearly_demand || 0)
        totalRow.annual_demand += parseFloat(row.annual_demand || 0)
      })
      return { rows, totalRow }
    },
    /**
     * Build 2D array for one sheet: [headerRow, ...dataRows, totalRow].
     * Numbers are rounded for Excel (same as UI).
     */
    buildMatrixForSheet(rows, totalRow) {
      const matrix = [EXPORT_HEADERS.slice()]
      const num = (val) => {
        if (val === null || val === undefined) return ''
        return Math.round(parseFloat(val))
      }
      rows.forEach(row => {
        matrix.push([
          row.state_name || '',
          num(row.eligible_animals),
          num(row.new_birth_eligible),
          num(row.adjusted_eligible),
          num(row.current_inventory),
          num(row.annual_dose_requirement),
          num(row.after_losses),
          num(row.after_buffer),
          num(row.monthly_demand),
          num(row.half_yearly_demand),
          num(row.annual_demand)
        ])
      })
      if (rows.length > 0) {
        matrix.push([
          totalRow.state_name || 'Total',
          num(totalRow.eligible_animals),
          num(totalRow.new_birth_eligible),
          num(totalRow.adjusted_eligible),
          num(totalRow.current_inventory),
          num(totalRow.annual_dose_requirement),
          num(totalRow.after_losses),
          num(totalRow.after_buffer),
          num(totalRow.monthly_demand),
          num(totalRow.half_yearly_demand),
          num(totalRow.annual_demand)
        ])
      }
      return matrix
    },
    /** Set column widths on worksheet for readability (SheetJS / xlsx-js-style format) */
    setSheetColumnWidths(ws) {
      ws['!cols'] = [
        { wch: 18 },
        { wch: 14 },
        { wch: 16 },
        { wch: 22 },
        { wch: 16 },
        { wch: 20 },
        { wch: 12 },
        { wch: 20 },
        { wch: 14 },
        { wch: 18 },
        { wch: 14 }
      ]
    },
    /** Apply header style (black bg, white bold text, size 12) to row 1 of the worksheet */
    applyHeaderStyle(ws) {
      const numCols = EXPORT_HEADERS.length
      for (let c = 0; c < numCols; c++) {
        const ref = XLSX.utils.encode_cell({ r: 0, c })
        if (ws[ref]) {
          ws[ref].s = HEADER_STYLE
        }
      }
    },
    getExportDateStamp() {
      return new Date().toISOString().slice(0, 10)
    },
    exportThisSection() {
      this.closeExportMenu()
      const { rows, totalRow } = this.getSheetData(this.activeTab)
      const matrix = this.buildMatrixForSheet(rows, totalRow)
      const ws = XLSX.utils.aoa_to_sheet(matrix)
      this.setSheetColumnWidths(ws)
      this.applyHeaderStyle(ws)
      const wb = XLSX.utils.book_new()
      const sheetName = this.activeTab === 'FMD' ? 'FMD Demand' : this.activeTab
      XLSX.utils.book_append_sheet(wb, ws, sheetName)
      const filename = `Vaccine_Demand_${this.activeTab}_${this.getExportDateStamp()}.xlsx`
      XLSX.writeFile(wb, filename)
      this.$toast.success('Export downloaded')
    },
    exportComprehensive() {
      this.closeExportMenu()
      const wb = XLSX.utils.book_new()
      const dateStamp = this.getExportDateStamp()
      COMPREHENSIVE_SHEETS.forEach(({ key, name }) => {
        const { rows, totalRow } = this.getSheetData(key)
        const matrix = this.buildMatrixForSheet(rows, totalRow)
        const ws = XLSX.utils.aoa_to_sheet(matrix)
        this.setSheetColumnWidths(ws)
        this.applyHeaderStyle(ws)
        XLSX.utils.book_append_sheet(wb, ws, name)
      })
      const filename = `Vaccine_Demand_Comprehensive_${dateStamp}.xlsx`
      XLSX.writeFile(wb, filename)
      this.$toast.success('Comprehensive export downloaded')
    }
  }
}
</script>

<style scoped>
/* When export menu is open, raise header above the table card so dropdown is visible */
.export-menu-open .content-page-header {
  z-index: 100;
}
.export-wrap {
  position: relative;
  display: inline-block;
}
.export-menu {
  position: absolute;
  top: 100%;
  left: 0;
  margin-top: 4px;
  min-width: 160px;
  background: #fff;
  border: 1px solid rgba(226, 232, 240, 0.9);
  border-radius: 10px;
  box-shadow: 0 10px 30px -10px rgba(0, 0, 0, 0.15);
  z-index: 100;
  overflow: hidden;
}
.export-menu-item {
  display: block;
  width: 100%;
  padding: 10px 14px;
  text-align: left;
  border: none;
  background: none;
  font-size: 14px;
  color: #334155;
  cursor: pointer;
  transition: background 0.15s ease;
}
.export-menu-item:hover {
  background: #f1f5f9;
}
.export-menu-item:focus {
  outline: none;
  background: #e2e8f0;
}
</style>
