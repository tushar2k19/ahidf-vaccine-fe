<template>
  <div class="dashboard-page">
    <!-- ========== MAIN DASHBOARD CONTENT ========== -->
    <div class="dash-content">
      <!-- Page title row: heading left, filter button right -->
      <div class="dash-title-row">
        <div class="dash-title-left">
          <h1 class="dash-page-title">Vaccine Demand Dashboard</h1>
          <p class="dash-page-subtitle">Executive Analytics &amp; Insights</p>
        </div>
        <div class="dash-filter-wrap" v-click-outside="closeFilterPopover">
          <button
            type="button"
            class="dash-filter-btn"
            :class="{ active: filterPopoverOpen }"
            :aria-expanded="filterPopoverOpen"
            aria-label="Filters"
            @click="filterPopoverOpen = !filterPopoverOpen"
          >
            <svg class="dash-filter-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
              <path d="M4 6h16M4 12h10M4 18h6" stroke-linecap="round"/>
            </svg>
            <span class="dash-filter-label">{{ selectedStates.length > 0 ? `Filter (${selectedStates.length})` : 'Filter' }}</span>
          </button>
          <transition name="filter-popover">
            <div v-if="filterPopoverOpen" class="dash-filter-popover">
              <div class="filter-popover-header">
                <span class="filter-popover-label">State/UT</span>
                <button type="button" class="filter-popover-clear" @click="selectedStates = []">Clear all</button>
              </div>
              <div class="filter-popover-all">
                <label class="filter-checkbox-label">
                  <input
                    ref="allStatesCheckbox"
                    type="checkbox"
                    :checked="isAllStatesSelected"
                    :indeterminate.prop="isSomeStatesSelected"
                    @change="onAllStatesChange"
                  >
                  <span>All states</span>
                </label>
              </div>
              <div class="filter-popover-list">
                <label v-for="s in stateOptions" :key="s.id" class="filter-checkbox-label">
                  <input type="checkbox" :checked="selectedStates.includes(Number(s.id))" :value="s.id" @change="onStateToggle(s.id)">
                  <span>{{ s.name }}</span>
                </label>
              </div>
              <p v-if="selectedStates.length > 0" class="filter-popover-summary">{{ selectedStates.length }} state(s) selected</p>
            </div>
          </transition>
        </div>
      </div>

      <!-- Loading overlay -->
      <div v-if="loading" class="dash-loading">
        <div class="spinner"></div>
        <p>Loading dashboard data...</p>
      </div>

      <template v-else>
        <!-- ===== KPI METRICS ROW ===== -->
        <section class="metrics-row">
          <div class="kpi-card kpi-blue">
            <div class="kpi-top">
              <span class="kpi-label">Total Vaccine Demand</span>
              <span class="kpi-trend" aria-hidden="true">&#128200;</span>
            </div>
            <div class="kpi-value">{{ formatMillions(kpis.totalDemand) }}</div>
            <div class="kpi-unit">Units</div>
          </div>
          <div class="kpi-card kpi-purple">
            <div class="kpi-top">
              <span class="kpi-label">Avg FMD Demand</span>
              <span class="kpi-trend" aria-hidden="true">&#128202;</span>
            </div>
            <div class="kpi-value">{{ formatMillions(kpis.avgFmd) }}</div>
            <div class="kpi-unit">Per State</div>
          </div>
          <div class="kpi-card kpi-green">
            <div class="kpi-top">
              <span class="kpi-label">Avg Brucellosis</span>
              <span class="kpi-trend" aria-hidden="true">&#128202;</span>
            </div>
            <div class="kpi-value">{{ formatMillions(kpis.avgBrucellosis) }}</div>
            <div class="kpi-unit">Per State</div>
          </div>
          <div class="kpi-card kpi-orange">
            <div class="kpi-top">
              <span class="kpi-label">States/UTs</span>
              <span class="kpi-trend" aria-hidden="true">&#127961;</span>
            </div>
            <div class="kpi-value">{{ kpis.stateCount }}</div>
            <div class="kpi-unit">Regions</div>
          </div>
        </section>

        <!-- ===== CHARTS GRID ===== -->
        <section class="charts-grid">
          <!-- Left column -->
          <div class="charts-left">
            <DashboardCard title="Top 10 States by Total Demand" subtitle="Vaccine demand across different states">
              <div
                class="chart-wrapper chart-clickable"
                role="button"
                tabindex="0"
                @click="openChartModal('top10')"
                @keydown.enter.prevent="openChartModal('top10')"
                @keydown.space.prevent="openChartModal('top10')"
              >
                <BarChart
                  v-if="top10BarData.labels.length"
                  :chart-data="top10BarData"
                  :options="top10BarOptions"
                />
                <p v-else class="no-data">No data available</p>
                <span class="chart-zoom-hint">Click to zoom</span>
              </div>
            </DashboardCard>

            <DashboardCard title="Vaccine Distribution" subtitle="Demand breakdown by vaccine type">
              <div
                class="chart-wrapper chart-wrapper-pie chart-clickable"
                role="button"
                tabindex="0"
                @click="openChartModal('pie')"
                @keydown.enter.prevent="openChartModal('pie')"
                @keydown.space.prevent="openChartModal('pie')"
              >
                <PieChart
                  v-if="pieData.labels.length"
                  :chart-data="pieData"
                  :options="pieOptions"
                />
                <p v-else class="no-data">No data available</p>
                <span class="chart-zoom-hint">Click to zoom</span>
              </div>
            </DashboardCard>
          </div>

          <!-- Right column -->
          <div class="charts-right">
            <DashboardCard title="Vaccine Demand Breakdown by State" subtitle="Detailed breakdown of vaccine types per state">
              <div
                class="chart-wrapper chart-wrapper-tall chart-clickable"
                role="button"
                tabindex="0"
                @click="openChartModal('stacked')"
                @keydown.enter.prevent="openChartModal('stacked')"
                @keydown.space.prevent="openChartModal('stacked')"
              >
                <BarChart
                  v-if="stackedBarData.labels.length"
                  :chart-data="stackedBarData"
                  :options="stackedBarOptions"
                />
                <p v-else class="no-data">No data available</p>
                <span class="chart-zoom-hint">Click to zoom</span>
              </div>
            </DashboardCard>
          </div>
        </section>

        <!-- ===== CHART ZOOM MODAL ===== -->
        <div
          v-if="chartModal"
          ref="chartModalOverlay"
          class="chart-modal-overlay"
          role="dialog"
          aria-modal="true"
          :aria-label="chartModalTitle"
          tabindex="-1"
          @click.self="closeChartModal"
        >
          <div class="chart-modal-box" @click.stop>
            <div class="chart-modal-header">
              <h2 class="chart-modal-title">{{ chartModalTitle }}</h2>
              <button
                type="button"
                class="chart-modal-close"
                aria-label="Close"
                @click="closeChartModal"
              >
                &times;
              </button>
            </div>
            <div class="chart-modal-body">
              <!-- Top 10 Bar (key + modalChartReady ensure crisp render at correct size) -->
              <div v-if="chartModal === 'top10' && modalChartReady && top10BarDataModal.labels.length" class="chart-modal-chart">
                <BarChart
                  :key="'modal-top10'"
                  :chart-data="top10BarDataModal"
                  :options="top10BarOptionsModal"
                />
              </div>
              <!-- Pie -->
              <div v-else-if="chartModal === 'pie' && modalChartReady && pieData.labels.length" class="chart-modal-chart">
                <PieChart
                  :key="'modal-pie'"
                  :chart-data="pieData"
                  :options="pieOptionsModal"
                />
              </div>
              <!-- Stacked Bar -->
              <div v-else-if="chartModal === 'stacked' && modalChartReady && stackedBarDataModal.labels.length" class="chart-modal-chart">
                <BarChart
                  :key="'modal-stacked'"
                  :chart-data="stackedBarDataModal"
                  :options="stackedBarOptionsModal"
                />
              </div>
            </div>
          </div>
        </div>

        <!-- ===== DATA TABLES ===== -->
        <section class="tables-section">
          <DashboardCard
            title="Detailed Data Table"
            subtitle="Top 10 states/UTs with vaccine demand details"
            :scrollable="true"
            :fixedHeight="true"
          >
            <table class="data-table">
              <thead>
                <tr>
                  <th class="col-state">State/UT</th>
                  <th class="col-num">FMD</th>
                  <th class="col-num">Brucellosis</th>
                  <th class="col-num">PPR</th>
                  <th class="col-num">CSF</th>
                  <th class="col-num">LSD</th>
                  <th class="col-num col-total">Total</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="(row, i) in top10States" :key="'top-' + i">
                  <td class="col-state">{{ row.stateName }}</td>
                  <td class="col-num">{{ formatTableNum(row.fmd) }}</td>
                  <td class="col-num">{{ formatTableNum(row.brucellosis) }}</td>
                  <td class="col-num">{{ formatTableNum(row.ppr) }}</td>
                  <td class="col-num">{{ formatTableNum(row.csf) }}</td>
                  <td class="col-num">{{ formatTableNum(row.lsd) }}</td>
                  <td class="col-num col-total">{{ formatTableNum(row.total) }}</td>
                </tr>
                <tr v-if="top10States.length === 0">
                  <td colspan="7" class="no-data-cell">No data available</td>
                </tr>
              </tbody>
            </table>
          </DashboardCard>

          <DashboardCard
            title="Detailed Data Table (Bottom 10)"
            subtitle="Bottom 10 states/UTs with vaccine demand details"
            :scrollable="true"
            :fixedHeight="true"
          >
            <table class="data-table">
              <thead>
                <tr>
                  <th class="col-state">State/UT</th>
                  <th class="col-num">FMD</th>
                  <th class="col-num">Brucellosis</th>
                  <th class="col-num">PPR</th>
                  <th class="col-num">CSF</th>
                  <th class="col-num">LSD</th>
                  <th class="col-num col-total">Total</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="(row, i) in bottom10States" :key="'bot-' + i">
                  <td class="col-state">{{ row.stateName }}</td>
                  <td class="col-num">{{ formatTableNum(row.fmd) }}</td>
                  <td class="col-num">{{ formatTableNum(row.brucellosis) }}</td>
                  <td class="col-num">{{ formatTableNum(row.ppr) }}</td>
                  <td class="col-num">{{ formatTableNum(row.csf) }}</td>
                  <td class="col-num">{{ formatTableNum(row.lsd) }}</td>
                  <td class="col-num col-total">{{ formatTableNum(row.total) }}</td>
                </tr>
                <tr v-if="bottom10States.length === 0">
                  <td colspan="7" class="no-data-cell">No data available</td>
                </tr>
              </tbody>
            </table>
          </DashboardCard>
        </section>

        <!-- ===== ADDITIONAL METRICS ROW ===== -->
        <section class="extra-metrics">
          <DashboardCard
            :title="selectedStates.length > 0 ? (selectedStates.length === 1 ? 'Vaccine Demand (Selected State)' : 'Vaccine Demand (Selected States)') : 'Vaccine-wise National Demand'"
            subtitle="Total demand per vaccine for current view"
          >
            <div class="vaccine-pills">
              <div class="vaccine-pill pill-fmd">
                <span class="pill-label">FMD</span>
                <span class="pill-value">{{ formatMillions(filteredVaccineTotals.fmd) }}</span>
              </div>
              <div class="vaccine-pill pill-brucellosis">
                <span class="pill-label">Brucellosis</span>
                <span class="pill-value">{{ formatMillions(filteredVaccineTotals.brucellosis) }}</span>
              </div>
              <div class="vaccine-pill pill-ppr">
                <span class="pill-label">PPR</span>
                <span class="pill-value">{{ formatMillions(filteredVaccineTotals.ppr) }}</span>
              </div>
              <div class="vaccine-pill pill-csf">
                <span class="pill-label">CSF</span>
                <span class="pill-value">{{ formatMillions(filteredVaccineTotals.csf) }}</span>
              </div>
              <div class="vaccine-pill pill-lsd">
                <span class="pill-label">LSD</span>
                <span class="pill-value">{{ formatMillions(filteredVaccineTotals.lsd) }}</span>
              </div>
            </div>
          </DashboardCard>

          <DashboardCard title="Coverage Overview" subtitle="Average demand metrics per state">
            <div class="coverage-grid">
              <div class="coverage-item">
                <span class="coverage-label">Avg PPR / State</span>
                <span class="coverage-value">{{ formatMillions(coverageKpis.avgPpr) }}</span>
              </div>
              <div class="coverage-item">
                <span class="coverage-label">Avg CSF / State</span>
                <span class="coverage-value">{{ formatMillions(coverageKpis.avgCsf) }}</span>
              </div>
              <div class="coverage-item">
                <span class="coverage-label">Avg LSD / State</span>
                <span class="coverage-value">{{ formatMillions(coverageKpis.avgLsd) }}</span>
              </div>
              <div class="coverage-item">
                <span class="coverage-label">Avg Total / State</span>
                <span class="coverage-value">{{ formatMillions(coverageKpis.avgTotal) }}</span>
              </div>
            </div>
          </DashboardCard>
        </section>
      </template>
    </div>
  </div>
