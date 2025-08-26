<template>
  <div>
    <ul>
      <li
        v-for="movie in movies"
        :key="movie.title"
        :class="movie.rating >= 8 ? 'top-rated' : 'average-rated'"
      >
        {{ movie.title }}
        <span v-if="showRatings"> - {{ toStars(movie.rating) }}</span>
      </li>
    </ul>
    <p>Average Rating: {{ averageRating }}</p>
  </div>
</template>

<script>
import { toStars } from '../utils.js';

export default {
  data() {
    return {
      showRatings: true,
      movies: [
        { title: 'Inception', rating: 9 },
        { title: 'The Matrix', rating: 8 },
        { title: 'Interstellar', rating: 7 },
      ],
    };
  },
  methods: {
    toStars,
  },
  computed: {
    averageRating() {
      const total = this.movies.reduce((sum, movie) => sum + movie.rating, 0);
      return (total / this.movies.length).toFixed(1);
    },
  },
};
</script>

<style scoped>
.top-rated {
  color: gold;
  font-weight: bold;
}
.average-rated {
  color: gray;
}
</style>
