<template>
  <div v-if="isOpen" class="modal-overlay" @click.self="$emit('close')">
    <div class="modal">
      <div class="modal-header">
        <h3 class="modal-title">{{ mode === 'create' ? 'Create Purchase Order' : 'Purchase Order Details' }}</h3>
        <button class="modal-close" @click="$emit('close')" aria-label="Close">
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor">
            <path fill-rule="evenodd" d="M4.293 4.293a1 1 0 011.414 0L10 8.586l4.293-4.293a1 1 0 111.414 1.414L11.414 10l4.293 4.293a1 1 0 01-1.414 1.414L10 11.414l-4.293 4.293a1 1 0 01-1.414-1.414L8.586 10 4.293 5.707a1 1 0 010-1.414z" clip-rule="evenodd" />
          </svg>
        </button>
      </div>

      <!-- Backlog item summary -->
      <div v-if="backlogItem" class="backlog-summary">
        <div class="summary-row">
          <span class="summary-label">Item</span>
          <span class="summary-value">{{ backlogItem.item_name }}</span>
        </div>
        <div class="summary-row">
          <span class="summary-label">SKU</span>
          <span class="summary-value mono">{{ backlogItem.item_sku }}</span>
        </div>
        <div class="summary-row">
          <span class="summary-label">Shortage</span>
          <span class="summary-value">
            <span class="badge danger">
              {{ Math.abs((backlogItem.quantity_needed || 0) - (backlogItem.quantity_available || 0)) }} units short
            </span>
          </span>
        </div>
      </div>

      <!-- Create mode: form -->
      <form v-if="mode === 'create'" @submit.prevent="handleSubmit" class="modal-form">
        <div class="form-group">
          <label class="form-label" for="po-supplier">Supplier Name</label>
          <input
            id="po-supplier"
            v-model="form.supplier"
            type="text"
            class="form-input"
            placeholder="Enter supplier name"
            required
          />
        </div>

        <div class="form-group">
          <label class="form-label" for="po-delivery">Expected Delivery Date</label>
          <input
            id="po-delivery"
            v-model="form.expectedDelivery"
            type="date"
            class="form-input"
            required
          />
        </div>

        <div class="form-group">
          <label class="form-label" for="po-notes">Notes</label>
          <textarea
            id="po-notes"
            v-model="form.notes"
            class="form-textarea"
            placeholder="Optional notes for the supplier..."
            rows="3"
          ></textarea>
        </div>

        <div class="modal-actions">
          <button type="button" class="btn-secondary" @click="$emit('close')">Cancel</button>
          <button type="submit" class="btn-primary" :disabled="!form.supplier || !form.expectedDelivery">
            Create PO
          </button>
        </div>
      </form>

      <!-- View mode: display existing PO details -->
      <div v-else-if="mode === 'view' && backlogItem && backlogItem.purchase_order" class="po-details">
        <div class="detail-row">
          <span class="detail-label">PO ID</span>
          <span class="detail-value mono">{{ backlogItem.purchase_order.id }}</span>
        </div>
        <div class="detail-row">
          <span class="detail-label">Supplier</span>
          <span class="detail-value">{{ backlogItem.purchase_order.supplier }}</span>
        </div>
        <div class="detail-row">
          <span class="detail-label">Status</span>
          <span class="detail-value">
            <span class="badge info">{{ backlogItem.purchase_order.status || 'Pending' }}</span>
          </span>
        </div>
        <div class="detail-row">
          <span class="detail-label">Expected Delivery</span>
          <span class="detail-value">{{ formatDate(backlogItem.purchase_order.expectedDelivery) }}</span>
        </div>
        <div v-if="backlogItem.purchase_order.notes" class="detail-row">
          <span class="detail-label">Notes</span>
          <span class="detail-value">{{ backlogItem.purchase_order.notes }}</span>
        </div>

        <div class="modal-actions">
          <button type="button" class="btn-secondary" @click="$emit('close')">Close</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, watch } from 'vue'

