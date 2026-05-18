<script>
import { ref, computed, watch, onMounted } from 'vue'
import { api } from '../api'
import { useI18n } from '../composables/useI18n'
import { convertAmount } from '../utils/currency'

export default {
  name: 'Restocking',
  setup() {
    const { currentCurrency } = useI18n()

    const currencySymbol = computed(() => currentCurrency.value === 'JPY' ? '¥' : '$')

    const formatAmount = (amount) => {
      const converted = convertAmount(amount, currentCurrency.value)
      return converted.toLocaleString('en-US')
    }

    const recommendations = ref([])
    const loading = ref(false)
    const error = ref(null)
    const budget = ref(100000)
    const orderPlaced = ref(false)
    const orderNumber = ref(null)

    // Budget and estimated_cost are both raw USD; compare without conversion
    const selectedItems = computed(() => {
      let remaining = budget.value
      const result = []
      for (const item of recommendations.value) {
        if (item.estimated_cost <= remaining) {
          result.push(item)
          remaining -= item.estimated_cost
        }
      }
      return result
    })

    // Total in USD; converted to display currency at render time
    const totalCost = computed(() =>
      selectedItems.value.reduce((sum, item) => sum + item.estimated_cost, 0)
    )

    const selectedSkus = computed(() => new Set(selectedItems.value.map(i => i.sku)))

    watch(budget, () => {
      orderPlaced.value = false
    })

    const loadRecommendations = async () => {
      loading.value = true
      error.value = null
      try {
        recommendations.value = await api.getRestockingRecommendations()
      } catch (err) {
        error.value = 'Failed to load restocking recommendations'
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    const placeOrder = async () => {
      if (selectedItems.value.length === 0 || orderPlaced.value) return
      try {
        const payload = {
          items: selectedItems.value.map(i => ({
            sku: i.sku,
            item_name: i.item_name,
            quantity: i.recommended_quantity,
            unit_cost: i.unit_cost,
            lead_time_days: i.lead_time_days
          })),
          total_cost: totalCost.value
        }
        const result = await api.submitRestockingOrder(payload)
        orderNumber.value = result.order_number
        orderPlaced.value = true
      } catch (err) {
        error.value = 'Failed to place order'
        console.error(err)
      }
    }

    onMounted(() => loadRecommendations())

    return {
      currencySymbol,
      formatAmount,
      recommendations,
      loading,
      error,
      budget,
      orderPlaced,
      orderNumber,
      selectedItems,
      selectedSkus,
      totalCost,
      placeOrder
    }
  }
}
</script>

<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking</h2>
      <p>Recommend items to restock based on your available budget</p>
    </div>

    <div class="card budget-card">
      <div class="card-header">
        <h3 class="card-title">Available Budget</h3>
        <span class="budget-value">{{ currencySymbol }}{{ formatAmount(budget) }}</span>
      </div>
      <div class="budget-slider-wrap">
        <input
          type="range"
          class="budget-slider"
          v-model.number="budget"
          :min="10000"
          :max="500000"
          :step="5000"
        />
        <div class="slider-labels">
          <span>{{ currencySymbol }}{{ formatAmount(10000) }}</span>
          <span>{{ currencySymbol }}{{ formatAmount(500000) }}</span>
        </div>
      </div>
    </div>

    <div class="card">
      <div class="card-header">
        <h3 class="card-title">Recommended Items</h3>
        <span class="summary-badge">
          {{ selectedItems.length }} items &middot; {{ currencySymbol }}{{ formatAmount(totalCost) }} total
        </span>
      </div>

      <div v-if="loading" class="loading">Loading recommendations...</div>
      <div v-else-if="error" class="error">{{ error }}</div>
      <div v-else>
        <div v-if="selectedItems.length === 0 && recommendations.length === 0" class="empty-state">
          No recommendations available.
        </div>
        <div v-else>
          <div class="table-container">
            <table class="restock-table">
              <thead>
                <tr>
                  <th>Item Name</th>
                  <th>SKU</th>
                  <th>Trend</th>
                  <th class="col-num">Qty</th>
                  <th class="col-num">Unit Cost</th>
                  <th class="col-num">Total Cost</th>
                  <th class="col-num">Lead Time</th>
                </tr>
              </thead>
              <tbody>
                <tr
                  v-for="item in recommendations"
                  :key="item.sku"
                  :class="{ 'row-excluded': !selectedSkus.has(item.sku) }"
                >
                  <td class="col-name">{{ item.item_name }}</td>
                  <td class="col-sku">{{ item.sku }}</td>
                  <td>
                    <span :class="['badge', item.trend]">{{ item.trend }}</span>
                  </td>
                  <td class="col-num">{{ item.recommended_quantity.toLocaleString('en-US') }}</td>
                  <td class="col-num">{{ currencySymbol }}{{ formatAmount(item.unit_cost) }}</td>
                  <td class="col-num"><strong>{{ currencySymbol }}{{ formatAmount(item.estimated_cost) }}</strong></td>
                  <td class="col-num">{{ item.lead_time_days }}d</td>
                </tr>
              </tbody>
            </table>
          </div>

          <div v-if="recommendations.length === 0" class="no-items">
            No items fit within the current budget.
          </div>
          <div v-else-if="selectedItems.length === 0" class="no-items">
            No items fit within the current budget.
          </div>

          <div class="budget-bar-wrap">
            <div class="budget-bar-label">
              <span>Budget used: {{ currencySymbol }}{{ formatAmount(totalCost) }} / {{ currencySymbol }}{{ formatAmount(budget) }}</span>
            </div>
            <div class="budget-bar-track">
              <div
                class="budget-bar-fill"
                :style="{ width: Math.min(100, budget > 0 ? (totalCost / budget) * 100 : 0) + '%' }"
              ></div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="order-actions">
      <button
        class="btn-place-order"
        :disabled="selectedItems.length === 0 || orderPlaced"
        @click="placeOrder"
      >
        {{ orderPlaced ? 'Order Placed' : 'Place Order' }}
      </button>
      <div v-if="orderPlaced" class="order-success">
        Order {{ orderNumber }} submitted successfully. View it in the Orders tab.
      </div>
    </div>
  </div>
</template>

<style scoped>
.restocking {
  padding: 0;
}

.budget-card .card-header {
  margin-bottom: 1rem;
}

.budget-value {
  font-size: 1.25rem;
  font-weight: 700;
  color: #2563eb;
}

.budget-slider-wrap {
  padding: 0 0.25rem;
}

.budget-slider {
  width: 100%;
  accent-color: #2563eb;
  cursor: pointer;
  height: 6px;
}

.slider-labels {
  display: flex;
  justify-content: space-between;
  margin-top: 0.5rem;
  font-size: 0.813rem;
  color: #64748b;
}

.summary-badge {
  background: #ede9fe;
  color: #4c1d95;
  padding: 0.313rem 0.875rem;
  border-radius: 6px;
  font-size: 0.813rem;
  font-weight: 600;
}

.restock-table {
  width: 100%;
  table-layout: auto;
}

.col-name {
  max-width: 220px;
}

.col-sku {
  white-space: nowrap;
  color: #64748b;
  font-size: 0.813rem;
}

.col-num {
  text-align: right;
  white-space: nowrap;
}

.row-excluded {
  opacity: 0.4;
}

.no-items {
  text-align: center;
  padding: 2rem;
  color: #94a3b8;
  font-size: 0.938rem;
}

.budget-bar-wrap {
  margin-top: 1.25rem;
  padding-top: 1rem;
  border-top: 1px solid #e2e8f0;
}

.budget-bar-label {
  font-size: 0.813rem;
  color: #64748b;
  margin-bottom: 0.5rem;
}

.budget-bar-track {
  width: 100%;
  height: 8px;
  background: #e2e8f0;
  border-radius: 4px;
  overflow: hidden;
}

.budget-bar-fill {
  height: 100%;
  background: #2563eb;
  border-radius: 4px;
  transition: width 0.3s ease;
}

.order-actions {
  display: flex;
  align-items: center;
  gap: 1.25rem;
  margin-bottom: 1.5rem;
}

.btn-place-order {
  padding: 0.625rem 1.75rem;
  background: #2563eb;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
}

.btn-place-order:hover:not(:disabled) {
  background: #1d4ed8;
}

.btn-place-order:disabled {
  background: #94a3b8;
  cursor: not-allowed;
}

.order-success {
  font-size: 0.938rem;
  color: #059669;
  font-weight: 500;
  background: #d1fae5;
  padding: 0.5rem 1rem;
  border-radius: 6px;
  border: 1px solid #6ee7b7;
}
</style>
