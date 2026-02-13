<template>
  <div id="app" :class="{ 'app-full-width': $route.name === 'Dashboard', 'sidebar-open': sidebarOpen }">
    <!-- Single header: menu button + department logo (authenticated only) -->
    <header v-if="isAuthenticated" class="app-header">
      <button
        type="button"
        class="header-menu-btn"
        aria-label="Open menu"
        @click="sidebarOpen = true"
      >
        <span class="menu-icon" aria-hidden="true"></span>
      </button>
      <div class="header-logo-wrap" role="img" aria-label="Department of Animal Husbandry and Dairying">
        <div class="header-logo-line header-logo-dept">DEPARTMENT OF</div>
        <div class="header-logo-line header-logo-main">
          <span class="header-logo-yellow">ANIMAL HUSBANDRY</span>
          <span class="header-logo-green"> AND DAIRYING</span>
        </div>
      </div>
    </header>

    <!-- Sidebar overlay: click to close -->
    <div
      v-if="isAuthenticated && sidebarOpen"
      class="sidebar-overlay"
      aria-hidden="true"
      @click="sidebarOpen = false"
    ></div>

    <!-- Sidebar nav (slides from left) -->
    <aside v-if="isAuthenticated" class="app-sidebar" :class="{ open: sidebarOpen }">
      <div class="sidebar-header">
        <span class="sidebar-title">Menu</span>
        <button type="button" class="sidebar-close" aria-label="Close menu" @click="sidebarOpen = false">&times;</button>
      </div>
      <nav class="sidebar-nav">
        <router-link to="/dashboard" class="sidebar-link" @click.native="sidebarOpen = false">Dashboard</router-link>
        <router-link to="/forms" class="sidebar-link" @click.native="sidebarOpen = false">Forms</router-link>
        <router-link to="/reports" class="sidebar-link" @click.native="sidebarOpen = false">Reports</router-link>
        <router-link to="/livestock-summary" class="sidebar-link" @click.native="sidebarOpen = false">Livestock Summary</router-link>
        <button type="button" class="sidebar-link sidebar-btn" :disabled="refreshing" @click="onRefreshClick">
          <span class="sidebar-btn-icon">&#8635;</span>
          {{ refreshing ? 'Refreshing...' : 'Refresh' }}
        </button>
        <button type="button" class="sidebar-link sidebar-btn sidebar-signout" @click="onSignOutClick">Sign out</button>
      </nav>
    </aside>

    <main class="app-main">
      <router-view />
    </main>
  </div>
</template>

<script>

export default {
  name: 'App',
  data () {
    return {
      isAuthenticated: false,
      sidebarOpen: false,
      refreshing: false
    }
  },
  watch: {
    $route: {
      immediate: true,
      handler () {
        this.checkAuthStatus()
        this.sidebarOpen = false
      }
    }
  },
  methods: {
    checkAuthStatus () {
      const token = localStorage.getItem('jwt_access')
      const newAuthStatus = token && this.isTokenValid(token)

      if (this.isAuthenticated !== newAuthStatus) {
        this.isAuthenticated = newAuthStatus
        this.$nextTick(() => {
          window.scrollTo(0, 0)
        })
      }
    },
    isTokenValid (token) {
      try {
        const payload = JSON.parse(atob(token.split('.')[1]))
        const currentTime = Math.floor(Date.now() / 1000)

        if (payload.exp && payload.exp < currentTime + 300) {
          localStorage.removeItem('jwt_access')
          return false
        }

        return true
      } catch (error) {
        localStorage.removeItem('jwt_access')
        return false
      }
    },
    onRefreshClick () {
      this.sidebarOpen = false
      this.refreshing = true
      this.$root.$emit('app-refresh')
      // Allow components to reset refreshing; fallback in case no listener
      setTimeout(() => {
        this.refreshing = false
      }, 3000)
    },
    onSignOutClick () {
      this.sidebarOpen = false
      this.signOut()
    },
    signOut () {
      localStorage.removeItem('jwt_access')
      this.isAuthenticated = false
      this.$router.push('/login')
    },
    setRefreshing (value) {
      this.refreshing = value
    }
  },
  created () {
    this.$root.$on('app-refreshing', this.setRefreshing)
  },
  beforeDestroy () {
    this.$root.$off('app-refreshing', this.setRefreshing)
  }
}
</script>

<style scoped>
.app-header {
  position: sticky;
  top: 0;
  z-index: 100;
  display: flex;
  align-items: center;
  min-height: 72px;
  padding: 0 20px;
  background: linear-gradient(135deg, #d4dc9e 0%, #c5cf7a 50%, #b8c46a 100%);
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.08);
  border-bottom: 1px solid rgba(100, 120, 50, 0.25);
}

.header-menu-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 48px;
  height: 48px;
  margin-right: 16px;
  border: none;
  border-radius: 10px;
  background: rgba(255, 255, 255, 0.5);
  color: #2d5a27;
  cursor: pointer;
  transition: background 0.2s, transform 0.15s;
}
.header-menu-btn:hover {
  background: rgba(255, 255, 255, 0.85);
  transform: scale(1.02);
}
.header-menu-btn:focus {
  outline: 2px solid #2d5a27;
  outline-offset: 2px;
}

.menu-icon {
  display: block;
  width: 24px;
  height: 2px;
  background: currentColor;
  box-shadow: 0 -7px 0 currentColor, 0 7px 0 currentColor;
}

.header-logo-wrap {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 56px;
  text-align: center;
}
.header-logo-line {
  line-height: 1.2;
  letter-spacing: 0.02em;
  font-weight: 900;
}
.header-logo-dept {
  font-size: 0.9rem;
  color: #141313;
  text-transform: uppercase;
  margin-bottom: 1px;
}
.header-logo-main {
  font-size: clamp(0.95rem, 2.2vw, 1.15rem);
  text-transform: uppercase;
}
.header-logo-yellow {
  color: #ffc400;
}
.header-logo-green {
  color: #2d5a27;
}

