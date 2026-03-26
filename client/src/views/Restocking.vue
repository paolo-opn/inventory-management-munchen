<template>
  <div class="restocking">
    <div class="page-header">
      <h2>{{ t('restocking.title') }}</h2>
      <p>{{ t('restocking.description') }}</p>
    </div>

    <div v-if="loading" class="loading">{{ t('common.loading') }}</div>
    <div v-else-if="error && !orderPlaced" class="error">{{ error }}</div>
    <div v-else-if="orderPlaced" class="success-card">
      <h3>{{ t('restocking.orderSuccess') }}</h3>
      <p>
        <router-link to="/orders" class="success-link">{{ t('restocking.viewOrders') }}</router-link>
      </p>
    </div>
    <div v-else>
      <div class="stats-grid">
        <div class="stat-card info">
          <div class="stat-label">{{ t('restocking.totalItems') }}</div>
          <div class="stat-value">{{ recommendations.length }}</div>
        </div>
        <div class="stat-card danger">
          <div class="stat-label">{{ t('restocking.backlogShortages') }}</div>
          <div class="stat-value">{{ backlogCount }}</div>
        </div>
        <div class="stat-card warning">
          <div class="stat-label">{{ t('restocking.increasingDemand') }}</div>
          <div class="stat-value">{{ increasingCount }}</div>
        </div>
        <div class="stat-card success">
          <div class="stat-label">{{ t('restocking.estimatedCost') }}</div>
          <div class="stat-value">${{ totalEstimatedCost.toLocaleString() }}</div>
        </div>
      </div>

      <div class="card">
        <div class="card-header">
          <h3 class="card-title">{{ t('restocking.budget') }}</h3>
        </div>
        <div class="budget-body">
          <div class="budget-value">${{ budget.toLocaleString() }}</div>
          <input
            type="range"
            class="budget-slider"
            min="0"
            max="50000"
            step="500"
            v-model.number="budget"
          />
          <div class="budget-meta">
            <span>{{ t('restocking.selectedTotal') }}: <strong>${{ selectedTotal.toLocaleString() }}</strong></span>
            <span>{{ t('restocking.remainingBudget') }}: <strong>${{ remainingBudget.toLocaleString() }}</strong></span>
          </div>
        </div>
      </div>

      <div class="card" v-if="recommendations.length > 0" style="margin-top: 1.25rem">
        <div class="card-header">
          <h3 class="card-title">{{ t('restocking.recommendations') }}</h3>
        </div>
        <div class="table-container">
          <table>
            <thead>
              <tr>
                <th>{{ t('restocking.table.select') }}</th>
                <th>{{ t('restocking.table.priority') }}</th>
                <th>{{ t('restocking.table.sku') }}</th>
                <th>{{ t('restocking.table.itemName') }}</th>
                <th>{{ t('restocking.table.reason') }}</th>
                <th>{{ t('restocking.table.quantity') }}</th>
                <th>{{ t('restocking.table.unitCost') }}</th>
                <th>{{ t('restocking.table.lineTotal') }}</th>
                <th>{{ t('restocking.table.leadTime') }}</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="r in recommendations"
                :key="r.sku"
                :class="{ 'row-dimmed': !selectedSkus.has(r.sku) && r.quantity * r.unit_cost > remainingBudget && !selectedSkus.has(r.sku) }"
              >
                <td>
                  <input type="checkbox" :checked="selectedSkus.has(r.sku)" @change="toggleItem(r.sku)" />
                </td>
                <td>
                  <span :class="['badge', priorityBadgeClass(r.priority)]">{{ r.priorityLabel }}</span>
                </td>
                <td>{{ r.sku }}</td>
                <td>{{ r.name }}</td>
                <td>{{ r.reason }}</td>
                <td>{{ r.quantity.toLocaleString() }}</td>
                <td>${{ r.unit_cost.toLocaleString() }}</td>
                <td>${{ (r.quantity * r.unit_cost).toLocaleString() }}</td>
                <td>{{ r.lead_time_days }} {{ t('restocking.days') }}</td>
              </tr>
            </tbody>
            <tfoot>
              <tr>
                <td colspan="7" style="text-align: right; font-weight: 600; padding: 0.75rem 1rem;">
                  {{ t('restocking.selectedTotal') }}:
                </td>
                <td colspan="2" style="font-weight: 700; padding: 0.75rem 1rem; color: #0f172a;">
                  ${{ selectedTotal.toLocaleString() }} / ${{ budget.toLocaleString() }}
                </td>
              </tr>
            </tfoot>
          </table>
        </div>

        <div class="action-row">
          <div class="total-display">
            {{ t('restocking.remainingBudget') }}: <strong>${{ remainingBudget.toLocaleString() }}</strong>
          </div>
          <button
            class="btn-primary"
            :disabled="!canPlaceOrder"
            @click="placeOrder"
          >
            {{ submitting ? t('restocking.submitting') : t('restocking.placeOrder') }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, watch, onMounted } from 'vue'
