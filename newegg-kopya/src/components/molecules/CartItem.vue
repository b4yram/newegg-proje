<template>
  <div class="cart-item">
    <div class="item-image">
      <img :src="item.image" :alt="item.title">
    </div>

    <div class="item-details">
      <h4 class="item-title">{{ item.title }}</h4>
      
      <div class="item-meta">
        <span class="stock-label">In Stock</span>
        <span class="shipping-label">{{ item.shipping }}</span>
      </div>

      <div class="action-buttons">
        <button class="link-btn" @click="$emit('remove')">Remove</button>
        <button class="link-btn">Save for Later</button>
      </div>
    </div>

    <div class="item-pricing">
      <div class="price">${{ item.price }}</div>
      <div class="qty-select">
        <label>Qty:</label>
        <select>
          <option>1</option>
          <option>2</option>
          <option>3</option>
        </select>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  item: {
    type: Object,
    required: true
  }
})

// Silme sinyali göndereceğini belirtiyoruz
defineEmits(['remove'])
</script>

<style scoped>
.cart-item {
  display: flex;
  background: white;
  border: 1px solid #e0e0e0;
  border-radius: 4px;
  padding: 15px;
  margin-bottom: 15px;
  gap: 15px;
}

.item-image img {
  width: 90px;
  height: 90px;
  object-fit: contain;
  border: 1px solid #f0f0f0;
}

.item-details {
  flex: 1; /* Ortadaki boşluğu kapla */
  display: flex;
  flex-direction: column;
}

.item-title {
  font-size: 14px;
  margin: 0 0 5px 0;
  color: #333;
  line-height: 1.4;
  
  /* Başlık çok uzunsa 2 satırda kes */
  display: -webkit-box;
  -webkit-line-clamp: 2;
  line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.stock-label {
  color: #2c8608; /* Yeşil */
  font-size: 12px;
  font-weight: bold;
  display: block;
  margin-bottom: 2px;
}

.shipping-label {
  font-size: 12px;
  color: #666;
}

.action-buttons {
  margin-top: auto; /* En alta it */
  padding-top: 10px;
}

.link-btn {
  background: none;
  border: none;
  color: #333;
  font-size: 12px;
  cursor: pointer;
  margin-right: 15px;
  padding: 0;
  text-decoration: underline;
}
.link-btn:hover { color: #0056b3; }

.item-pricing {
  text-align: right;
  min-width: 80px;
}

.price {
  font-size: 18px;
  font-weight: 700;
  color: #333;
  margin-bottom: 10px;
}

.qty-select {
  font-size: 12px;
}
</style>