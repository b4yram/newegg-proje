<template>
  <div class="summary-box">
    <h3 class="summary-header">Summary</h3>
    
    <div class="summary-row">
      <span>Item(s):</span>
      <span>{{ count }}</span>
    </div>

    <div class="summary-row total-row">
      <span>Est. Total:</span>
      <span class="total-amount">${{ total.toFixed(2) }}</span>
    </div>

    <button class="checkout-btn">Secure Checkout</button>

    <div class="secure-info">
      🔒 Secure Transaction
    </div>
  </div>
</template>

<script setup>
defineProps({
  total: {
    type: Number,
    default: 0
  },
  count: {
    type: Number,
    default: 0
  }
})
</script>

<style scoped>
.summary-box {
  background: white;
  border: 1px solid #e0e0e0;
  border-radius: 4px;
  padding: 20px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.05);
  position: sticky; /* Sayfa kaydırılsa bile ekranda kalması için*/
  top: 20px;
}

.summary-header {
  margin-top: 0;
  font-size: 18px;
  border-bottom: 1px solid #eee;
  padding-bottom: 10px;
  margin-bottom: 15px;
}

.summary-row {
  display: flex;
  justify-content: space-between;
  margin-bottom: 10px;
  font-size: 14px;
  color: #333;
}

.total-row {
  margin-top: 20px;
  font-weight: bold;
  align-items: center;
}

.total-amount {
  font-size: 22px;
  color: #333;
}

.checkout-btn {
  width: 100%;
  background-color: #ffce00;
  border: none;
  border-radius: 4px;
  padding: 12px;
  font-weight: bold;
  font-size: 15px;
  cursor: pointer;
  margin-top: 20px;
  transition: background 0.2s;
}

.checkout-btn:hover {
  background-color: #ffdb4d;
}

.secure-info {
  text-align: center;
  font-size: 12px;
  color: #666;
  margin-top: 15px;
}
</style>