</template>

<script>
import DashboardCard from './dashboard/DashboardCard.vue'
import BarChart from './dashboard/BarChart.vue'
import PieChart from './dashboard/PieChart.vue'
import clickOutside from '../directives/clickOutside'

// Vaccine color palette (consistent across all charts)
// Vaccine color palette: FMD=blue, Brucellosis=purple, PPR=green, CSF=amber, LSD=red
const VACCINE_COLORS = {
  fmd: '#3b82f6',
  brucellosis: '#8b5cf6',
  ppr: '#10b981',
  csf: '#f59e0b',
  lsd: '#ef4444'
}

// Abbreviated labels for modal charts (avoids long names breaking mobile). Full name shown in tooltip.
const STATE_NAME_ABBREV = {
  'Andaman & Nicobar Islands': 'A. & N. Islands',
  'Andaman and Nicobar Islands': 'A. & N. Islands',
  'Dadra & Nagar Haveli': 'D. & N. Haveli',
  'Dadra and Nagar Haveli': 'D. & N. Haveli',
  'Dadra & Nagar Haveli and Daman & Diu': 'DNH & Daman & Diu',
  'Daman & Diu': 'Daman & Diu',
  'Arunachal Pradesh': 'Arunachal Pr.',
  'Himachal Pradesh': 'Himachal Pr.',
  'Jammu & Kashmir': 'J. & Kashmir',
  'Jammu and Kashmir': 'J. & Kashmir',
  'Ladakh': 'Ladakh',
  'Madhya Pradesh': 'M. Pradesh',
  'Uttar Pradesh': 'U. Pradesh',
  'West Bengal': 'W. Bengal'
}

