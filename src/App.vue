<script setup>
import { computed, onMounted, ref } from 'vue'

const images = ref([])
const isLoading = ref(false)
const error = ref('')
const favorites = ref([])
const searchQuery = ref('')
const filter = ref('all')

const loadImages = async () => {
  isLoading.value = true
  error.value = ''

  try {
    const response = await fetch('https://picsum.photos/v2/list?page=1&limit=20')
    if (!response.ok) {
      throw new Error('Не вдалося завантажити зображення')
    }

    const data = await response.json()
    images.value = data
  } catch (err) {
    error.value = 'Помилка завантаження зображень. Спробуйте ще раз.'
    console.error(err)
  } finally {
    isLoading.value = false
  }
}

const toggleFavorite = (id) => {
  if (favorites.value.includes(id)) {
    favorites.value = favorites.value.filter(favoriteId => favoriteId !== id)
  } else {
    favorites.value.push(id)
  }
}

const isFavorite = (id) => {
  return favorites.value.includes(id)
}

const filteredImages = computed(() => {
  let result = images.value

  if (filter.value === 'favorites') {
    result = result.filter(image => favorites.value.includes(image.id))
  }

  if (searchQuery.value.trim()) {
    result = result.filter(image =>
      image.author.toLowerCase().includes(searchQuery.value.toLowerCase())
    )
  }

  return result
})

onMounted(() => {
  loadImages()
})
</script>

<template>
  <main class="app">
    <section class="gallery-container">
      <h1>Галерея зображень</h1>

      <p class="description">
        Застосунок завантажує зображення із зовнішнього API та відображає їх у вигляді галереї.
      </p>

      <div class="controls">
        <input
          v-model="searchQuery"
          type="text"
          placeholder="Пошук за автором"
          class="search-input"
        >

        <div class="filter-buttons">
          <button
            :class="{ active: filter === 'all' }"
            @click="filter = 'all'"
          >
            Усі
          </button>

          <button
            :class="{ active: filter === 'favorites' }"
            @click="filter = 'favorites'"
          >
            Обрані
          </button>
        </div>
      </div>

      <p v-if="isLoading" class="loading">
        Завантаження...
      </p>

      <div v-else-if="error" class="error-box">
        <p>{{ error }}</p>
        <button @click="loadImages">Спробувати ще раз</button>
      </div>

      <p v-else-if="filteredImages.length === 0" class="empty-message">
        Зображення не знайдено.
      </p>

      <div v-else class="gallery-grid">
        <div
          v-for="image in filteredImages"
          :key="image.id"
          class="image-card"
        >
          <img
            :src="image.download_url"
            :alt="image.author"
            class="gallery-image"
          >

          <div class="card-info">
            <div>
              <p>{{ image.author }}</p>
              <span>#{{ image.id }}</span>
            </div>

            <button
              :class="{ favorite: isFavorite(image.id) }"
              @click="toggleFavorite(image.id)"
            >
              {{ isFavorite(image.id) ? '★' : '☆' }}
            </button>
          </div>
        </div>
      </div>
    </section>
  </main>
</template>