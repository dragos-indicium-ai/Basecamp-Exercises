<template>
  <div class="restocking-view">
    <div class="page-header">
      <h2>{{ t('restocking.title') }}</h2>
      <p>{{ t('restocking.description') }}</p>
    </div>

    <div v-if="loading" class="loading">{{ t('common.loading') }}</div>
    <div v-else-if="error" class="error-message">{{ error }}</div>
    <div v-else>
      <!-- Budget Slider -->
      <div class="card budget-section">
        <h3 class="card-title">{{ t('restocking.budget') }}</h3>
        <div class="budget-display">
          <span class="budget-value">{{ currencySymbol }}{{ budget.toLocaleString() }}</span>
        </div>
        <input
          type="range"
          class="budget-slider"
          :min="0"
          :max="100000"
          :step="1000"
          v-model.number="budget"
          @change="loadRecommendations"
        />
        <div class="slider-labels">
          <span>{{ currencySymbol }}0</span>
          <span>{{ currencySymbol }}100,000</span>
        </div>
      </div>

      <!-- Stats Cards -->
      <div class="stats-grid">
        <div class="stat-card">
          <div class="stat-label">{{ t('restocking.itemsRecommended') }}</div>
          <div class="stat-value">{{ recommendations.length }}</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">{{ t('restocking.totalCost') }}</div>
          <div class="stat-value">{{ currencySymbol }}{{ totalCost.toLocaleString() }}</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">{{ t('restocking.budgetRemaining') }}</div>
          <div class="stat-value">{{ currencySymbol }}{{ budgetRemaining.toLocaleString() }}</div>
        </div>
      </div>

      <!-- Success State (after order placed) -->
      <div v-if="submittedOrder" class="card success-card">
        <h3 class="card-title">{{ t('restocking.orderPlaced') }}</h3>
        <div class="order-details">
          <div class="order-detail-item">
            <span class="detail-label">{{ t('restocking.orderNumber') }}:</span>
            <span class="detail-value">{{ submittedOrder.order_number }}</span>
          </div>
          <div class="order-detail-item">
            <span class="detail-label">{{ t('restocking.expectedDelivery') }}:</span>
            <span class="detail-value">{{ formatDate(submittedOrder.expected_delivery) }}</span>
          </div>
          <div class="order-detail-item">
            <span class="detail-label">{{ t('restocking.leadTime') }}:</span>
            <span class="detail-value">{{ submittedOrder.lead_time_days }} {{ t('restocking.days') }}</span>
          </div>
        </div>
      </div>

      <!-- Recommendations Table -->
      <div class="card">
        <h3 class="card-title">{{ t('restocking.title') }}</h3>
        <div v-if="recommendations.length === 0" class="no-recommendations">
          {{ t('restocking.noRecommendations') }}
        </div>
        <div v-else class="table-container">
          <table>
            <thead>
              <tr>
                <th>{{ t('restocking.table.sku') }}</th>
                <th>{{ t('restocking.table.itemName') }}</th>
                <th>{{ t('restocking.table.quantity') }}</th>
                <th>{{ t('restocking.table.unitCost') }}</th>
                <th>{{ t('restocking.table.totalCost') }}</th>
                <th>{{ t('restocking.table.trend') }}</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in recommendations" :key="item.item_sku">
                <td>{{ item.item_sku }}</td>
                <td>{{ translateProductName(item.item_name) }}</td>
                <td>{{ item.forecasted_demand }}</td>
                <td>{{ currencySymbol }}{{ item.unit_cost.toLocaleString() }}</td>
                <td>{{ currencySymbol }}{{ item.total_cost.toLocaleString() }}</td>
                <td>
                  <span
                    :class="['badge', item.trend]"
                  >
                    {{ item.trend }}
                  </span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>

        <!-- Place Order Button -->
        <div v-if="!submittedOrder" class="action-section">
          <button
            class="btn-place-order"
            :disabled="recommendations.length === 0 || isSubmitting"
            @click="submitOrder"
          >
            {{ isSubmitting ? t('common.loading') : t('restocking.placeOrder') }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { useI18n } from '../composables/useI18n'
import { api } from '../api'

const { t, currentLocale, currentCurrency, translateProductName } = useI18n()

const currencySymbol = computed(() => currentCurrency.value === 'JPY' ? '¥' : '$')

const loading = ref(true)
const error = ref(null)
const budget = ref(50000)
const recommendations = ref([])
const totalCost = ref(0)
const budgetRemaining = ref(0)
const isSubmitting = ref(false)
const submittedOrder = ref(null)

const loadRecommendations = async () => {
  try {
    loading.value = true
    error.value = null
    const data = await api.getRestockingRecommendations(budget.value)
    recommendations.value = data.recommendations
    totalCost.value = data.total_cost
    budgetRemaining.value = data.budget_remaining
  } catch (err) {
    error.value = 'Failed to load recommendations: ' + err.message
    console.error(err)
  } finally {
    loading.value = false
  }
}

const submitOrder = async () => {
  try {
    isSubmitting.value = true
    error.value = null

    // Prepare order data
    const orderData = {
      budget: budget.value,
      items: recommendations.value.map(item => ({
        sku: item.item_sku,
        name: item.item_name,
        quantity: item.forecasted_demand,
        unit_cost: item.unit_cost
      }))
    }

    const order = await api.submitRestockingOrder(orderData)
    submittedOrder.value = order
  } catch (err) {
    error.value = 'Failed to submit order: ' + err.message
    console.error(err)
  } finally {
    isSubmitting.value = false
  }
}

const formatDate = (dateString) => {
  const date = new Date(dateString)
  if (isNaN(date.getTime())) {
    return dateString
  }
  return date.toLocaleDateString(currentLocale.value === 'ja' ? 'ja-JP' : 'en-US')
}

onMounted(loadRecommendations)
</script>

<style scoped>
.restocking-view {
  max-width: 1400px;
  margin: 0 auto;
}

.budget-section {
  margin-bottom: 1.5rem;
}

.budget-display {
  text-align: center;
  margin: 1rem 0;
}

.budget-value {
  font-size: 2.5rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
}

.budget-slider {
  width: 100%;
  height: 8px;
  border-radius: 4px;
  background: linear-gradient(to right, #e2e8f0 0%, #3b82f6 100%);
  outline: none;
  -webkit-appearance: none;
  appearance: none;
  cursor: pointer;
}

.budget-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  background: #3b82f6;
  cursor: pointer;
  box-shadow: 0 2px 6px rgba(59, 130, 246, 0.4);
  transition: all 0.2s ease;
}

.budget-slider::-webkit-slider-thumb:hover {
  background: #2563eb;
  box-shadow: 0 4px 12px rgba(59, 130, 246, 0.6);
}

.budget-slider::-moz-range-thumb {
  width: 24px;
  height: 24px;
  border-radius: 50%;
  background: #3b82f6;
  cursor: pointer;
  border: none;
  box-shadow: 0 2px 6px rgba(59, 130, 246, 0.4);
  transition: all 0.2s ease;
}

.budget-slider::-moz-range-thumb:hover {
  background: #2563eb;
  box-shadow: 0 4px 12px rgba(59, 130, 246, 0.6);
}

.slider-labels {
  display: flex;
  justify-content: space-between;
  margin-top: 0.5rem;
  font-size: 0.875rem;
  color: #64748b;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1rem;
  margin-bottom: 1.5rem;
}

.success-card {
  background: #d1fae5;
  border-color: #10b981;
  margin-bottom: 1.5rem;
}

.success-card .card-title {
  color: #065f46;
}

.order-details {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  margin-top: 1rem;
}

.order-detail-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.5rem 0;
  border-bottom: 1px solid #a7f3d0;
}

