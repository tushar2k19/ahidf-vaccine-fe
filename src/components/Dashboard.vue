<template>
  <div class="dashboard-page">
    <!-- ========== STICKY HEADER ========== -->
    <header class="dash-header">
      <div class="dash-header-inner">
        <div class="dash-header-left">
          <h1 class="dash-title">Vaccine Demand Dashboard</h1>
          <p class="dash-subtitle">Executive Analytics &amp; Insights</p>
        </div>
        <div class="dash-header-center">
          <div class="view-toggle">
            <button
              :class="['toggle-btn', { active: dataSource === 'form' }]"
              @click="dataSource = 'form'"
            >By Form Data</button>
            <button
              :class="['toggle-btn', { active: dataSource === 'excel' }]"
              @click="dataSource = 'excel'"
            >By Excel Data</button>
          </div>
        </div>
        <div class="dash-header-right">
          <template v-if="dataSource === 'form'">
            <button
              class="header-btn header-btn-refresh"
              :disabled="refreshing"
              @click="refreshData"
            >
              <span class="btn-icon">&#8635;</span>
              <span v-if="refreshing">Refreshing...</span>
              <span v-else>Refresh</span>
            </button>
          </template>
          <template v-else>
            <div class="excel-upload-group">
              <select class="header-select" disabled>
                <option>Select Excel file</option>
              </select>
              <button class="header-btn header-btn-upload" disabled>Upload Excel</button>
            </div>
          </template>
        </div>
      </div>
    </header>

    <!-- ========== EXCEL PLACEHOLDER ========== -->
    <div v-if="dataSource === 'excel'" class="excel-placeholder">
      <div class="placeholder-card">
        <div class="placeholder-icon">&#128202;</div>
        <h2>Excel / Census Data View</h2>
        <p>This view will display analytics from uploaded Excel or census data.<br/>The backend census import API is under development.</p>
        <span class="placeholder-badge">Coming Soon</span>
      </div>
    </div>

    <!-- ========== FORM DATA VIEW ========== -->
    <div v-else class="dash-content">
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

        <!-- ===== FILTERS ===== -->
        <section class="filters-section">
          <DashboardCard title="Filters">
            <div class="filters-row">
              <div class="filter-group">
                <label class="filter-label">State/UT</label>
                <select v-model="selectedState" class="filter-select">
                  <option value="">All</option>
                  <option v-for="s in stateOptions" :key="s.id" :value="s.id">{{ s.name }}</option>
                </select>
              </div>
            </div>
          </DashboardCard>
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
              <!-- Top 10 Bar -->
              <div v-if="chartModal === 'top10' && top10BarData.labels.length" class="chart-modal-chart">
                <BarChart
                  :chart-data="top10BarData"
                  :options="top10BarOptionsModal"
                />
              </div>
              <!-- Pie -->
              <div v-else-if="chartModal === 'pie' && pieData.labels.length" class="chart-modal-chart">
                <PieChart
                  :chart-data="pieData"
                  :options="pieOptionsModal"
                />
              </div>
              <!-- Stacked Bar -->
              <div v-else-if="chartModal === 'stacked' && stackedBarData.labels.length" class="chart-modal-chart">
                <BarChart
                  :chart-data="stackedBarData"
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
            :title="selectedState ? 'Vaccine Demand (Selected State)' : 'Vaccine-wise National Demand'"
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

// Vaccine color palette (consistent across all charts)
// Vaccine color palette: FMD=blue, Brucellosis=purple, PPR=green, CSF=amber, LSD=red
const VACCINE_COLORS = {
  fmd: '#3b82f6',
  brucellosis: '#8b5cf6',
  ppr: '#10b981',
  csf: '#f59e0b',
  lsd: '#ef4444'
}

