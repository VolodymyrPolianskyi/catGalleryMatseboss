<template>
  <div>
    <button @click="fetchCats" class="refresh-btn">Refresh cats</button>
    <div v-if="loading" class="loader">Loading...</div>
    <div class="grid" v-else>
      <div v-for="cat in cats" :key="cat.id" class="cat-item" @click="openModal(cat)">
        <img :src="cat.url" alt="Cat" />
      </div>
    </div>

    <CatModal :cat="selectedCat" :visible="showModal" @close="showModal=false" />
  </div>
</template>

<script>
import CatService from '../services/CatService';
import CatModal from './CatModal.vue';
import { ref, onMounted } from 'vue';

export default {
  components: { CatModal },
  setup() {
    const cats = ref([]);
    const loading = ref(false);
    const showModal = ref(false);
    const selectedCat = ref(null);

    const fetchCats = async () => {
      loading.value = true;
      cats.value = await CatService.getCats();
      loading.value = false;
    };

    const openModal = (cat) => {
      selectedCat.value = cat;
      showModal.value = true;
    };

    onMounted(fetchCats);

    return { cats, loading, fetchCats, openModal, showModal, selectedCat };
  }
};
</script>

<style scoped>
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
  gap: 10px;
  margin-top: 20px;
}
.cat-item img {
  width: 100%;
  border-radius: 8px;
  cursor: pointer;
  transition: transform 0.2s;
}
.cat-item img:hover {
  transform: scale(1.05);
}
.refresh-btn {
  padding: 8px 16px;
  background-color: #ff6f61;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}
.loader {
  margin-top: 20px;
  text-align: center;
  font-size: 18px;
}
</style>
