<template>
  <footer class="site-footer">
    <div class="footer-content">
      
      <FooterColumn 
        v-for="(column, index) in footerData" 
        :key="index"
        :title="column.title"
        :links="column.items"
      />

    </div>
  </footer>
</template>

<script setup>
import FooterColumn from '../molecules/FooterColumn.vue';

// FooterColumn verileri burada tanımlı
const footerData = [
  {
    title: 'Customer Service',
    items: ['Help Center', 'Track an Order', 'Return an Item', 'Return Policy', 'Privacy & Security', 'Feedback']
  },
  {
    title: 'My Account',
    items: ['Login/Register', 'Browsing History', 'Order History', 'Returns History', 'Address Book', 'Wish Lists', 'My Build Lists', 'Email Notifications']
  },
  {
    title: 'Company Information',
    items: ['About Newegg', 'Investor Relations', 'Awards/Rankings', 'Hours and Locations', 'Press Inquiries', 'Newegg Careers', 'Newsroom', 'Newegg Insider']
  },
  {
    title: 'Tools & Resources',
    items: ['Sell on Newegg.com', 'For Your Business', 'Newegg Partner Services', 'Become an Affiliate', 'Site Map', 'Shop by Brand', 'Rebates', 'Mobile Apps']
  },
  {
    title: 'Shop Our Brands',
    items: ['Newegg Business', 'Newegg Global', 'ABS', 'Rosewill']
  }
];
</script>

<style scoped>
.site-footer {
  background-color: #041e42;
  padding: 40px 20px;
  margin-top: 50px;
  border-top: 1px solid #1c3659;
}

.footer-content {
  max-width: 1200px; /* İçeriği ortala ve sınırla */
  margin: 0 auto;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); 
  gap: 30px;
}
</style>