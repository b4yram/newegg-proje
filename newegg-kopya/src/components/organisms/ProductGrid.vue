<template>
  <section class="grid-section">
    <h3 class="grid-title">{{ title }}</h3>
    <div class="grid-container">
      
      <ProductCard 
        v-for="item in products" 
        :key="item.id" 
        :product="item" 
        @open-detail="$emit('open-product', item)"
      />

    </div>
  </section>
</template>

<script setup>
import ProductCard from '../molecules/ProductCard.vue';

defineProps({ //homepage'den gelen veriler  
  title: String,
  products: Array
})

// Sinyali tanımlama
defineEmits(['open-product'])
</script>

<style scoped>
.grid-section { padding: 20px; background-color: #f4f4f4; }
.grid-title { font-size: 22px; margin-bottom: 20px; color: #333; }
.grid-container {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 20px;
}
</style>