/* Sidebar overlay */
.sidebar-overlay {
  position: fixed;
  inset: 0;
  z-index: 198;
  background: rgba(0, 0, 0, 0.35);
  animation: fadeIn 0.2s ease;
}
@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

/* Sidebar */
.app-sidebar {
  position: fixed;
  top: 0;
  left: 0;
  z-index: 200;
  width: 280px;
  max-width: 85vw;
  height: 100vh;
  background: #fff;
  box-shadow: 4px 0 24px rgba(0, 0, 0, 0.12);
  transform: translateX(-100%);
  transition: transform 0.25s ease;
  display: flex;
  flex-direction: column;
}
.app-sidebar.open {
  transform: translateX(0);
}

.sidebar-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 20px;
  border-bottom: 1px solid #e8ecc8;
  background: linear-gradient(180deg, #f2f5e0 0%, #fff 100%);
}
.sidebar-title {
  font-size: 1.1rem;
  font-weight: 700;
  color: #2d5a27;
}
.sidebar-close {
  width: 40px;
  height: 40px;
  border: none;
  border-radius: 8px;
  background: rgba(45, 90, 39, 0.1);
  color: #2d5a27;
  font-size: 1.5rem;
  line-height: 1;
  cursor: pointer;
  transition: background 0.2s;
}
.sidebar-close:hover {
  background: rgba(45, 90, 39, 0.2);
}

.sidebar-nav {
  flex: 1;
  padding: 16px 0;
  overflow-y: auto;
}
.sidebar-link {
  display: flex;
  align-items: center;
  width: 100%;
  padding: 14px 24px;
  font-size: 1rem;
  font-weight: 500;
  color: #334155;
  text-decoration: none;
  text-align: left;
  background: transparent;
  border: none;
  cursor: pointer;
  transition: background 0.15s, color 0.15s;
  box-sizing: border-box;
}
.sidebar-link.router-link-active {
  background: linear-gradient(90deg, rgba(212, 220, 158, 0.5) 0%, rgba(197, 207, 122, 0.3) 100%);
  color: #1e3a1e;
  border-left: 4px solid #2d5a27;
}
.sidebar-link:hover {
  background: rgba(212, 220, 158, 0.25);
  color: #1e3a1e;
}
.sidebar-btn {
  margin-top: 8px;
  border-top: 1px solid #e8ecc8;
  padding-top: 18px;
}
.sidebar-btn-icon {
  margin-right: 10px;
  font-size: 1.1rem;
}
.sidebar-btn:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}
.sidebar-signout {
  margin-top: auto;
  color: #991b1b;
  border-top: 1px solid #fecaca;
}
.sidebar-signout:hover {
  background: #fef2f2;
  color: #b91c1c;
}

.app-main {
  min-height: calc(100vh - 72px);
}
</style>

<style>
/* Global (unscoped) overrides for #app when using new header */
* {
  margin: 0;
  padding: 0;
}

table {
  border-spacing: 0;
  border-collapse: collapse;
  display: table !important;
}

thead {
  display: table-header-group !important;
}

tbody {
  display: table-row-group !important;
}

tr {
  display: table-row !important;
}

th, td {
  display: table-cell !important;
}

.rich-text-display table {
  width: 100% !important;
  border-collapse: collapse !important;
  margin: 0.5rem 0 !important;
  display: table !important;
  visibility: visible !important;
}

.rich-text-display table th,
.rich-text-display table td {
  border: 2px solid purple !important;
  padding: 8px !important;
  text-align: left !important;
  display: table-cell !important;
  visibility: visible !important;
  background-color: white !important;
}

.rich-text-display table th {
  background-color: orange !important;
  font-weight: 600 !important;
  color: black !important;
}

.review-date {
  font-size: 0.85em !important;
  color: #333 !important;
  font-weight: 700 !important;
  margin-left: 8px !important;
  background-color: #ffeb3b !important;
  padding: 2px 6px !important;
  border-radius: 4px !important;
  border: none !important;
  display: inline-block !important;
  font-family: inherit !important;
  line-height: 1.2 !important;
}

.review-date.today {
  color: #d32f2f !important;
  font-weight: 600 !important;
  background-color: #ffeb3b !important;
}

ul, ol {
  margin: 0.5em 0;
  padding-left: 20px;
}

li {
  margin: 0.3em 0;
}

#app {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  color: #1a1a1a;
  background-color: #f8fafc;
  min-height: 100vh;
}

#app.app-full-width {
  max-width: none;
  width: 100%;
  margin: 0;
  padding: 0;
  display: block;
  overflow-x: hidden;
}

.content-wrapper {
  display: flex;
  width: 100%;
  min-height: calc(100vh - 72px);
}

.router-view-container {
  flex: 1;
  background: white;
  border-radius: 12px;
  box-shadow: 0 1px 3px rgba(0,0,0,0.05);
  transition: box-shadow 0.2s ease;
}

.pdf-capture-mode ul,
.pdf-capture-mode ol {
  list-style: none !important;
  padding-left: 0 !important;
  margin: 0.5em 0 !important;
}

.pdf-capture-mode li {
  position: relative;
  padding-left: 20px !important;
  margin-bottom: 4px !important;
  page-break-inside: avoid;
  display: flex !important;
  align-items: baseline;
}

.pdf-capture-mode li > .list-marker {
  position: static !important;
  flex-shrink: 0;
  width: 20px !important;
  display: inline-block !important;
  margin-right: 4px !important;
}
</style>
