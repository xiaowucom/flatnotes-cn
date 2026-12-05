<template>
  <div class="flex h-full justify-center px-3">
    <div
      class="flex w-full max-w-[560px] flex-1 flex-col items-center pt-[14vh] sm:pt-[22vh]"
    >
      <Logo class="mb-6" />
      <SearchInput
        class="mb-8 w-full rounded-2xl shadow-lg shadow-theme-shadow"
      />
      <LoadingIndicator
        ref="loadingIndicator"
        class="flex min-h-56 w-full flex-col items-start"
        hideLoader
      >
        <!-- 置顶笔记 -->
        <template v-if="pinnedNotes.length > 0">
          <p
            class="mb-2 text-xs font-bold uppercase tracking-widest text-theme-text-very-muted"
          >
            置顶笔记
          </p>
          <div
            v-for="note in pinnedNotes"
            :key="note.title"
            class="mb-1 flex w-full items-center"
          >
            <span
              class="mr-2 shrink-0 rounded-full bg-theme-brand/10 px-2 py-0.5 text-xs font-bold text-theme-brand"
              >置顶</span
            >
            <RouterLink
              :to="{ name: 'note', params: { title: note.title } }"
              class="min-w-0"
            >
              <CustomButton :label="note.title" />
            </RouterLink>
          </div>
        </template>

        <!-- 最近更新 -->
        <p
          v-if="recentNotes.length > 0"
          class="mb-2 mt-4 text-xs font-bold uppercase tracking-widest text-theme-text-very-muted"
        >
          {{ globalStore.config.quickAccessTitle }}
        </p>
        <RouterLink
          v-for="note in recentNotes.slice(
            0,
            globalStore.config.quickAccessLimit,
          )"
          :key="note.title"
          :to="{ name: 'note', params: { title: note.title } }"
          class="mb-1"
        >
          <CustomButton :label="note.title" />
        </RouterLink>
        <RouterLink
          v-if="notes.length > globalStore.config.quickAccessLimit"
          :to="{
            name: 'search',
            query: {
              term: globalStore.config.quickAccessTerm,
              sortBy: searchSortOptions[globalStore.config.quickAccessSort],
            },
          }"
          title="查看更多"
          ><CustomButton :iconPath="mdiDotsHorizontal"
        /></RouterLink>
      </LoadingIndicator>
    </div>
  </div>
</template>

<script setup>
import { mdiDotsHorizontal } from "@mdi/js";
import { useToast } from "primevue/usetoast";
import { computed, onMounted, ref, watch } from "vue";
import { RouterLink } from "vue-router";

import { apiErrorHandler, getNotes } from "../api.js";
import CustomButton from "../components/CustomButton.vue";
import LoadingIndicator from "../components/LoadingIndicator.vue";
import Logo from "../components/Logo.vue";
import { searchSortOptions } from "../constants.js";
import { useGlobalStore } from "../globalStore.js";
import SearchInput from "../partials/SearchInput.vue";

const globalStore = useGlobalStore();
const loadingIndicator = ref();
const notes = ref([]);
const toast = useToast();

const pinnedNotes = computed(() =>
  notes.value.filter((note) => note.pinned),
);
const recentNotes = computed(() =>
  notes.value.filter((note) => !note.pinned),
);

function init() {
  if (globalStore.config.quickAccessHide) {
    return;
  }
  getNotes(
    globalStore.config.quickAccessTerm,
    globalStore.config.quickAccessSort,
    // Order by ascending if sorting by title, descending otherwise.
    globalStore.config.quickAccessSort === "title"
      ? "asc"
      : "desc",
    // Limit is increased by 1 to check if there are more notes than the limit.
    globalStore.config.quickAccessLimit + 1,
  )
    .then((data) => {
      notes.value = data;
      loadingIndicator.value.setLoaded();
    })
    .catch((error) => {
      loadingIndicator.value.setFailed();
      apiErrorHandler(error, toast);
    });
}

// Watch to allow for delayed config load.
watch(() => globalStore.config.quickAccessTerm, init);
onMounted(init);
</script>
