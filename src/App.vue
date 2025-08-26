<template>
  <div>
    <MovieHeader subtitle="Top Sci-Fi Picks" />
    <MoviesRate />
  </div>
</template>

<script>
import MovieHeader from './components/MovieHeader.vue';
import MoviesRate from './components/MoviesRate.vue';

export default {
  components: {
    MovieHeader,
    MoviesRate,
  },
};
</script>
