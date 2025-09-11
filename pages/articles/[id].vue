<script setup lang="ts">
import type { IArticle } from "~/types/article.type";

const route = useRoute();
const pageId = ref(route.params.id as string);
const config = useRuntimeConfig();
const API_URL = config.public.apiBase;

const { data: article, pending } = await useAsyncData<IArticle>(
  `article-${pageId.value}`,
  () => $fetch(`${API_URL}/posts/${pageId.value}`)
);

if (!article.value && !pending.value) {
  throw createError({ statusCode: 404, statusMessage: "Статья не найдена" });
}

useHead({
  title: article.value ? `QTIM | ${article.value.title}` : "Загрузка...",
});
</script>

<template>
  <PageSection class="article-page">
    <template #title>
      <h1>{{ article?.title }}</h1>
    </template>

    <NuxtImg
      v-if="article?.image"
      class="article-page__image"
      src="/article-1.jpg"
    />

    <div v-if="article?.description" class="article-page__content">
      <p class="article-page__intro">About</p>
      <p class="article-page__text">{{ article?.description }}</p>
    </div>
  </PageSection>
</template>

<style lang="scss" scoped>
.article-page {
  &__image {
    width: 100%;
    margin-top: 40px;
    margin-bottom: 80px;
  }

  &__intro {
    margin-bottom: 32px;
    font-size: 16px;
    line-height: 100%;
  }

  &__text {
    width: 100%;
    max-width: 700px;
    font-size: 36px;
    line-height: 124%;
  }
}
</style>
