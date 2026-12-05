<template>
  <div class="flex h-full max-w-[700px] flex-col">
    <!-- Search Input -->
    <SearchInput :initialSearchTerm="props.searchTerm" class="mb-2" />

    <LoadingIndicator ref="loadingIndicator" class="flex-1">
      <!-- Sort By -->
      <div class="flex justify-end">
        <CustomButton
          :label="`排序：${sortByName}`"
          :iconPath="mdiSort"
          class="mb-1"
          @click="toggleSortMenu"
        />
        <PrimeMenu ref="sortMenu" :model="menuItems" :popup="true" />
      </div>

      <!-- Search Results -->
      <div
        v-for="result in results"
        :key="result.title"
        class="mb-4 flex cursor-pointer items-start rounded-2xl px-2 py-1 hover:bg-theme-background-elevated"
      >
        <RouterLink
          :to="{ name: 'note', params: { title: result.title } }"
          class="min-w-0 grow"
        >
          <!-- Title and Tags -->
          <div>
            <span
              v-if="result.pinned"
              class="mr-2 rounded-full bg-theme-brand/10 px-2 py-0.5 text-xs font-bold text-theme-brand"
              >置顶</span
            >
            <span v-html="result.titleHighlightsOrTitle" class="mr-2"></span>
            <Tag v-for="tag in result.tagMatches" :tag="tag" class="mr-1" />
          </div>
          <!-- Last Modified and Content Highlights -->
          <div>
            <span class="text-theme-text-muted">{{
              result.lastModifiedAsString
            }}</span>
            <span v-if="result.contentHighlights"> - </span>
            <span
              v-html="result.contentHighlights"
              class="text-theme-text-muted"
            ></span>
          </div>
        </RouterLink>
        <!-- Pin Toggle -->
        <CustomButton
          :iconPath="result.pinned ? mdiPin : mdiPinOutline"
          :title="result.pinned ? '取消置顶' : '置顶'"
          class="ml-1 shrink-0"
          @click="togglePinHandler(result)"
        />
      </div>
    </LoadingIndicator>
  </div>
</template>

<script setup>
import { useToast } from "primevue/usetoast";
import { computed, onMounted, ref, watch } from "vue";
import { useRouter } from "vue-router";

import { mdiMagnify, mdiPin, mdiPinOutline, mdiSort } from "@mdi/js";
import { apiErrorHandler, getNotes, setPinned } from "../api.js";
import CustomButton from "../components/CustomButton.vue";
import LoadingIndicator from "../components/LoadingIndicator.vue";
import PrimeMenu from "../components/PrimeMenu.vue";
import Tag from "../components/Tag.vue";
import { params, searchSortOptions } from "../constants.js";
import { getToastOptions } from "../helpers.js";
import SearchInput from "../partials/SearchInput.vue";

const props = defineProps({
  searchTerm: String,
  sortBy: {
    type: Number,
    default: searchSortOptions.score,
  },
});

const loadingIndicator = ref();
const results = ref([]);
const router = useRouter();
const sortMenu = ref();
const toast = useToast();

const sortByName = computed(() => {
  const sortOptionNames = {
    [searchSortOptions.title]: "标题",
    [searchSortOptions.lastModified]: "最后修改",
    [searchSortOptions.score]: "相关度",
  };
  return sortOptionNames[props.sortBy];
});

function init() {
  loadingIndicator.value.setLoading();
  getNotes(props.searchTerm)
    .then((data) => {
      results.value = sortResults(data);
      if (results.value.length > 0) {
        loadingIndicator.value.setLoaded();
      } else {
        loadingIndicator.value.setFailed("没有找到相关笔记", mdiMagnify);
      }
    })
    .catch((error) => {
      loadingIndicator.value.setFailed();
      apiErrorHandler(error, toast);
    });
}

function sortResults(results) {
  let sorted;
  if (props.sortBy === searchSortOptions.title) {
    sorted = results.sort((a, b) => a.title.localeCompare(b.title));
  } else if (props.sortBy === searchSortOptions.lastModified) {
    sorted = results.sort((a, b) => b.lastModified - a.lastModified);
  } else {
    sorted = results.sort((a, b) => b.score - a.score);
  }
  // Pinned notes always stay on top.
  return [
    ...sorted.filter((result) => result.pinned),
    ...sorted.filter((result) => !result.pinned),
  ];
}

function togglePinHandler(result) {
  setPinned(result.title, !result.pinned)
    .then((data) => {
      result.pinned = data.pinned;
      results.value = sortResults(results.value);
      toast.add(
        getToastOptions(
          data.pinned ? "已置顶，这篇笔记会一直排在最前面。" : "已取消置顶。",
          "成功",
          "success",
        ),
      );
    })
    .catch((error) => {
      apiErrorHandler(error, toast);
    });
}

function reSortResults() {
  results.value = sortResults(results.value);
}

function updateSortByParam(sortBy) {
  router.push({
    name: "search",
    query: {
      [params.searchTerm]: props.searchTerm,
      [params.sortBy]: sortBy,
    },
  });
}

const menuItems = [
  {
    label: "排序：相关度",
    command: () => {
      updateSortByParam(searchSortOptions.score);
    },
  },

  {
    label: "排序：标题",
    command: () => {
      updateSortByParam(searchSortOptions.title);
    },
  },
  {
    label: "排序：最后修改",
    command: () => {
      updateSortByParam(searchSortOptions.lastModified);
    },
  },
];

function toggleSortMenu(event) {
  sortMenu.value.toggle(event);
}

watch(() => props.searchTerm, init);
watch(() => props.sortBy, reSortResults);
onMounted(init);
</script>

<style>
.match {
  @apply text-theme-brand;
}
</style>
