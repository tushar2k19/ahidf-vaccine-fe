<template>
  <div class="dashboard-card" :class="{ 'no-padding': noPadding }">
    <div v-if="title" class="card-header">
      <div class="card-header-text">
        <h3 class="card-title">{{ title }}</h3>
        <p v-if="subtitle" class="card-subtitle">{{ subtitle }}</p>
      </div>
      <div v-if="$slots.actions" class="card-actions">
        <slot name="actions"></slot>
      </div>
    </div>
    <div class="card-body" :class="{ 'scrollable': scrollable, 'fixed-height': fixedHeight }">
      <slot></slot>
    </div>
  </div>
</template>

<script>
export default {
  name: 'DashboardCard',
  props: {
    title: {
      type: String,
      default: ''
    },
    subtitle: {
      type: String,
      default: ''
    },
    noPadding: {
      type: Boolean,
      default: false
    },
    scrollable: {
      type: Boolean,
      default: false
    },
    fixedHeight: {
      type: Boolean,
      default: false
    }
  }
}
</script>

<style scoped>
.dashboard-card {
  background: #ffffff;
  border-radius: 16px;
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.04), 0 4px 16px rgba(0, 0, 0, 0.05);
  display: flex;
  flex-direction: column;
  transition: box-shadow 0.3s ease, transform 0.2s ease;
  height: 100%;
  border: 1px solid #e8ecf0;
  overflow: hidden;
}

.dashboard-card:hover {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.06), 0 12px 32px rgba(0, 0, 0, 0.06);
}

.card-header {
  padding: 18px 22px 14px;
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
}

.card-header-text {
  flex: 1;
}

.card-title {
  margin: 0;
  font-size: 1.05rem;
  font-weight: 700;
  color: #1e293b;
  letter-spacing: -0.01em;
}

.card-subtitle {
  margin: 3px 0 0;
  font-size: 0.8rem;
  color: #94a3b8;
  font-weight: 400;
}

.card-actions {
  display: flex;
  gap: 8px;
}

.card-body {
  padding: 0 22px 22px;
  flex: 1;
  min-height: 0;
}

.dashboard-card.no-padding .card-body {
  padding: 0;
}

.card-body.scrollable {
  overflow-x: auto;
  overflow-y: auto;
}

.card-body.fixed-height {
  max-height: 420px;
}

/* Custom scrollbar for scrollable cards */
.card-body.scrollable::-webkit-scrollbar {
  width: 5px;
}
.card-body.scrollable::-webkit-scrollbar-track {
  background: transparent;
}
.card-body.scrollable::-webkit-scrollbar-thumb {
  background: #cbd5e1;
  border-radius: 10px;
}
</style>
