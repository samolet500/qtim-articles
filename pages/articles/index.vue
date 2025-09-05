<script setup lang="ts">
import type { IArticle } from "~/types/article.type";

useHead({
  title: "QTIM | Articles",
  meta: [{ name: "articles list", content: "Полезные статьи" }],
});

const route = useRoute();
const router = useRouter();
const config = useRuntimeConfig();
const API_URL = config.public.apiBase;
const perPage = 8;
const scrollY = ref(0);
const currentPage = ref(Number(route.query.page ?? 1));

const { data: articlesFetchData } = await useFetch<IArticle[]>(
  API_URL + "/posts/",
  {
    key: "articles",
    default: () => [],
  }
);

const totalImages = 6;
// computed с подменой картинок
const allArticles = computed(() => {
  if (!articlesFetchData.value) return []; // если данные ещё не пришли

  return articlesFetchData.value.map((article, index) => {
    const imageNumber = (index % totalImages) + 1;
    return {
      ...article,
      image: `/article-preview-${imageNumber}.jpg`,
    };
  });
});

const totalPages = computed(() =>
  Math.ceil(allArticles.value.length / perPage)
);

const paginatedArticles = computed(() =>
  allArticles.value.slice(
    (currentPage.value - 1) * perPage,
    currentPage.value * perPage
  )
);

const changePage = (page: number) => {
  if (page !== currentPage.value) {
    currentPage.value = page;
    router.push({ query: { ...route.query, page } });
  }
};

onMounted(() => {
  window.scrollTo({ top: scrollY.value, behavior: "smooth" });
});

onBeforeUnmount(() => {
  scrollY.value = window.scrollY;
});
</script>

<template>
  <PageSection class="article-section">
    <template #title>
      <h1>Article</h1>
    </template>

    <ArticleList :articles="paginatedArticles" />
    <PaginationComponent
      :current-page="currentPage"
      :total-pages="totalPages"
      @change="changePage"
    />
  </PageSection>
</template>
