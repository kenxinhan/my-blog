<script setup lang="ts">
const route = useRoute()

const tag = computed(() => {
  const t = route.params.tag
  return Array.isArray(t) ? t[0] : (t || '')
})

const { data: posts } = await useAsyncData('category-' + tag.value, () => {
  return queryCollection('posts')
    .where('tags', 'LIKE', `%${tag.value}%`)
    .order('date', 'DESC')
    .all()
})

useHead({
  title: `${tag.value} · 我的博客`,
})
</script>

<template>
  <div>
    <h1 class="page-title">{{ tag }}</h1>
    <PostList :posts="posts" />
  </div>
</template>

<style scoped>
.page-title {
  font-size: 1.6rem;
  margin: 0 0 2rem;
}
</style>
