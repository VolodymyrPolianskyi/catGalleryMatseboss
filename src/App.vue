<template>
  <div id="app">
    <h1>Mini Galeria Kotów 🐱</h1>
    <CatGallery />
  </div>
</template>

<script>
import CatGallery from './components/CatGallery.vue';

export default {
  components: { CatGallery }
};
</script>

<style>
#app {
  max-width: 900px;
  margin: 0 auto;
  padding: 20px;
  font-family: 'Arial', sans-serif;
  text-align: center;
}
h1 {
  color: #ff6f61;
}
</style>