.order-detail-item:last-child {
  border-bottom: none;
}

.detail-label {
  font-weight: 600;
  color: #065f46;
  font-size: 0.875rem;
}

.detail-value {
  font-weight: 700;
  color: #0f172a;
}

.no-recommendations {
  text-align: center;
  padding: 3rem;
  color: #64748b;
  font-size: 0.938rem;
}

.action-section {
  margin-top: 1.5rem;
  padding-top: 1.5rem;
  border-top: 1px solid #e2e8f0;
  display: flex;
  justify-content: flex-end;
}

.btn-place-order {
  background: #10b981;
  color: white;
  border: none;
  padding: 0.875rem 2rem;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
  box-shadow: 0 2px 6px rgba(16, 185, 129, 0.3);
}

.btn-place-order:hover:not(:disabled) {
  background: #059669;
  box-shadow: 0 4px 12px rgba(16, 185, 129, 0.4);
  transform: translateY(-1px);
}

.btn-place-order:disabled {
  background: #cbd5e1;
  cursor: not-allowed;
  box-shadow: none;
  transform: none;
}

.error-message {
  background: #fef2f2;
  border: 1px solid #fecaca;
  color: #991b1b;
  padding: 1rem;
  border-radius: 8px;
  margin-bottom: 1rem;
  font-size: 0.938rem;
}
</style>
