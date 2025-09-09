<template>
  <div v-if="visible" class="modal-overlay" @click.self="close">
    <div class="modal-content">
      <img :src="cat.url" alt="Cat" />
      <button class="close-btn" @click="close">×</button>
    </div>
  </div>
</template>

<script>
export default {
  props: {
    cat: Object,
    visible: Boolean
  },
  emits: ['close'],
  methods: {
    close() {
      this.$emit('close');
    }
  }
};
</script>

<style scoped>
.modal-overlay {
  position: fixed;
  top:0; left:0;
  width:100%; height:100%;
  background: rgba(0,0,0,0.6);
  display:flex; justify-content:center; align-items:center;
  z-index: 1000;
}
.modal-content {
  position: relative;
  max-width: 90%;
  max-height: 90%;
}
.modal-content img {
  width: 100%;
  height: auto;
  border-radius: 10px;
}
.close-btn {
  position:absolute;
  top:10px; right:10px;
  font-size:24px;
  background:none;
  border:none;
  color:white;
  cursor:pointer;
}
</style>
