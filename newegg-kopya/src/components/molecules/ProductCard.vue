<template>
  <div class="product-card">
    
    <div class="image-container" @click="$emit('open-detail', product)">
      <img :src="product.image" :alt="product.title" class="prod-img" style="cursor:pointer" />
    </div>

    <div class="info-container">
      <a href="#" class="prod-title" @click.prevent="$emit('open-detail', product)">
        {{ product.title }}</a>
      
      <div class="rating">
        ⭐⭐⭐⭐☆ <span class="count">({{ product.reviewCount }})</span>
      </div>

      <div class="price-section">
        <div v-if="product.oldPrice" class="old-price">${{ product.oldPrice }}</div>
        <div class="current-price">
          ${{ Number(product.price).toFixed(2) }}
        </div>
      </div>

      <div class="shipping-info">
        {{ product.shipping }}
      </div>
      
      <button class="add-btn">Add to cart</button>
    </div>
  </div>
</template>

<script setup>
defineProps({//dışarıdan ürün objesi bekliyor
  product: {
    type: Object,
    required: true
  }
})
defineEmits(['open-detail'])//ürün detayını açma sinyali
</script>

<style scoped>
.product-card {
  background: white;
  border: 1px solid #e0e0e0;
  border-radius: 4px;
  width: 220px; /* Kart genişliği */
  padding: 15px;
  display: flex;
  flex-direction: column;
  transition: box-shadow 0.2s;
  box-sizing: border-box;
}

.product-card:hover {
  box-shadow: 0 4px 12px rgba(0,0,0,0.15);
  border-color: #ccc;
}

.image-container {
  height: 160px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 10px;
  cursor: pointer;
}

.prod-img {
  max-width: 100%;
  max-height: 100%;
  object-fit: contain;
}

.prod-title {
  font-size: 13px;
  color: #333;
  text-decoration: none;
  
  /* Çoklu satır kesme */
  display: -webkit-box;          /* Eski/Mevcut tarayıcılar için gerekli */
  -webkit-line-clamp: 2;         
  line-clamp: 2;                 
  -webkit-box-orient: vertical;  /* Kutu yönü */
  
  overflow: hidden;              /* Taşanı gizle */
  line-height: 1.4;
}

.prod-title:hover {
  color: #0056b3;
  text-decoration: underline;
}

.rating {
  font-size: 12px;
  color: #f5a623;
  margin: 5px 0;
}

.count {
  color: #999;
}

/* Fiyat Stillemesi (Newegg Tarzı) */
.price-section {
  margin-top: auto; /* Alta itmek için */
}

.old-price {
  font-size: 12px;
  text-decoration: line-through;
  color: #999;
}

.current-price {
  font-weight: 700;
  color: #333;
  font-size: 24px; /* Tüm fiyat aynı boyutta olsun */
  line-height: 1;
}

.shipping-info {
  font-size: 12px;
  color: #333;
  margin: 5px 0 10px 0;
}

.add-btn {
  width: 100%;
  background-color: #ffce00;
  border: none;
  border-radius: 20px;
  padding: 8px 0;
  font-weight: bold;
  cursor: pointer;
  font-size: 14px;
}
.add-btn:hover {
  background-color: #ffd700;
}
</style>