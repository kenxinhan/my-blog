<script setup lang="ts">
const route = useRoute()

const { data: page } = await useAsyncData('page-' + route.path, async () => {
  const post = await queryCollection('posts').path(route.path).first()
  if (post) {
    return post
  }
  return queryCollection('content').path(route.path).first()
})

if (!page.value) {
  throw createError({ statusCode: 404, statusMessage: 'Page not found', fatal: true })
}

const postTitle = computed(() => (page.value?.title || '') as string)

useHead({
  title: postTitle,
})
</script>

<template>
  <article v-if="page" class="prose">
    <ContentRenderer :value="page" />
  </article>
</template>
