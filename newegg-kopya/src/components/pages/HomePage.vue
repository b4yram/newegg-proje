<template>
  <div class="home-page">
    
    <HeroBanner 
      :bannerSrc="myBanner" 
      buttonText="Shop Black Friday" 
    />
    
    <CarouselSection title="Today's Best Deals">
   
   <InfoCard title="Combo Savings" linkText="See options">
      <div class="card-content">
         <div class="img-wrapper">
            <div class="combo-images">
               <img src="https://assets.mmsrg.com/isr/166325/c1/-/ASSET_MMS_151281798?x=536&y=402&format=jpg&quality=80&sp=yes&strip=yes&trim&ex=536&ey=402&align=center&resizesource&unsharp=1.5x1+0.7+0.02&cox=0&coy=0&cdx=536&cdy=402" class="small-img">
               <span>+</span>
               <img src="https://www.asus.com/media/global/products/J1D1WkOCtnPeMshg/kuL9rE7cwbsa5TI8_480.jpg" class="small-img">
            </div>
         </div>
         <p class="promo-text">CPU + Motherboard Bundles</p>
         <strong class="save-text">Save up to $100</strong>
      </div>
   </InfoCard>

   <InfoCard title="PC Builder" linkText="Start building">
      <div class="card-content">
         <div class="img-wrapper">
             <img src="https://www.alliedgaming.com/media/images/gaming-pc-build.png" class="card-img">
         </div>
         <p class="promo-text">Build Your Dream PC</p>
      </div>
   </InfoCard>

   <InfoCard title="Shell Shocker" linkText="See all">
      <template #icon></template>
      <div class="card-content">
         <p class="promo-sub">Limited Time Offer</p>
         <div class="img-wrapper">
            <img src="https://percdn.com/f/145222/bzR6WmFtNG0vcUp3ZUdGdkg4OG5hcmdQYmNFPQ/p/amd-ryzen-5-7600-380ghz-6-cekirdek-38mb-onbellek-5nm-soket-am5-islemci-287686777-sw600sh600.webp" class="card-img">
         </div>
         <p class="promo-text">AMD Ryzen 5</p>
         <strong class="price-text">$499.99</strong>
      </div>
   </InfoCard>

   <InfoCard title="Just Landed" linkText="View details">
      <div class="card-content">
         <div class="img-wrapper">
             <img src="https://c1.neweggimages.com/ProductImageCompressAll300/14-932-611-V01.jpg" class="card-img">
         </div>
         <p class="promo-text">RTX 4090 Gigabyte</p>
         <strong class="price-text">$1,699.00</strong>
      </div>
   </InfoCard>

   <InfoCard title="Gaming Monitors" linkText="Shop deals">
      <div class="card-content">
         <div class="img-wrapper">
             <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQSrgl8zToTk5hEMj4T8D5oN5kSuwU2zGbOwA&s" class="card-img">
         </div>
         <p class="promo-text">ASUS TUF 27" 165Hz</p>
         <strong class="price-text">$189.99</strong>
         <p class="promo-sub" style="color:#ffce00; margin-top:5px;">Save $40</p>
      </div>
   </InfoCard>

</CarouselSection>

    <ProductGrid 
      title="Recommended for You" 
      :products="products" 
      @open-product="(item) => $emit('open-product-detail', item)"
    />

  </div>
</template>

<script setup>
// Gerekli importlar
import HeroBanner from '../molecules/HeroBanner.vue';
import CarouselSection from '../organisms/CarouselSection.vue';
import InfoCard from '../molecules/InfoCard.vue'; // Carousel içindeki kutular
import ProductGrid from '../organisms/ProductGrid.vue';
import myBanner from '@/assets/kampanya.jpg';
// Props: Ürün verisi App.vue'dan geliyor
defineProps({
  products: {
    type: Array,
    default: () => []
  }
})

// Emits Tıklanan ürünü App.vue ya bildirir
defineEmits(['open-product-detail'])
</script>

<style scoped>
.home-page {
  padding-bottom: 40px;
}

/* Combo için yan yana küçük resimler */
.card-content {
  display: flex;
  flex-direction: column;
  height: 100%;
  justify-content: space-between;
  text-align: center;
  padding-bottom: 10px;
}

/* Resim Kapsayıcı */
.img-wrapper {
  height: 130px;
  width: 100%;
  display: flex;
  align-items: center; 
  justify-content: center; 
  margin-bottom: 10px;
  overflow: hidden; 
}

/* Resim Stili */
.card-img {
  max-width: 100%; 
  max-height: 100%;   
  object-fit: contain;
}

/* Combo (yan yana resimler) için özel ayar */
.combo-images {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 5px;
}

.small-img {
  width: 80px;
  height: 80px;
  object-fit: contain;
  background: white;
}

.promo-text { font-size: 13px; color: #1b1a1a; margin: 0; }
.promo-sub { font-size: 11px; color: #888; margin-bottom: 5px; }
.save-text { color: #ffce00; font-size: 15px; }
.price-text { color: #fc3737; font-size: 18px; font-weight: bold; }

</style>