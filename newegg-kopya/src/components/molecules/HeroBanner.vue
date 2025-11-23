<template>
  <div class="hero-container"> 
    <div 
      class="banner-image" 
      :style="{ backgroundImage: `url(${bannerSrc})` }"> 
    </div>
  </div>
</template>

<script setup>
defineProps({ //Bu bileşen dışarıdan veri bekliyor 
  bannerSrc: { //yol
    type: String,
    required: true
  },
})
</script>

<style scoped>
.hero-container {
  width: 100%;
  background-color: #faf9f9; /* Görsel yüklenmezse veya kenarlarda boşluk kalırsa siyah zemin */
  display: flex;
  justify-content: center;
  margin-bottom: 20px;
}

.banner-image {
  width: 100%;
  max-width: 1620px; /* Geniş ekranlarda çok yayılmasını engellemek için */
  height: 200px;
  background-position: center;
  background-size: 100% 100%;
  background-repeat: no-repeat;
  position: relative;
  cursor: pointer;
}




.arrow {
  font-size: 10px;
  margin-left: 5px;
}
</style>