export default {
  name: 'Dashboard',
  components: { DashboardCard, BarChart, PieChart },
  directives: { clickOutside },

  data () {
    return {
      loading: false,
      refreshing: false,
      reports: [],
      states: [],
      selectedStates: [],
      filterPopoverOpen: false,
      chartModal: null,
      modalChartReady: false
    }
  },

  computed: {
    /* ---- State dropdown options ---- */
    stateOptions () {
      return this.states
    },
    isAllStatesSelected () {
      const n = this.selectedStates.length
      const total = this.stateOptions.length
      return n === 0 || (total > 0 && n === total)
    },
    isSomeStatesSelected () {
      const n = this.selectedStates.length
      const total = this.stateOptions.length
      return n > 0 && n < total
    },

    /* ---- State-wise totals: { stateId, stateName, fmd, brucellosis, ppr, csf, lsd, total } ---- */
    stateTotals () {
      const map = {}
      this.reports.forEach(r => {
        const sid = r.state_id
        const sname = (r.state && r.state.name) ? r.state.name : 'Unknown'
        if (!map[sid]) {
          map[sid] = { stateId: sid, stateName: sname, fmd: 0, brucellosis: 0, ppr: 0, csf: 0, lsd: 0, total: 0 }
        }
        const val = parseFloat(r.annual_demand) || 0
        const vac = (r.vaccine || '').toLowerCase()
        if (vac === 'fmd') map[sid].fmd += val
        else if (vac === 'brucellosis') map[sid].brucellosis += val
        else if (vac === 'ppr') map[sid].ppr += val
        else if (vac === 'csf') map[sid].csf += val
        else if (vac === 'lsd') map[sid].lsd += val
        map[sid].total += val
      })
      return Object.values(map)
    },

    /* ---- Filtered state totals (by selected states; empty = all) ---- */
    filteredStateTotals () {
      if (!this.selectedStates || this.selectedStates.length === 0) return this.stateTotals
      const ids = this.selectedStates.map(id => Number(id))
      return this.stateTotals.filter(s => ids.includes(Number(s.stateId)))
    },

    /* ---- Sorted by total desc ---- */
    sortedByDemandDesc () {
      return [...this.filteredStateTotals].sort((a, b) => b.total - a.total)
    },

    /* ---- Top 10 states ---- */
    top10States () {
      return this.sortedByDemandDesc.slice(0, 10)
    },

    /* ---- Bottom 10 states ---- */
    bottom10States () {
      return [...this.filteredStateTotals].sort((a, b) => a.total - b.total).slice(0, 10)
    },

    /* ---- KPIs ---- */
    kpis () {
      const st = this.stateTotals // always use unfiltered for KPIs
      const count = st.length || 1
      let totalDemand = 0; let totalFmd = 0; let totalBruc = 0; let totalPpr = 0; let totalCsf = 0; let totalLsd = 0; let totalAll = 0
      st.forEach(s => {
        totalDemand += s.total
        totalFmd += s.fmd
        totalBruc += s.brucellosis
        totalPpr += s.ppr
        totalCsf += s.csf
        totalLsd += s.lsd
        totalAll += s.total
      })
      return {
        totalDemand,
        avgFmd: totalFmd / count,
        avgBrucellosis: totalBruc / count,
        avgPpr: totalPpr / count,
        avgCsf: totalCsf / count,
        avgLsd: totalLsd / count,
        avgTotal: totalAll / count,
        stateCount: st.length
      }
    },

    /* ---- Vaccine national totals (for extra metrics) ---- */
    vaccineNationalTotals () {
      const st = this.stateTotals
      let fmd = 0; let brucellosis = 0; let ppr = 0; let csf = 0; let lsd = 0
      st.forEach(s => { fmd += s.fmd; brucellosis += s.brucellosis; ppr += s.ppr; csf += s.csf; lsd += s.lsd })
      return { fmd, brucellosis, ppr, csf, lsd }
    },

    /* ---- Vaccine totals for filtered states (used by pie chart and pills when filter is on) ---- */
    filteredVaccineTotals () {
      const st = this.filteredStateTotals
      let fmd = 0; let brucellosis = 0; let ppr = 0; let csf = 0; let lsd = 0
      st.forEach(s => { fmd += s.fmd; brucellosis += s.brucellosis; ppr += s.ppr; csf += s.csf; lsd += s.lsd })
      return { fmd, brucellosis, ppr, csf, lsd }
    },

    /* ---- Vaccine distribution percentages (national, unfiltered) ---- */
    vaccineDistribution () {
      const vt = this.vaccineNationalTotals
      const grand = vt.fmd + vt.brucellosis + vt.ppr + vt.csf + vt.lsd
      if (!grand) return { fmd: 0, brucellosis: 0, ppr: 0, csf: 0, lsd: 0 }
      return {
        fmd: (vt.fmd / grand * 100),
        brucellosis: (vt.brucellosis / grand * 100),
        ppr: (vt.ppr / grand * 100),
        csf: (vt.csf / grand * 100),
        lsd: (vt.lsd / grand * 100)
      }
    },

    /* ---- Vaccine distribution for filtered states (used by pie chart so it responds to state filter) ---- */
    filteredVaccineDistribution () {
      const vt = this.filteredVaccineTotals
      const grand = vt.fmd + vt.brucellosis + vt.ppr + vt.csf + vt.lsd
      if (!grand) return { fmd: 0, brucellosis: 0, ppr: 0, csf: 0, lsd: 0 }
      return {
        fmd: (vt.fmd / grand * 100),
        brucellosis: (vt.brucellosis / grand * 100),
        ppr: (vt.ppr / grand * 100),
        csf: (vt.csf / grand * 100),
        lsd: (vt.lsd / grand * 100)
      }
    },

    /* ---- Coverage Overview KPIs: averages over filtered states (so they change when a state is selected) ---- */
    coverageKpis () {
      const st = this.filteredStateTotals
      const count = st.length || 1
      let totalPpr = 0; let totalCsf = 0; let totalLsd = 0; let totalAll = 0
      st.forEach(s => {
        totalPpr += s.ppr
        totalCsf += s.csf
        totalLsd += s.lsd
        totalAll += s.total
      })
      return {
        avgPpr: totalPpr / count,
        avgCsf: totalCsf / count,
        avgLsd: totalLsd / count,
        avgTotal: totalAll / count
      }
    },

    /* ======== CHART DATA ======== */

    /* -- Top 10 bar chart -- */
    top10BarData () {
      const rows = this.top10States
      return {
        labels: rows.map(r => r.stateName),
        datasets: [{
          label: 'Total Demand',
          data: rows.map(r => r.total),
          backgroundColor: '#3b82f6',
          borderColor: '#2563eb',
          borderWidth: 1,
          borderRadius: 4,
          barPercentage: 0.7
        }]
      }
    },
    /* -- Modal: same chart data but abbreviated labels (avoids long names breaking mobile). Tooltip shows full name. -- */
    top10BarDataModal () {
      const rows = this.top10States
      return {
        labels: rows.map(r => this.abbreviateStateName(r.stateName)),
        datasets: [{
          label: 'Total Demand',
          data: rows.map(r => r.total),
          backgroundColor: '#3b82f6',
          borderColor: '#2563eb',
          borderWidth: 1,
          borderRadius: 4,
          barPercentage: 0.7
        }]
      }
    },
    top10BarOptions () {
      return {
        responsive: true,
        maintainAspectRatio: false,
        layout: { padding: { top: 8, right: 12, bottom: 24, left: 8 } },
        legend: { display: false },
        tooltips: {
          backgroundColor: 'rgba(30,41,59,0.95)',
          titleFontColor: '#fff',
          bodyFontColor: '#e2e8f0',
          cornerRadius: 8,
          callbacks: {
            label: function (item) {
              return 'Demand: ' + Number(item.yLabel).toLocaleString()
            }
          }
        },
        scales: {
          xAxes: [{
            gridLines: { display: false },
            ticks: { fontColor: '#64748b', fontSize: 11, maxRotation: 45, minRotation: 25 }
          }],
          yAxes: [{
            gridLines: { color: '#f1f5f9', zeroLineColor: '#e2e8f0' },
            ticks: {
              fontColor: '#64748b',
              fontSize: 11,
              beginAtZero: true,
              callback: function (v) {
                if (v >= 1e6) return (v / 1e6).toFixed(1) + 'M'
                if (v >= 1e3) return (v / 1e3).toFixed(0) + 'K'
                return v
              }
            }
          }]
        },
        animation: { duration: 800, easing: 'easeOutQuart' }
      }
    },

    /* -- Pie chart (uses filtered distribution so it responds to state filter) -- */
    pieData () {
      const vd = this.filteredVaccineDistribution
      return {
        labels: ['FMD', 'Brucellosis', 'PPR', 'CSF', 'LSD'],
        datasets: [{
          data: [vd.fmd, vd.brucellosis, vd.ppr, vd.csf, vd.lsd],
          backgroundColor: [
            VACCINE_COLORS.fmd,
            VACCINE_COLORS.brucellosis,
            VACCINE_COLORS.ppr,
            VACCINE_COLORS.csf,
            VACCINE_COLORS.lsd
          ],
          borderWidth: 2,
          borderColor: '#ffffff'
        }]
      }
    },
    pieOptions () {
      return {
        responsive: true,
        maintainAspectRatio: false,
        layout: { padding: { top: 12, right: 12, bottom: 8, left: 12 } },
        legend: {
          position: 'bottom',
          labels: { fontColor: '#475569', fontSize: 12, padding: 16, usePointStyle: true }
        },
        tooltips: {
          backgroundColor: 'rgba(30,41,59,0.95)',
          titleFontColor: '#fff',
          bodyFontColor: '#e2e8f0',
          cornerRadius: 8,
          callbacks: {
            label: function (item, data) {
              var label = data.labels[item.index] || ''
              var val = data.datasets[0].data[item.index] || 0
              return label + ': ' + val.toFixed(1) + '%'
            }
          }
        },
        animation: { animateRotate: true, duration: 900 }
      }
    },

    /* -- Stacked bar chart (breakdown by state) -- */
    stackedBarData () {
      const rows = this.top10States
      return {
        labels: rows.map(r => r.stateName),
        datasets: [
          {
            label: 'FMD',
            data: rows.map(r => r.fmd),
            backgroundColor: VACCINE_COLORS.fmd,
            borderWidth: 0
          },
          {
            label: 'Brucellosis',
            data: rows.map(r => r.brucellosis),
            backgroundColor: VACCINE_COLORS.brucellosis,
            borderWidth: 0
          },
          {
            label: 'PPR',
            data: rows.map(r => r.ppr),
            backgroundColor: VACCINE_COLORS.ppr,
            borderWidth: 0
          },
          {
            label: 'CSF',
            data: rows.map(r => r.csf),
            backgroundColor: VACCINE_COLORS.csf,
            borderWidth: 0
          },
          {
            label: 'LSD',
            data: rows.map(r => r.lsd),
            backgroundColor: VACCINE_COLORS.lsd,
            borderWidth: 0
          }
        ]
      }
    },
    /* -- Modal: same stacked data but abbreviated labels. Tooltip shows full state name. -- */
    stackedBarDataModal () {
      const rows = this.top10States
      return {
        labels: rows.map(r => this.abbreviateStateName(r.stateName)),
        datasets: [
          {
            label: 'FMD',
            data: rows.map(r => r.fmd),
            backgroundColor: VACCINE_COLORS.fmd,
            borderWidth: 0
          },
          {
            label: 'Brucellosis',
            data: rows.map(r => r.brucellosis),
            backgroundColor: VACCINE_COLORS.brucellosis,
            borderWidth: 0
          },
          {
            label: 'PPR',
            data: rows.map(r => r.ppr),
            backgroundColor: VACCINE_COLORS.ppr,
            borderWidth: 0
          },
          {
            label: 'CSF',
            data: rows.map(r => r.csf),
            backgroundColor: VACCINE_COLORS.csf,
            borderWidth: 0
          },
          {
            label: 'LSD',
            data: rows.map(r => r.lsd),
            backgroundColor: VACCINE_COLORS.lsd,
            borderWidth: 0
          }
        ]
      }
    },
    stackedBarOptions () {
      return {
        responsive: true,
        maintainAspectRatio: false,
        legend: {
          position: 'bottom',
          labels: { fontColor: '#475569', fontSize: 12, padding: 16, usePointStyle: true }
        },
        tooltips: {
          mode: 'index',
          intersect: false,
          backgroundColor: 'rgba(30,41,59,0.95)',
          titleFontColor: '#fff',
          bodyFontColor: '#e2e8f0',
          cornerRadius: 8,
          callbacks: {
            label: function (item, data) {
              var label = data.datasets[item.datasetIndex].label || ''
              return label + ': ' + Number(item.yLabel).toLocaleString()
            }
          }
        },
        scales: {
          xAxes: [{
            stacked: true,
            gridLines: { display: false },
            ticks: { fontColor: '#64748b', fontSize: 11, maxRotation: 45, minRotation: 25 }
          }],
          yAxes: [{
            stacked: true,
            gridLines: { color: '#f1f5f9', zeroLineColor: '#e2e8f0' },
            ticks: {
              fontColor: '#64748b',
              fontSize: 11,
              beginAtZero: true,
              callback: function (v) {
                if (v >= 1e6) return (v / 1e6).toFixed(1) + 'M'
                if (v >= 1e3) return (v / 1e3).toFixed(0) + 'K'
                return v
              }
            }
          }]
        },
        animation: { duration: 800, easing: 'easeOutQuart' }
      }
    },

    /* ---- Modal chart options (larger fonts for readability in popup) ---- */
    chartModalTitle () {
      if (this.chartModal === 'top10') return 'Top 10 States by Total Demand'
      if (this.chartModal === 'pie') return 'Vaccine Distribution'
      if (this.chartModal === 'stacked') return 'Vaccine Demand Breakdown by State'
      return 'Chart'
    },
    top10BarOptionsModal () {
      const dpr = typeof window !== 'undefined' ? (window.devicePixelRatio || 2) : 2
      return {
        responsive: true,
        maintainAspectRatio: false,
        devicePixelRatio: dpr,
        layout: { padding: { top: 12, right: 16, bottom: 32, left: 12 } },
        legend: { display: false },
        tooltips: {
          backgroundColor: 'rgba(30,41,59,0.95)',
          titleFontSize: 15,
          bodyFontSize: 14,
          titleFontColor: '#fff',
          bodyFontColor: '#e2e8f0',
          cornerRadius: 8,
          callbacks: {
            title: (tooltipItems, data) => {
              const idx = tooltipItems[0] && tooltipItems[0].index
              const state = this.top10States[idx]
              return state && state.stateName ? [state.stateName] : (data.labels && data.labels[idx] ? [data.labels[idx]] : [])
            },
            label: function (item) {
              return 'Demand: ' + Number(item.yLabel).toLocaleString()
            }
          }
        },
        scales: {
          xAxes: [{
            gridLines: { display: false },
            ticks: { fontColor: '#475569', fontSize: 20, maxRotation: 45, minRotation: 25 }
          }],
          yAxes: [{
            gridLines: { color: '#e2e8f0', zeroLineColor: '#cbd5e1' },
            ticks: {
              fontColor: '#475569',
              fontSize: 20,
              beginAtZero: true,
              callback: function (v) {
                if (v >= 1e6) return (v / 1e6).toFixed(1) + 'M'
                if (v >= 1e3) return (v / 1e3).toFixed(0) + 'K'
                return v
              }
            }
          }]
        },
        animation: { duration: 400, easing: 'easeOutQuart' }
      }
    },
    pieOptionsModal () {
      const dpr = typeof window !== 'undefined' ? (window.devicePixelRatio || 2) : 2
      return {
        responsive: true,
        maintainAspectRatio: false,
        devicePixelRatio: dpr,
        layout: { padding: { top: 16, right: 16, bottom: 12, left: 16 } },
        legend: {
          position: 'bottom',
          labels: { fontColor: '#475569', fontSize: 22, padding: 24, usePointStyle: true }
        },
        tooltips: {
          backgroundColor: 'rgba(30,41,59,0.95)',
          titleFontSize: 15,
          bodyFontSize: 14,
          titleFontColor: '#fff',
          bodyFontColor: '#e2e8f0',
          cornerRadius: 8,
          callbacks: {
            label: function (item, data) {
              var label = data.labels[item.index] || ''
              var val = data.datasets[0].data[item.index] || 0
              return label + ': ' + val.toFixed(1) + '%'
            }
          }
        },
        animation: { animateRotate: true, duration: 500 }
      }
    },
    stackedBarOptionsModal () {
      const dpr = typeof window !== 'undefined' ? (window.devicePixelRatio || 2) : 2
      return {
        responsive: true,
        maintainAspectRatio: false,
        devicePixelRatio: dpr,
        legend: {
          position: 'bottom',
          labels: { fontColor: '#475569', fontSize: 22, padding: 24, usePointStyle: true }
        },
        tooltips: {
          mode: 'index',
          intersect: false,
          titleFontSize: 15,
          bodyFontSize: 14,
          backgroundColor: 'rgba(30,41,59,0.95)',
          titleFontColor: '#fff',
          bodyFontColor: '#e2e8f0',
          cornerRadius: 8,
          callbacks: {
            title: (tooltipItems, data) => {
              const idx = tooltipItems[0] && tooltipItems[0].index
              const state = this.top10States[idx]
              return state && state.stateName ? [state.stateName] : (data.labels && data.labels[idx] ? [data.labels[idx]] : [])
            },
            label: function (item, data) {
              var label = data.datasets[item.datasetIndex].label || ''
              return label + ': ' + Number(item.yLabel).toLocaleString()
            }
          }
        },
        scales: {
          xAxes: [{
            stacked: true,
            gridLines: { display: false },
            ticks: { fontColor: '#475569', fontSize: 20, maxRotation: 45, minRotation: 25 }
          }],
          yAxes: [{
            stacked: true,
            gridLines: { color: '#e2e8f0', zeroLineColor: '#cbd5e1' },
            ticks: {
              fontColor: '#475569',
              fontSize: 20,
              beginAtZero: true,
              callback: function (v) {
                if (v >= 1e6) return (v / 1e6).toFixed(1) + 'M'
                if (v >= 1e3) return (v / 1e3).toFixed(0) + 'K'
                return v
              }
            }
          }]
        },
        animation: { duration: 400, easing: 'easeOutQuart' }
      }
    }
  },

  watch: {
    chartModal (val) {
      if (val) {
        document.body.style.overflow = 'hidden'
        this.modalChartReady = false
        this.$nextTick(() => {
          requestAnimationFrame(() => {
            this.modalChartReady = true
          })
        })
      } else {
        document.body.style.overflow = ''
        this.modalChartReady = false
      }
    }
  },
  mounted () {
    this.fetchData()
    this._onEscape = (e) => {
      if (e.key === 'Escape' && this.chartModal) this.closeChartModal()
    }
    document.addEventListener('keydown', this._onEscape)
    this.$root.$on('app-refresh', this.handleAppRefresh)
  },
  beforeDestroy () {
    document.body.style.overflow = ''
    document.removeEventListener('keydown', this._onEscape)
    this.$root.$off('app-refresh', this.handleAppRefresh)
  },

  methods: {
    /* Abbreviate long state names for modal charts (axis labels). Full name shown in tooltip on bar hover. */
    abbreviateStateName (name) {
      if (!name || typeof name !== 'string') return name || ''
      const trimmed = name.trim()
      if (STATE_NAME_ABBREV[trimmed]) return STATE_NAME_ABBREV[trimmed]
      if (trimmed.length <= 14) return trimmed
      return trimmed.slice(0, 12) + '..'
    },

    /* ---- Formatting helpers ---- */
    formatMillions (val) {
      if (val === null || val === undefined || isNaN(val)) return '0'
      if (Math.abs(val) >= 1e6) return (val / 1e6).toFixed(2) + 'M'
      if (Math.abs(val) >= 1e3) return (val / 1e3).toFixed(2) + 'K'
      return val.toFixed(2)
    },
    formatTableNum (val) {
      if (val === null || val === undefined || isNaN(val)) return '-'
      if (Math.abs(val) >= 1e6) return (val / 1e6).toFixed(2) + 'M'
      if (Math.abs(val) >= 1e3) return (val / 1e3).toFixed(2) + 'K'
      return parseFloat(val).toLocaleString(undefined, { maximumFractionDigits: 2 })
    },

    openChartModal (key) {
      this.chartModal = key
      this.$nextTick(() => {
        const overlay = this.$refs.chartModalOverlay
        const closeBtn = this.$el && this.$el.querySelector('.chart-modal-close')
        if (overlay) overlay.focus()
        if (closeBtn) closeBtn.focus()
      })
    },
    closeChartModal () {
      this.chartModal = null
    },
    closeFilterPopover () {
      this.filterPopoverOpen = false
    },
    onAllStatesChange (e) {
      this.selectedStates = e.target.checked ? [] : this.stateOptions.map(s => Number(s.id))
    },
    onStateToggle (stateId) {
      const id = Number(stateId)
      const idx = this.selectedStates.indexOf(id)
      if (idx === -1) {
        this.selectedStates = [...this.selectedStates, id]
      } else {
        this.selectedStates = this.selectedStates.filter(x => x !== id)
      }
    },

    /* ---- Data fetching ---- */
    fetchData () {
      this.loading = true
      Promise.all([
        this.$http.secured.get('/reports'),
        this.$http.secured.get('/states')
      ]).then(([reportsRes, statesRes]) => {
        this.reports = Array.isArray(reportsRes.data) ? reportsRes.data : (reportsRes.data && reportsRes.data.data) ? reportsRes.data.data : []
        this.states = (statesRes.data && statesRes.data.data) ? statesRes.data.data : Array.isArray(statesRes.data) ? statesRes.data : []
        this.loading = false
      }).catch(err => {
        console.error('Dashboard fetch error:', err)
        this.loading = false
        if (this.$toast) this.$toast.error('Failed to load dashboard data')
      })
    },

    handleAppRefresh () {
      this.refreshData()
    },
    refreshData () {
      this.refreshing = true
      this.$root.$emit('app-refreshing', true)
      this.$http.secured.post('/reports/refresh')
        .then(() => {
          if (this.$toast) this.$toast.success('Data refreshed successfully')
          this.fetchData()
          this.refreshing = false
          this.$root.$emit('app-refreshing', false)
        })
        .catch(err => {
          console.error('Refresh error:', err)
          if (this.$toast) this.$toast.error('Failed to refresh data')
          this.refreshing = false
          this.$root.$emit('app-refreshing', false)
        })
    }
  }
}
</script>

