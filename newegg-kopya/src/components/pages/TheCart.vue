<template>
  <div class="cart-page">
    <h2 class="page-header">Shopping Cart</h2>

    <div v-if="cartItems.length === 0" class="empty-cart">
      <h3>Your cart is empty</h3>
      <button @click="$emit('go-home')" class="continue-btn">Continue Shopping</button>
    </div>

    <div v-else class="cart-layout">
      <div class="cart-list">
        <CartItem 
          v-for="item in cartItems" 
          :key="item.id" 
          :item="item"
          @remove="$emit('remove-item', item.id)" 
        />
      </div>

      <div class="cart-sidebar">
        <CartSummary 
          :total="cartTotal" 
          :count="cartItems.length" 
        />
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue';
// Alt bileşenleri import etmek için
import CartItem from '../molecules/CartItem.vue';
import CartSummary from '../organisms/CartSummary.vue';

const props = defineProps({
  cartItems: {
    type: Array,
    default: () => []
  }
})

defineEmits(['remove-item', 'go-home'])

// Toplam tutarı hesapla
const cartTotal = computed(() => {
  return props.cartItems.reduce((sum, item) => sum + item.price, 0);
});
</script>

<style scoped>
.cart-page {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
  font-family: 'Open Sans', sans-serif;
}

.page-header {
  font-size: 24px;
  margin-bottom: 20px;
  border-bottom: 1px solid #eee;
  padding-bottom: 10px;
}

.cart-layout {
  display: grid;
  grid-template-columns: 1fr 320px; /* Sol taraf esnek, Sağ taraf 320px sabit */
  gap: 30px;
}

.empty-cart {
  text-align: center;
  padding: 80px;
  background: white;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.05);
}

.continue-btn {
  background-color: #ffce00;
  border: none;
  padding: 12px 24px;
  font-weight: bold;
  cursor: pointer;
  border-radius: 4px;
  margin-top: 15px;
  font-size: 14px;
}
.continue-btn:hover { background-color: #ffdb4d; }

@media (max-width: 900px) {
  .cart-layout {
    grid-template-columns: 1fr; /* Mobilde alt alta düşsün */
  }
}
</style>