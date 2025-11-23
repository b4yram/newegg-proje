<template>
  <div class="footer-column">
    <h4 class="column-title">{{ title }}</h4>
    <ul class="link-list">
      <li v-for="(link, index) in links" :key="index" class="list-item">
        <a href="#" class="footer-link">{{ link }}</a>
      </li>
    </ul>
  </div>
</template>
         
<script setup>
defineProps({
  title: {
    type: String,
    required: true
  },
  links: {
    type: Array,
    default: () => []
  }
})
</script>

<style scoped>
.footer-column {
  margin-bottom: 20px;
}

.column-title {
  color: #fff;
  font-size: 14px;
  font-weight: 700;
  margin-bottom: 15px;
  text-transform: uppercase; /* Tüm harfleri büyük yap */
}

.link-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.list-item {
  margin-bottom: 8px;
}

.footer-link {
  color: #a3b1c6; /* Gri-Mavi tonu, okunabilirlik için */
  font-size: 12px;
  text-decoration: none;
  transition: color 0.2s;
}

.footer-link:hover {
  color: #fff;
  text-decoration: underline;
}
</style>