<template>
  <div class="restocking">
    <div class="page-header">
      <h2>{{ t('restocking.title') }}</h2>
      <p>{{ t('restocking.description') }}</p>
    </div>

    <div v-if="loading" class="loading">{{ t('common.loading') }}</div>
    <div v-else-if="error" class="error">{{ error }}</div>

    <div v-else>
      <div class="card budget-card">
        <div class="card-header">
          <h3 class="card-title">{{ t('restocking.budgetAllocation') }}</h3>
        </div>
        <div class="budget-control">
          <div class="budget-display">
            <div class="budget-label">{{ t('restocking.availableBudget') }}</div>
            <div class="budget-value">{{ currencySymbol }}{{ budget.toLocaleString() }}</div>
          </div>
          <input
            type="range"
            class="budget-slider"
            v-model.number="budget"
            min="0"
            max="600000"
            step="10000"
          />
          <div class="budget-markers">
            <span>{{ currencySymbol }}0</span>
            <span>{{ currencySymbol }}300K</span>
            <span>{{ currencySymbol }}600K</span>
          </div>
        </div>
      </div>

      <div class="stats-grid">
        <div class="stat-card info">
          <div class="stat-label">{{ t('restocking.itemsRecommended') }}</div>
          <div class="stat-value">{{ recommendations.length }}</div>
        </div>
        <div class="stat-card warning">
          <div class="stat-label">{{ t('restocking.totalUnits') }}</div>
          <div class="stat-value">{{ totalUnits }}</div>
        </div>
        <div class="stat-card success">
          <div class="stat-label">{{ t('restocking.budgetUtilized') }}</div>
          <div class="stat-value">{{ currencySymbol }}{{ totalCost.toLocaleString() }}</div>
        </div>
      </div>

      <div v-if="budget === 0" class="info-message">
        {{ t('restocking.setBudget') }}
      </div>
      <div v-else-if="recommendations.length === 0" class="info-message">
        {{ t('restocking.noRecommendations') }}
      </div>

      <div v-else class="card">
        <div class="card-header">
          <h3 class="card-title">{{ t('restocking.recommendations') }} ({{ recommendations.length }})</h3>
          <button
            class="btn-primary"
            @click="placeOrder"
            :disabled="submitting || recommendations.length === 0"
          >
            {{ submitting ? t('restocking.submitting') : t('restocking.placeOrder') }}
          </button>
        </div>
        <div class="table-container">
          <table>
            <thead>
              <tr>
                <th>{{ t('restocking.table.sku') }}</th>
                <th>{{ t('restocking.table.itemName') }}</th>
                <th>{{ t('restocking.table.demandGap') }}</th>
                <th>{{ t('restocking.table.quantityToOrder') }}</th>
                <th>{{ t('restocking.table.unitPrice') }}</th>
                <th>{{ t('restocking.table.subtotal') }}</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in recommendations" :key="item.sku">
                <td><strong>{{ item.sku }}</strong></td>
                <td>{{ item.name }}</td>
                <td><span class="demand-gap">+{{ item.demandGap }}</span></td>
                <td><strong>{{ item.quantity }}</strong></td>
                <td>{{ currencySymbol }}{{ item.unitPrice.toFixed(2) }}</td>
                <td><strong>{{ currencySymbol }}{{ item.subtotal.toLocaleString() }}</strong></td>
              </tr>
            </tbody>
            <tfoot>
              <tr class="total-row">
                <td colspan="5" class="text-right"><strong>{{ t('restocking.total') }}</strong></td>
                <td><strong>{{ currencySymbol }}{{ totalCost.toLocaleString() }}</strong></td>
              </tr>
            </tfoot>
          </table>
        </div>
      </div>

      <div v-if="successMessage" class="success-message">
        {{ successMessage }}
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import { api } from '../api'
import { useI18n } from '../composables/useI18n'

