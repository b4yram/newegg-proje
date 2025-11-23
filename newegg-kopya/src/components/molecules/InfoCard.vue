<template>
  <div class="info-card">
    <div class="card-header"> 
      <h3 class="card-title">
        <slot name="icon"></slot>
        {{ title }}
      </h3>
      <a v-if="linkText" href="#" class="card-link">{{ linkText }} ▶</a>
    </div>
    <div class="card-body">
      <slot></slot>
    </div>
  </div>
</template>

<script setup>//dışarıdan hangi verilerin gelecğini kabul eder
defineProps({
  title: { type: String, required: true },
  linkText: { type: String, default: '' }//opsiyonel
})
</script>

<style scoped>
.info-card {
  min-width: 380px;
  height: 260px;
  background-color: #ffffff;
  border-radius: 8px;
  padding: 20px;
  display: flex;
  flex-direction: column;
  color: rgb(15, 15, 15);
  flex-shrink: 0;
  border: 1px solid #272525;
}
.card-header { display: flex; justify-content: space-between; margin-bottom: 15px; }
.card-title { font-size: 18px; font-weight: 700; margin: 0; display: flex; gap: 8px; }
.card-link { font-size: 12px; color: #ccc; text-decoration: none; }
.card-body { flex: 1; display: flex; flex-direction: column; justify-content: center; }
</style>