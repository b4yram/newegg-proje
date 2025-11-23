<template>
  <div class="nav-action">
    <div class="icon-wrapper">
      <slot name="icon">📍</slot> </div>
    
    <div class="text-content">
      <span class="small-text">{{ topText }}</span>
      <span class="bold-text">{{ bottomText }}</span>
    </div>
  </div>
</template>

<script setup>
defineProps({
  topText: {
    type: String,
    default: ''
  },
  bottomText: {
    type: String,
    required: true
  }
})
</script>

<style scoped>
.nav-action {
  display: flex;
  align-items: center;
  color: white;
  padding: 0 10px;
  cursor: pointer;
  border: 1px solid transparent;/*başlangıcta görünmez cercevesi vardır*/
  height: 100%;
}

.nav-action:hover {
  border-color: rgba(255,255,255,0.5);
  border-radius: 4px;
}

.icon-wrapper {
  font-size: 20px;
  margin-right: 8px;
}

.text-content {
  display: flex;
  flex-direction: column;
  line-height: 1.2;
}

.small-text {
  font-size: 11px;
  color: #ccc;
}

.bold-text {
  font-size: 13px;
  font-weight: 700;
}
</style>