<template>
  <div class="app-container">
    
    <TheHeader 
      @toggle-login="navigateTo('login')" 
      @go-cart="navigateTo('cart')"
      @go-home="navigateTo('home')"
    />

    <main class="main-content">
      
      <SignInPage 
        v-if="activePage === 'login'" 
        @go-back="navigateTo('home')"
      />

      <TheCart 
        v-else-if="activePage === 'cart'" 
        :cartItems="cart"
        @remove-item="removeFromCart"
        @go-home="navigateTo('home')"
      />

      <ProductDetailPage 
        v-else-if="activePage === 'detail'"
        :product="selectedProduct"
        @go-back="navigateTo('home')"
        @add-to-cart="addToCart"
      />

      <HomePage 
        v-else 
        :products="myProducts"
        @open-product-detail="openProductDetail"
      />

    </main>

    <TheFooter v-if="activePage !== 'login'" />
    
  </div>
</template>

<script setup>
import { ref } from 'vue';

// TEMEL IMPORTLAR
import TheHeader from './components/organisms/TheHeader.vue';
import TheFooter from './components/organisms/TheFooter.vue';
import HomePage from './components/pages/HomePage.vue';
import TheCart from './components/pages/TheCart.vue';
import SignInPage from './components/pages/SignInPage.vue';
import ProductDetailPage from './components/pages/ProductDetailPage.vue';

//STATE (DURUM YÖNETİMİ)
const activePage = ref('home');       // Hangi sayfa açık?
const selectedProduct = ref(null);    // Hangi ürünün detayı açık?
const cart = ref([]);                 // Sepette neler var?

// MOCK DATA (ÜRÜNLER)
const myProducts = ref([
  { 
    id: 1, 
    title: 'AMD Ryzen 5 5600X - Ryzen 5 5000 Series Vermeer (Zen 3) 6-Core 3.7 GHz', 
    price: 159.99, 
    oldPrice: 299.99, 
    image: 'https://c1.neweggimages.com/ProductImageCompressAll1280/19-113-666-V01.jpg',
    reviewCount: 124,
    shipping: 'Free Shipping' 
  },
  { 
    id: 2, 
    title: 'MSI GeForce RTX 3060 Ventus 2X 12G OC - 12GB GDDR6', 
    price: 289.99, 
    oldPrice: null, 
    image: 'https://c1.neweggimages.com/ProductImageCompressAll1280/14-137-632-V01.jpg', 
    reviewCount: 55,
    shipping: '$4.99 Shipping' 
  },
  { 
    id: 3, 
    title: 'CORSAIR Vengeance RGB Pro 32GB (2 x 16GB) DDR4 3200', 
    price: 79.99, 
    oldPrice: 94.99, 
    image: 'https://c1.neweggimages.com/ProductImageCompressAll1280/20-236-417-V01.jpg', 
    reviewCount: 890,
    shipping: 'Free Shipping' 
  },
  { 
    id: 4, 
    title: 'SAMSUNG 980 PRO SSD 2TB PCIe Gen 4 NVMe M.2', 
    price: 129.99, 
    oldPrice: 159.99, 
    image: 'https://c1.neweggimages.com/ProductImageCompressAll1280/20-147-796-V01.jpg', 
    reviewCount: 340,
    shipping: 'Free Shipping' 
  },
  { 
    id: 5, 
    title: 'ASUS ROG Strix B550-F Gaming WiFi II AMD AM4 Motherboard', 
    price: 189.99, 
    oldPrice: 209.99, 
    image: 'https://cdn.akakce.com/z/asus/asus-rog-strix-b550-f-gaming-wifi-ii-amd-b550-4600-mhz-ddr4-soket-am4-atx.jpg', 
    reviewCount: 45,
    shipping: 'Free Shipping' 
  },
  { 
    id: 6, 
    title: 'CORSAIR RM850e (2023) Fully Modular Low-Noise ATX Power Supply', 
    price: 119.99, 
    oldPrice: 129.99, 
    image: 'https://brain-images-ssl.cdn.dixons.com/2/2/10257522/l_10257522_002.jpg', 
    reviewCount: 210,
    shipping: 'Free Shipping' 
  },
  { 
    id: 7, 
    title: 'Cooler Master Hyper 212 Halo Black CPU Air Cooler', 
    price: 44.99, 
    oldPrice: null, 
    image: 'https://c1.neweggimages.com/ProductImageCompressAll300/35-103-360-01.jpg', 
    reviewCount: 85,
    shipping: '$3.99 Shipping' 
  }


]);

// Sayfa değiştirme yardımcısı
const navigateTo = (pageName) => {
  activePage.value = pageName;
  window.scrollTo(0, 0);
};

// Ürün detayını açma
const openProductDetail = (product) => {
  selectedProduct.value = product; // Tıklanan ürünü kaydet
  navigateTo('detail');            // Sayfayı değiştir
};

// Sepete Ekle
const addToCart = (product) => {
  // Sepette zaten var mı kontrolü
  const exists = cart.value.find(item => item.id === product.id);
  if (exists) {
    alert('This item is already in your cart!');
  } else {
    cart.value.push(product);
    alert('Added to cart!');
  }
};

// Sepetten Çıkar
const removeFromCart = (productId) => {
  cart.value = cart.value.filter(item => item.id !== productId);
};
</script>

<style>
/* Global Reset */
body {
  margin: 0;
  padding: 0;
  font-family: 'Open Sans', sans-serif;
  background-color: #f4f4f4;
  color: #333;
}

.app-container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.main-content {
  flex: 1; /* Footer'ı aşağı itmek için */
  width: 100%;
  max-width: 1920px;
  margin: 0 auto;
}
</style>
