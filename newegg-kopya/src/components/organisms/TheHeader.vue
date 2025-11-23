<template>
  <header class="site-header">
    <div class="logo-area">
      <img src="https://assets.streamlinehq.com/image/private/w_300,h_300,ar_1/f_auto/v1/icons/logos/newegg-kqislvkyfwmhpf805jgumt.png/newegg-syiximh72omre0yzrceu4.png?_a=DATAg1fmZAA0" alt="Newegg" class="logo" />
    </div>

    <NavAction topText="Hello" bottomText="Select address">
      
    </NavAction>

    <SearchBar placeholder="amd graphics cards" />

    <div class="right-actions">
      
      <div class="icon-only">🔔</div>
      
      <div class="icon-only">🇺🇸</div>

      <NavAction topText="Welcome" bottomText="Sign In / Register"
      @click="$emit('toggle-login')"
      >
        
       
      </NavAction>

      <NavAction topText="Returns" bottomText="& Orders" />

      <NavAction topText="" bottomText=""@click="$emit('go-cart')">
        <template #icon>
           <div class="cart-wrapper">🛒</div>
        </template>
      </NavAction>
    </div>
  </header>
</template>

<script setup>
const emit = defineEmits(['toggle-login']);
import NavAction from '../molecules/NavAction.vue';
import SearchBar from '../molecules/Searchbar.vue';
</script>

<style scoped>
.site-header {
  background-color: #041e42;
  height: 60px;
  display: flex;
  align-items: center;
  padding: 0 15px;
  font-family: 'Open Sans', sans-serif;
}

.logo {
  height: 75px;
  margin-right: 35px;
}

.right-actions {
  display: flex;
  align-items: center;
  gap: 10px;
}

.icon-only {
  font-size: 20px;
  color: white;
  cursor: pointer;
  padding: 5px;
}


.cart-wrapper {
  font-size: 24px;
  position: relative;
}
.cart-count {
  position: absolute;
  top: -5px;
  right: -5px;
  background: orange;
  color: black;
  font-size: 10px;
  border-radius: 50%;
  padding: 2px 5px;
  font-weight: bold;
}
</style>