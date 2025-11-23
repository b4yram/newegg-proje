<template> 
  <div class="carousel-wrapper">
    <h2 v-if="title" class="section-title">{{ title }}</h2>
    
    <div class="slider-container">
      <button class="nav-btn left" @click="slide('left')">‹</button>

      <div class="track" ref="track">
        <slot></slot>
      </div>

      <button class="nav-btn right" @click="slide('right')">›</button>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';

defineProps({
  title: String
});

const track = ref(null);

const slide = (direction) => {
  if (!track.value) return;//div elementini yakalar
  
  // Bir kerede kaydırılacak mesafe (bir kart genişliği + boşluk)
  const scrollAmount = 420; 

  if (direction === 'left') {
    track.value.scrollLeft -= scrollAmount;
  } else {
    track.value.scrollLeft += scrollAmount;
  }
};
</script>

<style scoped>
.carousel-wrapper {
  margin: 20px 0;
  padding: 0 20px; /* Dış boşluk */
}

.section-title {
  font-size: 20px;
  margin-bottom: 10px;
  color: #333;
}

.slider-container {
  position: relative;
  display: flex;
  align-items: center;
}

.track {
  display: flex;/*yatay hizalama*/
  gap: 20px;
  overflow-x: auto;
  scroll-behavior: smooth; 
  
  /* Scrollbar'ı tamamen gizlemek için */
  scrollbar-width: none; 
  -ms-overflow-style: none; 
}
.track::-webkit-scrollbar {/*Firefox için*/
  display: none; 
}

.nav-btn {
  position: absolute;
  background-color: rgba(255, 255, 255, 0.8);
  border: 1px solid #ccc;
  width: 40px;
  height: 60px;
  font-size: 30px;
  color: #333;
  cursor: pointer;
  z-index: 10;/* Butonun üstte görünmesi için */
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 2px 5px rgba(0,0,0,0.1);
  transition: all 0.2s;
}

.nav-btn:hover {
  background-color: white;
  box-shadow: 0 4px 8px rgba(0,0,0,0.2);
}

/* Buton Konumları */
.left { left: -15px; }
.right { right: -15px; }
</style>