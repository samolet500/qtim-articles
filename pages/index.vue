<!-- pages/index.vue -->
<script setup>
definePageMeta({
  middleware: () => navigateTo("/articles"),
});
</script>