export default {
  name: 'Restocking',
  setup() {
    const router = useRouter()
    const { t, currentCurrency } = useI18n()

    const loading = ref(true)
    const error = ref(null)
    const submitting = ref(false)
    const successMessage = ref('')
    const budget = ref(300000)
    const demandForecasts = ref([])
    const pricingData = ref([])

    const currencySymbol = computed(() => {
      return currentCurrency.value === 'JPY' ? '¥' : '$'
    })

    const recommendations = computed(() => {
      // Create pricing lookup map
      const priceMap = {}
      pricingData.value.forEach(p => {
        priceMap[p.sku] = p.avg_unit_price
      })

      // Calculate candidates with demand gap
      const candidates = demandForecasts.value
        .map(forecast => {
          const demandGap = forecast.forecasted_demand - forecast.current_demand
          const unitPrice = priceMap[forecast.item_sku]

          return {
            sku: forecast.item_sku,
            name: forecast.item_name,
            demandGap: demandGap,
            unitPrice: unitPrice,
            quantity: demandGap,
            subtotal: demandGap * (unitPrice || 0)
          }
        })
        .filter(item => item.demandGap > 0 && item.unitPrice != null)
        .sort((a, b) => b.demandGap - a.demandGap)

      // Greedy fill up to budget
      const selected = []
      let currentTotal = 0
      for (const item of candidates) {
        if (currentTotal + item.subtotal <= budget.value) {
          selected.push(item)
          currentTotal += item.subtotal
        }
      }
      return selected
    })

    const totalCost = computed(() => {
      return recommendations.value.reduce((sum, item) => sum + item.subtotal, 0)
    })

    const totalUnits = computed(() => {
      return recommendations.value.reduce((sum, item) => sum + item.quantity, 0)
    })

    const loadData = async () => {
      try {
        loading.value = true
        error.value = null

        const [forecastsData, pricing] = await Promise.all([
          api.getDemandForecasts(),
          api.getPricing()
        ])

        demandForecasts.value = forecastsData
        pricingData.value = pricing
      } catch (err) {
        error.value = 'Failed to load data: ' + err.message
        console.error('Load error:', err)
      } finally {
        loading.value = false
      }
    }

    const placeOrder = async () => {
      try {
        submitting.value = true

        const orderData = {
          customer: 'Internal - Warehouse Restocking',
          warehouse: 'San Francisco',
          category: 'Mixed',
          items: recommendations.value.map(item => ({
            sku: item.sku,
            name: item.name,
            quantity: item.quantity,
            unit_price: item.unitPrice
          }))
        }

        const result = await api.createOrder(orderData)
        successMessage.value = t('restocking.orderPlaced', { orderNumber: result.order_number })

        // Redirect after 2 seconds
        setTimeout(() => {
          router.push('/orders')
        }, 2000)
      } catch (err) {
        error.value = 'Failed to place order: ' + err.message
        console.error('Order error:', err)
      } finally {
        submitting.value = false
      }
    }

    onMounted(() => {
      loadData()
    })

    return {
      t,
      loading,
      error,
      submitting,
      successMessage,
      budget,
      currencySymbol,
      recommendations,
      totalCost,
      totalUnits,
      placeOrder
    }
  }
}
</script>

<style scoped>
.budget-card {
  margin-bottom: 1.5rem;
}

.budget-control {
  padding: 1rem 0;
}

.budget-display {
  text-align: center;
  margin-bottom: 1.5rem;
}

.budget-label {
  font-size: 0.875rem;
  font-weight: 600;
  color: #64748b;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  margin-bottom: 0.5rem;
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
  background: linear-gradient(to right, #e2e8f0, #2563eb);
  outline: none;
  -webkit-appearance: none;
  margin-bottom: 0.75rem;
}

.budget-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: 3px solid white;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
}

.budget-slider::-moz-range-thumb {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: 3px solid white;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
}

.budget-slider:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.budget-markers {
  display: flex;
  justify-content: space-between;
  font-size: 0.813rem;
  color: #64748b;
  font-weight: 500;
}

.demand-gap {
  color: #10b981;
  font-weight: 700;
}

.btn-primary {
  background: #2563eb;
  color: white;
  border: none;
  padding: 0.625rem 1.5rem;
  border-radius: 6px;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}

.btn-primary:hover:not(:disabled) {
  background: #1d4ed8;
  box-shadow: 0 2px 8px rgba(37, 99, 235, 0.3);
}

.btn-primary:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.text-right {
  text-align: right;
}

.total-row {
  background: #f8fafc;
  border-top: 2px solid #e2e8f0;
  font-size: 1rem;
}

.total-row td {
  padding: 1rem 0.75rem;
}

.info-message {
  background: #eff6ff;
  border: 1px solid #bfdbfe;
  color: #1e40af;
  padding: 1.5rem;
  border-radius: 8px;
  text-align: center;
  margin: 1.5rem 0;
  font-size: 0.938rem;
}

.success-message {
  background: #d1fae5;
  border: 1px solid #a7f3d0;
  color: #065f46;
  padding: 1rem;
  border-radius: 8px;
  margin-top: 1rem;
  font-size: 0.938rem;
  text-align: center;
  font-weight: 600;
}
</style>
