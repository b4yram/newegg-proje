<template>
  <div class="product-detail-page">
    
    <div class="top-bar">
      <button @click="$emit('go-back')" class="back-link">‹ Back to Search Results</button>
    </div>

    <div class="detail-container">
      
      <div class="image-column">
        <img :src="product.image" :alt="product.title" class="main-image" />
      </div>

      <div class="info-column">
        
        <div class="brand-row">
          <span class="rating">⭐⭐⭐⭐⭐ (26)</span>
        </div>
        
        <h1 class="product-title">{{ product.title }}</h1>

        <div class="price-area">
          ${{ Number(product.price).toFixed(2) }}
        </div>

        <ul class="specs-list">
          <li>16GB 256-Bit GDDR6</li>
          <li>Boost Clock 2970 MHz</li>
          <li>1 x HDMI 2.1, 3 x DisplayPort 2.1</li>
          <li>PCI Express 5.0 x16</li>
        </ul>

        <button class="add-to-cart-btn">
          Add to Cart 🛒
        </button>

      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  product: {
    type: Object,
    required: true
  }
})
defineEmits(['go-back', 'add-to-cart'])
</script>

<style scoped>
.product-detail-page {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
  font-family: 'Open Sans', sans-serif;
  background: white;
}

.top-bar { margin-bottom: 20px; }
.back-link {
  background: none;
  border: none;
  color: #0056b3;
  cursor: pointer;
  font-size: 14px;
}
.back-link:hover { text-decoration: underline; }

.detail-container {
  display: flex;
  gap: 40px;
}

/* Sol Taraf */
.image-column {
  flex: 1;
  display: flex;
  justify-content: center;
  align-items: flex-start;
}
.main-image {
  max-width: 100%;
  max-height: 500px;
  object-fit: contain;
}

/* Sağ Taraf */
.info-column {
  flex: 1.2;
}

.brand-row {
  display: flex;
  justify-content: space-between;
  margin-bottom: 10px;
  font-size: 13px;
  color: #666;
}
.brand { font-weight: bold; color: #ff6600; } /* Örnek renk */

.product-title {
  font-size: 20px;
  font-weight: 700;
  line-height: 1.3;
  color: #333;
  margin-bottom: 20px;
}

.price-area {
  font-size: 28px;
  font-weight: bold;
  color: #333;
  margin-bottom: 20px;
}

.trade-in-banner {
  background-color: #e6f0ff;
  border: 1px solid #cce0ff;
  padding: 15px;
  border-radius: 4px;
  margin-bottom: 20px;
  font-size: 14px;
  color: #333;
}

.specs-list {
  list-style-type: disc;
  padding-left: 20px;
  margin-bottom: 30px;
  color: #444;
  font-size: 14px;
  line-height: 1.6;
}

.add-to-cart-btn {
  background-color: #ffce00;
  border: none;
  width: 100%;
  padding: 15px;
  font-size: 18px;
  font-weight: bold;
  border-radius: 4px;
  cursor: pointer;
  transition: background 0.2s;
}
.add-to-cart-btn:hover { background-color: #ffdb4d; }

@media (max-width: 768px) {
  .detail-container { flex-direction: column; }
}
</style>