<style scoped>
/* ============================================================
   DASHBOARD PAGE – Enterprise-grade analytics layout
   ============================================================ */

/* --- Page container: fit viewport, no horizontal scroll --- */
.dashboard-page {
  width: 100%;
  max-width: 100vw;
  min-height: 100vh;
  background: #f0f4f8;
  margin: 0;
  padding: 0;
  overflow-x: hidden;
  box-sizing: border-box;
}

.dashboard-page *,
.dashboard-page *::before,
.dashboard-page *::after {
  box-sizing: border-box;
}

/* ========================== STICKY HEADER ========================== */
/* Title row: heading left, filter button right */
.dash-title-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  margin-bottom: 24px;
  flex-wrap: wrap;
}

.dash-title-left {
  min-width: 0;
}

.dash-page-title {
  font-size: 1.5rem;
  font-weight: 800;
  letter-spacing: -0.02em;
  color: #1e293b;
  margin: 0 0 4px;
  line-height: 1.2;
}

.dash-page-subtitle {
  font-size: 0.9rem;
  color: #64748b;
  margin: 0;
  font-weight: 400;
}

/* Filter button (right side of title row) */
.dash-filter-wrap {
  position: relative;
  flex-shrink: 0;
}

.dash-filter-btn {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 10px 16px;
  border: 1.5px solid #e2e8f0;
  border-radius: 10px;
  background: #fff;
  color: #475569;
  font-size: 0.875rem;
  font-weight: 600;
  cursor: pointer;
  transition: border-color 0.2s, background 0.2s, color 0.2s;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.06);
}
.dash-filter-btn:hover {
  border-color: #3b82f6;
  color: #1e40af;
  background: #f8fafc;
}
.dash-filter-btn.active {
  border-color: #3b82f6;
  color: #1e40af;
  background: #eff6ff;
}
.dash-filter-icon {
  width: 20px;
  height: 20px;
}
.dash-filter-label {
  font-variant-numeric: tabular-nums;
}

