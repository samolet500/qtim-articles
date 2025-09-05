<script setup lang="ts">
import type { IArticle } from "~/types/article.type";

defineProps<{
  articles: IArticle[];
}>();
</script>

<template>
  <div class="article-list">
    <ArticlePreviewCard
      v-for="article in articles"
      :key="article.id"
      :article="article"
    />
  </div>
</template>

<style scoped>
.article-list {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 32px;
}
</style>
