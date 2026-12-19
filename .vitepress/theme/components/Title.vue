<script lang="ts" setup>
import { useData, onContentUpdated } from "vitepress";
import { ref, computed } from "vue";
import PageTag from "./PageTag.vue"

import dayjs from "dayjs";
import relativeTime from "dayjs/plugin/relativeTime";
import "dayjs/locale/zh-cn"; // 引入中文语言包

dayjs.extend(relativeTime);
dayjs.locale("zh-cn"); // 设置为中文

const { page, frontmatter } = useData();
const publishDate = ref("");

const subtitles = computed(() => {
  const raw = frontmatter.value?.subtitle;
  if (!raw) return [];
  return (Array.isArray(raw) ? raw : [raw])
    .map((line) => String(line).trim().replace(/^[—–-]+\s*/, ''))
    .filter(Boolean);
});

onContentUpdated(() => {
  const { frontmatter, lastUpdated } = page.value;
  
  // 优先级：Git 时间 > Frontmatter 写的日期 > 当前时间
  const finalDate = lastUpdated || frontmatter.date || Date.now();
  
  // 渲染为相对时间，如 "3 天前"
  publishDate.value = dayjs().to(dayjs(finalDate));
});
</script>

<template>
  <h1 class="title">{{ page.title }}</h1>
  <div v-if="subtitles.length" class="subtitles">
    <p v-for="(line, i) in subtitles" :key="i" class="subtitle">——{{ line }}</p>
  </div>
  <PageTag />
  <div class="date">🕒 发布于: {{ publishDate }}</div>
</template>

<style scoped>
.title,
.subtitle {
  font-family: Dosis, ui-sans-serif, system-ui, -apple-system,
    BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, "Noto Sans",
    sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol",
    "Noto Color Emoji";
}
.title {
  color: var(--vp-c-text-1);
  font-weight: 600;
  font-size: 2.25em;
  margin-top: 0.3em;
  margin-bottom: 0.3em;
  line-height: 1.3;
}
.subtitles {
  margin: -0.1em 0 0.4em;
}
.subtitle {
  color: var(--vp-c-text-1);
  text-align: right;
  font-size: 1.6em;
  font-weight: bold;
  line-height: 1.35;
  margin: 0;
}
.date {
  font-size: 0.875rem;
  line-height: 1.25rem;
  margin-bottom: 1em;
  padding-bottom: 1em;
  border-bottom: 1px dashed #c7c7c7;
}
</style>