export default {
  name: 'PurchaseOrderModal',
  props: {
    isOpen: {
      type: Boolean,
      default: false
    },
    backlogItem: {
      type: Object,
      default: null
    },
    mode: {
      type: String,
      default: 'create' // 'create' | 'view'
    }
  },
  emits: ['close', 'po-created'],
  setup(props, { emit }) {
    const form = ref({
      supplier: '',
      expectedDelivery: '',
      notes: ''
    })

    // Reset form when modal opens in create mode
    watch(() => props.isOpen, (open) => {
      if (open && props.mode === 'create') {
        form.value = { supplier: '', expectedDelivery: '', notes: '' }
      }
    })

    const handleSubmit = () => {
      if (!form.value.supplier || !form.value.expectedDelivery) return

      const poData = {
        backlog_item_id: props.backlogItem?.id,
        id: `PO-${Date.now()}`,
        supplier: form.value.supplier,
        expectedDelivery: form.value.expectedDelivery,
        notes: form.value.notes,
        status: 'Pending'
      }

      emit('po-created', poData)
    }

    const formatDate = (dateString) => {
      if (!dateString) return '-'
      const date = new Date(dateString)
      if (isNaN(date.getTime())) return dateString
      return date.toLocaleDateString('en-US', { month: 'short', day: 'numeric', year: 'numeric' })
    }

    return {
      form,
      handleSubmit,
      formatDate
    }
  }
}
</script>

<style scoped>
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(15, 23, 42, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  padding: 1rem;
}

.modal {
  background: white;
  border-radius: 12px;
  border: 1px solid #e2e8f0;
  box-shadow: 0 20px 60px rgba(15, 23, 42, 0.2);
  width: 100%;
  max-width: 480px;
  overflow: hidden;
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.25rem 1.5rem;
  border-bottom: 1px solid #e2e8f0;
}

.modal-title {
  font-size: 1rem;
  font-weight: 700;
  color: #0f172a;
  margin: 0;
}

.modal-close {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  background: transparent;
  border: none;
  border-radius: 6px;
  color: #64748b;
  cursor: pointer;
  transition: all 0.15s;
}

.modal-close:hover {
  background: #f1f5f9;
  color: #0f172a;
}

.modal-close svg {
  width: 18px;
  height: 18px;
}

.backlog-summary {
  padding: 1rem 1.5rem;
  background: #f8fafc;
  border-bottom: 1px solid #e2e8f0;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.summary-row {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.summary-label {
  width: 80px;
  font-size: 0.75rem;
  font-weight: 600;
  color: #64748b;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  flex-shrink: 0;
}

.summary-value {
  font-size: 0.875rem;
  color: #0f172a;
  font-weight: 500;
}

.modal-form,
.po-details {
  padding: 1.5rem;
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 0.375rem;
}

.form-label {
  font-size: 0.813rem;
  font-weight: 600;
  color: #374151;
}

.form-input,
.form-textarea {
  padding: 0.625rem 0.875rem;
  border: 1px solid #cbd5e1;
  border-radius: 8px;
  font-size: 0.875rem;
  color: #0f172a;
  background: #fff;
  transition: all 0.2s;
  font-family: inherit;
}

.form-input:focus,
.form-textarea:focus {
  outline: none;
  border-color: #3b82f6;
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.1);
}

.form-textarea {
  resize: vertical;
  min-height: 80px;
}

.detail-row {
  display: flex;
  align-items: flex-start;
  gap: 1rem;
}

.detail-label {
  width: 120px;
  font-size: 0.75rem;
  font-weight: 600;
  color: #64748b;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  flex-shrink: 0;
  padding-top: 0.125rem;
}

.detail-value {
  font-size: 0.875rem;
  color: #0f172a;
  font-weight: 500;
}

.modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 0.75rem;
  padding-top: 0.5rem;
  border-top: 1px solid #f1f5f9;
}

.btn-primary {
  padding: 0.625rem 1.5rem;
  background: #3b82f6;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 0.875rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
}

.btn-primary:hover:not(:disabled) {
  background: #2563eb;
}

.btn-primary:disabled {
  background: #94a3b8;
  cursor: not-allowed;
}

.btn-secondary {
  padding: 0.625rem 1.25rem;
  background: white;
  color: #374151;
  border: 1px solid #d1d5db;
  border-radius: 8px;
  font-size: 0.875rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s;
}

.btn-secondary:hover {
  background: #f9fafb;
  border-color: #9ca3af;
}

.mono {
  font-family: 'Monaco', 'Courier New', monospace;
  font-size: 0.813rem;
}
</style>