export default {
  name: 'Dashboard',
  components: { DashboardCard, BarChart, PieChart },

  data () {
    return {
      dataSource: 'form',
      loading: false,
      refreshing: false,
      reports: [],
      states: [],
      selectedState: '',
      chartModal: null
    }
  },

  computed: {
    /* ---- State dropdown options ---- */
    stateOptions () {
      return this.states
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

    /* ---- Filtered state totals (by selected state) ---- */
    filteredStateTotals () {
      if (!this.selectedState) return this.stateTotals
      const sid = Number(this.selectedState)
      return this.stateTotals.filter(s => Number(s.stateId) === sid)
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
      // Show top 10 (or filtered) states stacked by vaccine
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
      return {
        responsive: true,
        maintainAspectRatio: false,
        layout: { padding: { top: 12, right: 16, bottom: 32, left: 12 } },
        legend: { display: false },
        tooltips: {
          backgroundColor: 'rgba(30,41,59,0.95)',
          titleFontSize: 14,
          bodyFontSize: 13,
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
            ticks: { fontColor: '#64748b', fontSize: 16, maxRotation: 45, minRotation: 25 }
          }],
          yAxes: [{
            gridLines: { color: '#f1f5f9', zeroLineColor: '#e2e8f0' },
            ticks: {
              fontColor: '#64748b',
              fontSize: 16,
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
      return {
        responsive: true,
        maintainAspectRatio: false,
        layout: { padding: { top: 16, right: 16, bottom: 12, left: 16 } },
        legend: {
          position: 'bottom',
          labels: { fontColor: '#475569', fontSize: 18, padding: 20, usePointStyle: true }
        },
        tooltips: {
          backgroundColor: 'rgba(30,41,59,0.95)',
          titleFontSize: 14,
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
      return {
        responsive: true,
        maintainAspectRatio: false,
        legend: {
          position: 'bottom',
          labels: { fontColor: '#475569', fontSize: 18, padding: 20, usePointStyle: true }
        },
        tooltips: {
          mode: 'index',
          intersect: false,
          titleFontSize: 14,
          bodyFontSize: 13,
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
            ticks: { fontColor: '#64748b', fontSize: 16, maxRotation: 45, minRotation: 25 }
          }],
          yAxes: [{
            stacked: true,
            gridLines: { color: '#f1f5f9', zeroLineColor: '#e2e8f0' },
            ticks: {
              fontColor: '#64748b',
              fontSize: 16,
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
    chartModal (isOpen) {
      if (isOpen) {
        document.body.style.overflow = 'hidden'
      } else {
        document.body.style.overflow = ''
      }
    }
  },
  mounted () {
    this.fetchData()
    this._onEscape = (e) => {
      if (e.key === 'Escape' && this.chartModal) this.closeChartModal()
    }
    document.addEventListener('keydown', this._onEscape)
  },
  beforeDestroy () {
    document.body.style.overflow = ''
    document.removeEventListener('keydown', this._onEscape)
  },

  methods: {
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

    refreshData () {
      this.refreshing = true
      this.$http.secured.post('/reports/refresh')
        .then(() => {
          if (this.$toast) this.$toast.success('Data refreshed successfully')
          this.fetchData()
          this.refreshing = false
        })
        .catch(err => {
          console.error('Refresh error:', err)
          if (this.$toast) this.$toast.error('Failed to refresh data')
          this.refreshing = false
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
.dash-header {
  position: sticky;
  top: 0;
  z-index: 100;
  background: linear-gradient(135deg, #1e3a5f 0%, #1a56a0 50%, #2563eb 100%);
  color: #fff;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.15);
}

.dash-header-inner {
  width: 100%;
  max-width: 100%;
  padding: 16px 24px;
  display: flex;
  align-items: center;
  gap: 24px;
  flex-wrap: wrap;
  box-sizing: border-box;
}

.dash-header-left {
  flex: 0 0 auto;
}

.dash-title {
  font-size: 1.5rem;
  font-weight: 800;
  letter-spacing: -0.02em;
  margin: 0;
  line-height: 1.2;
}

.dash-subtitle {
  font-size: 0.82rem;
  opacity: 0.8;
  margin: 2px 0 0;
  font-weight: 400;
}

.dash-header-center {
  flex: 1;
  display: flex;
  justify-content: center;
}

/* View toggle */
.view-toggle {
  display: inline-flex;
  background: rgba(255,255,255,0.15);
  border-radius: 10px;
  padding: 3px;
  backdrop-filter: blur(4px);
}

.toggle-btn {
  padding: 8px 20px;
  border: none;
  background: transparent;
  color: rgba(255,255,255,0.8);
  font-size: 0.85rem;
  font-weight: 600;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.25s ease;
}

.toggle-btn.active {
  background: #fff;
  color: #1e3a5f;
  box-shadow: 0 2px 8px rgba(0,0,0,0.15);
}

.toggle-btn:not(.active):hover {
  background: rgba(255,255,255,0.1);
  color: #fff;
}

.dash-header-right {
  flex: 0 0 auto;
  display: flex;
  align-items: center;
  gap: 12px;
}

.header-btn {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 10px 18px;
  border-radius: 10px;
  font-size: 0.875rem;
  font-weight: 600;
  border: none;
  cursor: pointer;
  transition: all 0.2s ease;
  white-space: nowrap;
}

.header-btn-refresh {
  background: rgba(255,255,255,0.95);
  color: #1e3a5f;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}

.header-btn-refresh:hover:not(:disabled) {
  background: #fff;
  box-shadow: 0 4px 12px rgba(0,0,0,0.15);
  transform: translateY(-1px);
}

.header-btn-refresh:disabled {
  opacity: 0.8;
  cursor: not-allowed;
}

.btn-icon {
  font-size: 1rem;
  display: inline-block;
}

.excel-upload-group {
  display: flex;
  align-items: center;
  gap: 10px;
}

.header-select {
  padding: 10px 14px;
  border-radius: 10px;
  border: 1px solid rgba(255,255,255,0.4);
  background: rgba(255,255,255,0.15);
  color: #fff;
  font-size: 0.875rem;
  min-width: 160px;
  cursor: pointer;
}

.header-btn-upload {
  background: rgba(255,255,255,0.9);
  color: #1e3a5f;
}

.header-btn-upload:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

/* ========================== EXCEL PLACEHOLDER ========================== */
.excel-placeholder {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: calc(100vh - 120px);
  padding: 40px;
}

.placeholder-card {
  text-align: center;
  background: #fff;
  border-radius: 20px;
  padding: 60px 80px;
  box-shadow: 0 4px 24px rgba(0,0,0,0.06);
  border: 1px solid #e2e8f0;
}

.placeholder-icon {
  font-size: 4rem;
  margin-bottom: 16px;
}

.placeholder-card h2 {
  color: #1e293b;
  font-size: 1.5rem;
  margin-bottom: 12px;
}

.placeholder-card p {
  color: #64748b;
  font-size: 0.95rem;
  line-height: 1.6;
  margin-bottom: 20px;
}

.placeholder-badge {
  display: inline-block;
  background: linear-gradient(135deg, #3b82f6, #8b5cf6);
  color: #fff;
  padding: 6px 20px;
  border-radius: 20px;
  font-size: 0.82rem;
  font-weight: 700;
  letter-spacing: 0.04em;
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
  background: #fff;
  border-radius: 16px;
  padding: 22px 24px;
  box-shadow: 0 1px 4px rgba(0,0,0,0.04), 0 4px 16px rgba(0,0,0,0.04);
  border: 1px solid #e8ecf0;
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

.kpi-blue::before { background: linear-gradient(90deg, #3b82f6, #60a5fa); }
.kpi-green::before { background: linear-gradient(90deg, #10b981, #34d399); }
.kpi-orange::before { background: linear-gradient(90deg, #f59e0b, #fbbf24); }
.kpi-purple::before { background: linear-gradient(90deg, #8b5cf6, #a78bfa); }

.kpi-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0,0,0,0.08), 0 8px 32px rgba(0,0,0,0.06);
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
  color: #64748b;
  text-transform: uppercase;
  letter-spacing: 0.04em;
}

.kpi-trend {
  font-size: 1.3rem;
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
  color: #94a3b8;
  margin-top: 2px;
  font-weight: 500;
}

/* ========================== FILTERS ========================== */
.filters-section {
  margin-bottom: 24px;
  min-width: 0;
  overflow: hidden;
}

.filters-row {
  display: flex;
  gap: 24px;
  flex-wrap: wrap;
  align-items: flex-end;
}

.filter-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
  min-width: 0;
  max-width: 100%;
}

.filter-label {
  font-size: 0.78rem;
  font-weight: 600;
  color: #475569;
  text-transform: uppercase;
  letter-spacing: 0.03em;
}

.filter-select,
.filter-input {
  padding: 10px 14px;
  border: 1.5px solid #e2e8f0;
  border-radius: 10px;
  font-size: 0.88rem;
  color: #1e293b;
  background: #fff;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
  outline: none;
}

.filter-select:focus,
.filter-input:focus {
  border-color: #3b82f6;
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.12);
}

.filter-select {
  cursor: pointer;
  min-width: 0;
  max-width: 100%;
  width: 100%;
}

.filter-input {
  min-width: 0;
  max-width: 100%;
  width: 100%;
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
  background: rgba(15, 23, 42, 0.6);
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
  background: #fff;
  border-radius: 16px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.2);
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
    transform: scale(0.96);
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
  padding: 20px 24px 16px;
  border-bottom: 1px solid #e2e8f0;
  flex-shrink: 0;
}

.chart-modal-title {
  margin: 0;
  font-size: 1.25rem;
  font-weight: 700;
  color: #1e293b;
}

.chart-modal-close {
  width: 44px;
  height: 44px;
  border: none;
  background: #f1f5f9;
  color: #475569;
  font-size: 1.75rem;
  line-height: 1;
  border-radius: 10px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.2s, color 0.2s;
}

.chart-modal-close:hover {
  background: #e2e8f0;
  color: #1e293b;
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
  .dash-header-inner {
    flex-direction: column;
    text-align: center;
    gap: 12px;
    padding: 14px 16px;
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
  .filters-row {
    flex-direction: column;
  }
  .filter-select,
  .filter-input {
    min-width: 0;
    width: 100%;
  }
  .vaccine-pills {
    flex-direction: column;
  }
  .coverage-grid {
    grid-template-columns: 1fr;
  }
}
</style>