import { api } from '../api'
import { useI18n } from '../composables/useI18n'

export default {
  name: 'Restocking',
  setup() {
    const { t } = useI18n()

    const loading = ref(true)
    const error = ref(null)
    const forecasts = ref([])
    const backlogItems = ref([])
    const budget = ref(10000)
    const selectedSkus = ref(new Set())
    const submitting = ref(false)
    const orderPlaced = ref(false)

    const loadData = async () => {
      loading.value = true
      error.value = null
      try {
        const { forecasts: f, backlog: b } = await api.getRestockRecommendations()
        forecasts.value = f
        backlogItems.value = b
      } catch (err) {
        error.value = 'Failed to load recommendations: ' + err.message
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    const recommendations = computed(() => {
      const backlogSkus = new Set(backlogItems.value.map(b => b.item_sku))
      const result = []

      // Priority 1 — Backlog shortages
      for (const backlog of backlogItems.value) {
        const forecast = forecasts.value.find(f => f.item_sku === backlog.item_sku)
        const quantity = backlog.quantity_needed - backlog.quantity_available
        if (quantity <= 0) continue
        result.push({
          sku: backlog.item_sku,
          name: backlog.item_name,
          priority: 1,
          priorityLabel: t('restocking.priorities.backlogShortage'),
          quantity,
          unit_cost: forecast ? forecast.unit_cost : 0,
          lead_time_days: forecast ? forecast.lead_time_days : 0,
          reason: `${quantity} units short, ${backlog.days_delayed} days delayed`
        })
      }

      // Priority 2 — Increasing demand (not in backlog)
      for (const forecast of forecasts.value) {
        if (backlogSkus.has(forecast.item_sku)) continue
        if (forecast.trend !== 'increasing') continue
        const quantity = forecast.forecasted_demand - forecast.current_demand
        if (quantity <= 0) continue
        const pct = forecast.current_demand > 0
          ? Math.round(((forecast.forecasted_demand - forecast.current_demand) / forecast.current_demand) * 100)
          : 0
        result.push({
          sku: forecast.item_sku,
          name: forecast.item_name,
          priority: 2,
          priorityLabel: t('restocking.priorities.increasingDemand'),
          quantity,
          unit_cost: forecast.unit_cost,
          lead_time_days: forecast.lead_time_days,
          reason: `Demand up ${pct}%`
        })
      }

      // Priority 3 — Stable demand (not in backlog, not decreasing)
      for (const forecast of forecasts.value) {
        if (backlogSkus.has(forecast.item_sku)) continue
        if (forecast.trend !== 'stable') continue
        const quantity = Math.ceil(forecast.current_demand * 0.1)
        result.push({
          sku: forecast.item_sku,
          name: forecast.item_name,
          priority: 3,
          priorityLabel: t('restocking.priorities.stableDemand'),
          quantity,
          unit_cost: forecast.unit_cost,
          lead_time_days: forecast.lead_time_days,
          reason: 'Buffer stock for stable demand'
        })
      }

      return result.sort((a, b) => a.priority - b.priority)
    })

    const runBudgetSelection = () => {
      const newSelected = new Set()
      let remaining = budget.value
      for (const r of recommendations.value) {
        const cost = r.quantity * r.unit_cost
        if (cost <= remaining) {
          newSelected.add(r.sku)
          remaining -= cost
        }
      }
      selectedSkus.value = newSelected
    }

    watch(budget, runBudgetSelection, { immediate: true })
    watch(recommendations, runBudgetSelection, { immediate: true })

    const selectedTotal = computed(() =>
      recommendations.value
        .filter(r => selectedSkus.value.has(r.sku))
        .reduce((sum, r) => sum + r.quantity * r.unit_cost, 0)
    )

    const remainingBudget = computed(() => budget.value - selectedTotal.value)

    const canPlaceOrder = computed(() =>
      selectedSkus.value.size > 0 && selectedTotal.value <= budget.value && !submitting.value
    )

    const backlogCount = computed(() => recommendations.value.filter(r => r.priority === 1).length)
    const increasingCount = computed(() => recommendations.value.filter(r => r.priority === 2).length)
    const totalEstimatedCost = computed(() =>
      recommendations.value.reduce((sum, r) => sum + r.quantity * r.unit_cost, 0)
    )

    const toggleItem = (sku) => {
      const newSet = new Set(selectedSkus.value)
      if (newSet.has(sku)) newSet.delete(sku)
      else newSet.add(sku)
      selectedSkus.value = newSet
    }

    const priorityBadgeClass = (priority) => {
      if (priority === 1) return 'danger'
      if (priority === 2) return 'warning'
      return 'info'
    }

    const placeOrder = async () => {
      submitting.value = true
      error.value = null
      try {
        const items = recommendations.value
          .filter(r => selectedSkus.value.has(r.sku))
          .map(r => ({
            item_sku: r.sku,
            item_name: r.name,
            quantity: r.quantity,
            unit_cost: r.unit_cost,
            lead_time_days: r.lead_time_days
          }))
        await api.submitRestockOrder(items)
        orderPlaced.value = true
      } catch (err) {
        error.value = 'Failed to submit order: ' + err.message
      } finally {
        submitting.value = false
      }
    }

    onMounted(loadData)

    return {
      t,
      loading,
      error,
      budget,
      selectedSkus,
      submitting,
      orderPlaced,
      recommendations,
      selectedTotal,
      remainingBudget,
      canPlaceOrder,
      backlogCount,
      increasingCount,
      totalEstimatedCost,
      toggleItem,
      priorityBadgeClass,
      placeOrder
    }
  }
}
</script>

<style scoped>
.budget-body {
  padding: 1rem 1.25rem 1.25rem;
}

.budget-slider {
  width: 100%;
  margin: 0.75rem 0;
}

.budget-value {
  font-size: 1.5rem;
  font-weight: 700;
  color: #0f172a;
}

.budget-meta {
  display: flex;
  gap: 2rem;
  margin-top: 0.5rem;
  font-size: 0.85rem;
  color: #64748b;
}

.row-dimmed {
  opacity: 0.45;
}

.action-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-top: 1rem;
  padding: 1rem 1.25rem 1.25rem;
  border-top: 1px solid #e2e8f0;
}

.total-display {
  font-size: 0.9rem;
  color: #64748b;
}

.total-display strong {
  color: #0f172a;
  font-size: 1rem;
}

.success-card {
  background: #f0fdf4;
  border: 1px solid #86efac;
  border-radius: 10px;
  padding: 1.5rem;
  text-align: center;
}

.success-card h3 {
  color: #166534;
  margin-bottom: 0.5rem;
}

.success-link {
  color: #2563eb;
  font-weight: 500;
}
</style>
