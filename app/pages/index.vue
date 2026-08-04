<script setup lang="ts">
const { data: posts } = await useAsyncData('posts', () => {
  return queryCollection('posts').order('date', 'DESC').all()
})
</script>

<template>
  <div>
    <h1 class="page-title">最近文章</h1>

    <div v-if="posts?.length" class="post-list">
      <NuxtLink v-for="post in posts" :key="post.path" :to="post.path" class="post-card">
        <div class="post-date">{{ post.date }}</div>
        <h2 class="post-title">{{ post.title }}</h2>
        <p class="post-desc">{{ post.description }}</p>
        <div v-if="post.tags?.length" class="post-tags">
          <span v-for="tag in post.tags" :key="tag" class="tag">{{ tag }}</span>
        </div>
      </NuxtLink>
    </div>

    <p v-else class="empty">还没有文章，去写第一篇吧。</p>
  </div>
</template>

<style scoped>
.page-title {
  font-size: 1.6rem;
  margin: 0 0 2rem;
}

.post-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.post-card {
  display: block;
  padding: 1.25rem 1.5rem;
  background-color: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  text-decoration: none;
  color: inherit;
  transition: box-shadow 0.2s ease, transform 0.2s ease, border-color 0.2s ease;
}

.post-card:hover {
  transform: translateY(-2px);
  border-color: var(--accent);
  box-shadow: 0 8px 20px rgba(45, 212, 191, 0.12);
}

.post-date {
  font-size: 0.8rem;
  color: var(--text-light);
  margin-bottom: 0.5rem;
}

.post-title {
  font-size: 1.2rem;
  margin: 0 0 0.5rem;
  color: var(--text);
}

.post-title:hover {
  color: var(--accent-dark);
}

.post-desc {
  font-size: 0.9rem;
  color: var(--text-light);
  margin: 0;
}

.post-tags {
  margin-top: 0.75rem;
  display: flex;
  gap: 8px;
}

.tag {
  font-size: 0.75rem;
  padding: 2px 10px;
  border-radius: 999px;
  background-color: #ccfbf1;
  color: #0f766e;
}

.empty {
  color: var(--text-light);
}
</style>
