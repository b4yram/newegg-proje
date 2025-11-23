<template>
  <div class="search-bar-wrapper">
    <input 
      type="text" 
      :placeholder="placeholder" 
      class="search-input"
    />
    <button class="search-btn">
      🔍
    </button>
  </div>
</template>

<script setup>
defineProps({
  placeholder: {
    type: String,
    default: 'Search...'
  }
})
</script>

<style scoped>
.search-bar-wrapper {
  display: flex;
  flex: 1; /* Boş alanı doldurması için */
  max-width: 800px;
  margin: 0 20px;
}

.search-input {
  width: 100%;
  padding: 8px 12px;
  border-radius: 4px 0 0 4px;
  border: none;
  outline: none;
}
  /*arama çubugu*/
.search-btn {
  background-color: #daa520; 
  border: none;
  width: 40px;
  border-radius: 0 4px 4px 0;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
}

.search-btn:hover {
  background-color: #c7951b;
}
</style>