/* Filter popover (multi-select below button) */
.dash-filter-popover {
  position: absolute;
  top: 100%;
  right: 0;
  margin-top: 8px;
  min-width: 260px;
  max-width: 320px;
  max-height: 70vh;
  padding: 12px 0;
  background: #fff;
  border-radius: 12px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.12), 0 2px 8px rgba(0, 0, 0, 0.08);
  border: 1px solid #e2e8f0;
  z-index: 50;
  display: flex;
  flex-direction: column;
}
.filter-popover-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 16px 10px;
  border-bottom: 1px solid #e2e8f0;
  margin-bottom: 8px;
}
.filter-popover-label {
  font-size: 0.75rem;
  font-weight: 600;
  color: #475569;
  text-transform: uppercase;
  letter-spacing: 0.04em;
}
.filter-popover-clear {
  padding: 4px 8px;
  border: none;
  background: transparent;
  color: #3b82f6;
  font-size: 0.8rem;
  font-weight: 500;
  cursor: pointer;
  border-radius: 6px;
}
.filter-popover-clear:hover {
  background: #eff6ff;
}
.filter-popover-all {
  padding: 8px 16px;
  background: #f8fafc;
  border-bottom: 1px solid #e2e8f0;
}
.filter-popover-list {
  overflow-y: auto;
  max-height: 50vh;
  padding: 8px 0;
}
.filter-checkbox-label {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 8px 16px;
  margin: 0;
  font-size: 0.875rem;
  color: #1e293b;
  cursor: pointer;
  transition: background 0.1s;
}
.filter-checkbox-label:hover {
  background: #f1f5f9;
}
.filter-checkbox-label input {
  flex-shrink: 0;
  width: 18px;
  height: 18px;
  margin: 0;
  cursor: pointer;
  accent-color: #3b82f6;
}
.filter-checkbox-label span {
  flex: 1;
  min-width: 0;
}
.filter-popover-summary {
  margin: 0;
  padding: 8px 16px;
  font-size: 0.8rem;
  color: #64748b;
  border-top: 1px solid #e2e8f0;
}

