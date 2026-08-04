<script setup lang="ts">
const { data: posts } = await useAsyncData('posts', () => {
  return queryCollection('posts').order('date', 'DESC').all()
})
</script>

<template>
  <div>
    <h1 class="page-title">最近文章</h1>
    <PostList :posts="posts" />
  </div>
</template>

<style scoped>
.page-title {
  font-size: 1.6rem;
  margin: 0 0 2rem;
}
</style>
