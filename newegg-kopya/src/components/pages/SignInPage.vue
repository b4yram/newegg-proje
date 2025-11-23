<template>
  <div class="login-page-wrapper">
    <SignInForm />
    <button @click="$emit('go-back')" class="back-btn">← Back to Shopping</button>
  </div>
</template>

<script setup>
import SignInForm from '../organisms/SignInForm.vue';
defineEmits(['go-back']);
</script>

<style scoped>
.login-page-wrapper {
  min-height: 80vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background-color: #f4f4f4;
}
.back-btn {
  margin-top: 20px;
  background: none;
  border: none;
  color: #0056b3;
  cursor: pointer;
  text-decoration: underline;
}
</style>