/* Popover transition */
.filter-popover-enter-active,
.filter-popover-leave-active {
  transition: opacity 0.15s ease, transform 0.15s ease;
}
.filter-popover-enter,
.filter-popover-leave-to {
  opacity: 0;
  transform: translateY(-6px);
}

/* ========================== MAIN CONTENT ========================== */
.dash-content {
  width: 100%;
  max-width: 100%;
  margin: 0;
  padding: 24px 24px 48px;
  overflow-x: hidden;
  box-sizing: border-box;
}

/* ========================== LOADING ========================== */
.dash-loading {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 400px;
  gap: 16px;
}

.spinner {
  width: 40px;
  height: 40px;
  border: 4px solid #e2e8f0;
  border-top-color: #3b82f6;
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

.dash-loading p {
  color: #64748b;
  font-size: 0.95rem;
}

/* ========================== KPI METRICS ROW ========================== */
.metrics-row {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20px;
  margin-bottom: 24px;
  min-width: 0;
}

.kpi-card {
  border-radius: 16px;
  padding: 22px 24px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.08), 0 4px 20px rgba(0,0,0,0.06);
  transition: transform 0.2s ease, box-shadow 0.2s ease;
  position: relative;
  overflow: hidden;
}

.kpi-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 4px;
}

.kpi-blue {
  background: linear-gradient(145deg, #93c5fd 0%, #bfdbfe 45%, #7dd3fc 100%);
  border: 1px solid rgba(59, 130, 246, 0.35);
}
.kpi-blue::before { background: linear-gradient(90deg, #2563eb, #3b82f6); }

.kpi-purple {
  background: linear-gradient(145deg, #c4b5fd 0%, #ddd6fe 45%, #a78bfa 100%);
  border: 1px solid rgba(139, 92, 246, 0.35);
}
.kpi-purple::before { background: linear-gradient(90deg, #7c3aed, #8b5cf6); }

.kpi-green {
  background: linear-gradient(145deg, #6ee7b7 0%, #a7f3d0 45%, #34d399 100%);
  border: 1px solid rgba(16, 185, 129, 0.4);
}
.kpi-green::before { background: linear-gradient(90deg, #059669, #10b981); }

.kpi-orange {
  background: linear-gradient(145deg, #fdba74 0%, #fed7aa 45%, #fb923c 100%);
  border: 1px solid rgba(245, 158, 11, 0.4);
}
.kpi-orange::before { background: linear-gradient(90deg, #ea580c, #f59e0b); }

.kpi-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 16px rgba(0,0,0,0.12), 0 10px 40px rgba(0,0,0,0.08);
}

.kpi-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
}

.kpi-label {
  font-size: 0.8rem;
  font-weight: 600;
  color: #334155;
  text-transform: uppercase;
  letter-spacing: 0.04em;
}

.kpi-trend {
  font-size: 1.3rem;
  opacity: 0.9;
}

.kpi-value {
  font-size: 1.9rem;
  font-weight: 800;
  color: #0f172a;
  letter-spacing: -0.02em;
  line-height: 1.15;
}

.kpi-unit {
  font-size: 0.78rem;
  color: #475569;
  margin-top: 2px;
  font-weight: 500;
}

/* ========================== CHARTS GRID ========================== */
.charts-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 24px;
  margin-bottom: 24px;
  min-width: 0;
}

.charts-left,
.charts-right {
  display: flex;
  flex-direction: column;
  gap: 24px;
  min-width: 0;
  overflow: hidden;
}

.chart-wrapper {
  position: relative;
  height: 440px;
  min-height: 440px;
  min-width: 0;
  max-width: 100%;
  overflow: hidden;
}

.chart-wrapper-pie {
  height: 420px;
  min-height: 420px;
  min-width: 0;
  max-width: 100%;
  overflow: hidden;
}

.chart-wrapper-tall {
  position: relative;
  height: 760px;
  min-height: 760px;
  min-width: 0;
  max-width: 100%;
  overflow: hidden;
}

.chart-clickable {
  cursor: pointer;
  outline: none;
}

.chart-clickable:hover {
  outline: 2px solid rgba(59, 130, 246, 0.4);
  outline-offset: 2px;
}

.chart-clickable:focus {
  outline: 2px solid #3b82f6;
  outline-offset: 2px;
}

.chart-zoom-hint {
  position: absolute;
  bottom: 8px;
  right: 12px;
  font-size: 0.7rem;
  color: #94a3b8;
  background: rgba(255, 255, 255, 0.9);
  padding: 2px 8px;
  border-radius: 6px;
  pointer-events: none;
  opacity: 0.9;
}

.chart-clickable:hover .chart-zoom-hint {
  color: #64748b;
}

/* ========================== CHART ZOOM MODAL ========================== */
.chart-modal-overlay {
  position: fixed;
  inset: 0;
  z-index: 2000;
  background: rgba(15, 23, 42, 0.65);
  backdrop-filter: blur(4px);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 24px;
  overflow-y: auto;
  animation: chartModalFadeIn 0.2s ease-out;
}

@keyframes chartModalFadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

.chart-modal-box {
  background: linear-gradient(165deg, #f8fafc 0%, #f1f5f9 50%, #e2e8f0 100%);
  border-radius: 20px;
  border: 1px solid rgba(226, 232, 240, 0.9);
  box-shadow:
    0 0 0 1px rgba(0, 0, 0, 0.03),
    0 4px 6px -1px rgba(0, 0, 0, 0.06),
    0 20px 50px -12px rgba(0, 0, 0, 0.15);
  max-width: 95vw;
  width: 100%;
  max-height: calc(100vh - 48px);
  display: flex;
  flex-direction: column;
  animation: chartModalSlideIn 0.25s ease-out;
}

@keyframes chartModalSlideIn {
  from {
    opacity: 0;
    transform: scale(0.97);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}

.chart-modal-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 20px 24px 18px;
  border-bottom: 1px solid rgba(203, 213, 225, 0.8);
  flex-shrink: 0;
  background: rgba(255, 255, 255, 0.6);
  border-radius: 20px 20px 0 0;
}

.chart-modal-title {
  margin: 0;
  font-size: 1.25rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.02em;
}

.chart-modal-close {
  width: 44px;
  height: 44px;
  border: none;
  background: rgba(255, 255, 255, 0.9);
  color: #475569;
  font-size: 1.75rem;
  line-height: 1;
  border-radius: 12px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.2s, color 0.2s, box-shadow 0.2s;
  border: 1px solid #e2e8f0;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.04);
}

.chart-modal-close:hover {
  background: #fff;
  color: #1e293b;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
}

.chart-modal-close:focus {
  outline: 2px solid #3b82f6;
  outline-offset: 2px;
}

.chart-modal-body {
  padding: 24px;
  min-height: 0;
  flex: 1;
  display: flex;
  flex-direction: column;
}

.chart-modal-chart {
  position: relative;
  width: 100%;
  height: 65vh;
  min-height: 400px;
  background: #ffffff;
  border-radius: 14px;
  border: 1px solid #e2e8f0;
  box-shadow:
    inset 0 1px 0 0 rgba(255, 255, 255, 0.8),
    0 1px 3px 0 rgba(0, 0, 0, 0.05);
  overflow: hidden;
}

.chart-modal-chart canvas {
  display: block;
}

@media (max-width: 768px) {
  .chart-modal-overlay {
    padding: 12px;
    align-items: flex-start;
  }
  .chart-modal-box {
    max-width: 100%;
    max-height: calc(100vh - 24px);
  }
  .chart-modal-header {
    padding: 16px 16px 12px;
  }
  .chart-modal-title {
    font-size: 1.1rem;
  }
  .chart-modal-close {
    width: 40px;
    height: 40px;
    font-size: 1.5rem;
  }
  .chart-modal-body {
    padding: 16px;
  }
  .chart-modal-chart {
    height: 60vh;
    min-height: 320px;
  }
}

@media (max-width: 600px) {
  .chart-modal-overlay {
    padding: 8px;
  }
  .chart-modal-box {
    max-height: calc(100vh - 16px);
  }
  .chart-modal-chart {
    height: 55vh;
    min-height: 280px;
  }
  .chart-zoom-hint {
    font-size: 0.65rem;
    padding: 2px 6px;
  }
}

/* ========================== DATA TABLES ========================== */
.tables-section {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 24px;
  margin-bottom: 24px;
  min-width: 0;
}

.data-table {
  width: 100%;
  max-width: 100%;
  border-collapse: separate;
  border-spacing: 0;
  font-size: 0.84rem;
}

.data-table thead tr {
  background: #f8fafc;
}

.data-table th {
  padding: 12px 14px;
  text-align: left;
  font-weight: 700;
  color: #475569;
  font-size: 0.76rem;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  border-bottom: 2px solid #e2e8f0;
  position: sticky;
  top: 0;
  background: #f8fafc;
  z-index: 2;
}

.data-table td {
  padding: 11px 14px;
  color: #334155;
  border-bottom: 1px solid #f1f5f9;
}

.data-table tbody tr {
  transition: background-color 0.15s ease;
}

.data-table tbody tr:hover {
  background: #f8fafc;
}

.data-table tbody tr:nth-child(even) {
  background: #fafbfd;
}

.data-table tbody tr:nth-child(even):hover {
  background: #f1f5f9;
}

.col-state {
  text-align: left;
  font-weight: 600;
  color: #1e293b;
  min-width: 0;
}

.col-num {
  text-align: right;
  font-variant-numeric: tabular-nums;
  font-family: 'SF Mono', 'Consolas', 'Menlo', monospace;
}

.col-total {
  font-weight: 700;
  color: #0f172a;
}

.no-data-cell {
  text-align: center;
  color: #94a3b8;
  font-style: italic;
  padding: 32px 14px;
}

/* ========================== EXTRA METRICS ========================== */
.extra-metrics {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 24px;
  margin-bottom: 24px;
  min-width: 0;
}

.vaccine-pills {
  display: flex;
  flex-wrap: wrap;
  gap: 14px;
  padding-top: 4px;
}

.vaccine-pill {
  flex: 1;
  min-width: 0;
  max-width: 100%;
  padding: 16px;
  border-radius: 12px;
  text-align: center;
  transition: transform 0.2s ease;
}

.vaccine-pill:hover {
  transform: translateY(-2px);
}

.pill-fmd { background: rgba(59, 130, 246, 0.08); border: 1px solid rgba(59, 130, 246, 0.2); }
.pill-brucellosis { background: rgba(139, 92, 246, 0.08); border: 1px solid rgba(139, 92, 246, 0.2); }
.pill-ppr { background: rgba(16, 185, 129, 0.08); border: 1px solid rgba(16, 185, 129, 0.2); }
.pill-csf { background: rgba(245, 158, 11, 0.08); border: 1px solid rgba(245, 158, 11, 0.2); }
.pill-lsd { background: rgba(239, 68, 68, 0.08); border: 1px solid rgba(239, 68, 68, 0.2); }

.pill-label {
  display: block;
  font-size: 0.72rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  margin-bottom: 6px;
}

.pill-fmd .pill-label { color: #3b82f6; }
.pill-brucellosis .pill-label { color: #8b5cf6; }
.pill-ppr .pill-label { color: #10b981; }
.pill-csf .pill-label { color: #f59e0b; }
.pill-lsd .pill-label { color: #ef4444; }

.pill-value {
  display: block;
  font-size: 1.25rem;
  font-weight: 800;
  color: #0f172a;
}

.coverage-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
  padding-top: 4px;
}

.coverage-item {
  background: #f8fafc;
  border-radius: 12px;
  padding: 16px;
  border: 1px solid #e8ecf0;
  transition: transform 0.2s ease;
}

.coverage-item:hover {
  transform: translateY(-1px);
}

.coverage-label {
  display: block;
  font-size: 0.74rem;
  font-weight: 600;
  color: #64748b;
  text-transform: uppercase;
  letter-spacing: 0.03em;
  margin-bottom: 6px;
}

.coverage-value {
  display: block;
  font-size: 1.3rem;
  font-weight: 800;
  color: #1e293b;
}

/* ========================== RESPONSIVE ========================== */
@media (max-width: 1200px) {
  .charts-grid {
    grid-template-columns: 1fr;
  }
  .chart-wrapper-tall {
    height: 580px;
    min-height: 580px;
  }
  .tables-section {
    grid-template-columns: 1fr;
  }
  .extra-metrics {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 900px) {
  .metrics-row {
    grid-template-columns: 1fr 1fr;
  }
  .dash-content {
    padding: 16px;
  }
}

@media (max-width: 600px) {
  .metrics-row {
    grid-template-columns: 1fr;
  }
  .dash-content {
    padding: 12px 16px 32px;
  }
  .vaccine-pills {
    flex-direction: column;
  }
  .coverage-grid {
    grid-template-columns: 1fr;
  }
}
</style>
