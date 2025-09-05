<script setup lang="ts">
import type { IArticle } from "~/types/article.type";

defineProps<{
  article: IArticle;
}>();
</script>

<template>
  <NuxtLink :to="`/articles/${article.id}`" class="preview-card">
    <div class="preview-card__content">
      <NuxtImg class="preview-card__image" :src="article.image" />
      <p class="preview-card__desc">
        {{ article.preview }}
      </p>
    </div>

    <span class="preview-card__more" aria-hidden="true">Read more</span>
  </NuxtLink>
</template>

<style lang="scss" scoped>
.preview-card {
  position: relative;
  display: block;
  width: 100%;
  transition: box-shadow 0.3s ease, transform 0.3s ease;
  text-decoration: none;
  color: $color-black;

  &__content {
    transition: transform 0.35s ease;
  }

  &__image {
    display: block;
    width: 100%;
    aspect-ratio: 1 / 1;
    object-fit: cover;
    transition: transform 0.35s ease;
  }

  &__desc {
    margin-top: 24px;
    font-size: 20px;
    line-height: 120%;
    display: -webkit-box;
    -webkit-line-clamp: 3;
    -webkit-box-orient: vertical;
    overflow: hidden;
  }

  &__more {
    position: absolute;
    left: 0;
    bottom: 12px;
    font-size: 20px;
    line-height: 120%;
    opacity: 0;
    transform: translateY(12px);
    transition: opacity 0.35s ease, transform 0.35s ease;
    color: $color-purple-light;
  }

  &:hover &__content,
  &:focus-within &__content {
    transform: translateY(-20px);
  }

  &:hover &__more,
  &:focus-within &__more {
    opacity: 1;
    transform: translateY(20px);
  }
}
</style>
