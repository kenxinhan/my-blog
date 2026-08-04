<script setup lang="ts">
const navLinks = [
  { to: '/', label: '首页' },
  { to: '/category/生活', label: '生活' },
  { to: '/category/开发', label: '开发' },
  { to: '/about', label: '关于' },
]
</script>

<template>
  <div class="layout">
    <header class="header">
      <div class="container header-inner">
        <NuxtLink to="/" class="site-name">我的博客</NuxtLink>
        <nav class="nav">
          <NuxtLink v-for="link in navLinks" :key="link.to" :to="link.to" class="nav-link">
            {{ link.label }}
          </NuxtLink>
        </nav>
      </div>
    </header>

    <main class="main">
      <div class="container main-inner">
        <slot />
      </div>
    </main>

    <footer class="footer">
      <div class="container footer-inner">
        <span>© {{ new Date().getFullYear() }} 我的博客</span>
        <span class="footer-desc">记录生活与开发</span>
      </div>
    </footer>
  </div>
</template>

<style>
:root {
  --bg: #fafbfc;
  --surface: #ffffff;
  --text: #2d3748;
  --text-light: #718096;
  --accent: #2dd4bf;
  --accent-dark: #14b8a6;
  --border: #e5e7eb;
  --radius: 12px;
}

* {
  box-sizing: border-box;
}

html,
body {
  margin: 0;
  padding: 0;
}

body {
  background-color: var(--bg);
  color: var(--text);
  font-family: 'PingFang SC', 'Microsoft YaHei', 'Helvetica Neue', Arial,
    sans-serif;
  line-height: 1.75;
  -webkit-font-smoothing: antialiased;
}

.layout {
  height: 100vh;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.container {
  max-width: 720px;
  margin: 0 auto;
  padding: 0 20px;
}

.header {
  position: sticky;
  top: 0;
  z-index: 10;
  background-color: rgba(255, 255, 255, 0.85);
  backdrop-filter: blur(8px);
  border-bottom: 1px solid var(--border);
}

.header-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 60px;
}

.site-name {
  font-size: 1.15rem;
  font-weight: 700;
  color: var(--text);
  text-decoration: none;
}

.site-name:hover {
  color: var(--accent-dark);
}

.nav {
  display: flex;
  gap: 24px;
}

.nav-link {
  color: var(--text-light);
  text-decoration: none;
  font-size: 0.95rem;
  transition: color 0.2s ease;
}

.nav-link:hover,
.nav-link.router-link-active {
  color: var(--accent-dark);
}

.main {
  flex: 1;
  min-height: 0;
  overflow-y: auto;
  width: 100%;
}

.main-inner {
  padding-top: 48px;
  padding-bottom: 64px;
}

.footer {
  border-top: 1px solid var(--border);
  background-color: var(--surface);
}

.footer-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 56px;
  font-size: 0.85rem;
  color: var(--text-light);
}

/* 内容排版 */
.prose {
  font-size: 1rem;
}

.prose h1 {
  font-size: 1.8rem;
  line-height: 1.35;
  margin: 0 0 0.5rem;
}

.prose h2 {
  font-size: 1.4rem;
  margin: 2rem 0 0.75rem;
}

.prose h3 {
  font-size: 1.15rem;
  margin: 1.5rem 0 0.5rem;
}

.prose p {
  margin: 0.75rem 0;
}

.prose a {
  color: var(--accent-dark);
  text-decoration: none;
}

.prose a:hover {
  text-decoration: underline;
}

.prose ul,
.prose ol {
  padding-left: 1.5rem;
}

.prose blockquote {
  margin: 1rem 0;
  padding: 0.25rem 1rem;
  border-left: 4px solid var(--accent);
  background-color: #f0fdfa;
  color: var(--text-light);
  border-radius: 0 8px 8px 0;
}

.prose code {
  background-color: #eef2f7;
  padding: 0.15rem 0.4rem;
  border-radius: 4px;
  font-size: 0.9em;
}

.prose pre {
  background-color: #f7f9fc;
  color: #1f2937;
  border: 1px solid var(--border);
  padding: 1rem 1.25rem;
  border-radius: 8px;
  overflow-x: auto;
  line-height: 1.6;
}

.prose pre code {
  background-color: transparent;
  padding: 0;
  color: inherit;
  font-size: 0.9rem;
}

.prose img {
  max-width: 100%;
  border-radius: 8px;
}

.prose table {
  border-collapse: collapse;
  width: 100%;
  margin: 1rem 0;
}

.prose th,
.prose td {
  border: 1px solid var(--border);
  padding: 0.5rem 0.75rem;
  text-align: left;
}

.prose th {
  background-color: #f7fafc;
}

.prose hr {
  border: none;
  border-top: 1px solid var(--border);
  margin: 2rem 0;
}
</style>
