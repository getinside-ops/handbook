<script setup lang="ts">
import { ref, computed } from 'vue'
import { useData } from 'vitepress'

const props = defineProps<{ id: string; title?: string }>()
const { lang } = useData()
const en = computed(() => lang.value.startsWith('en'))
const box = ref<HTMLElement>()
const src = computed(() => `https://docs.google.com/presentation/d/${props.id}/embed?start=false&loop=false&delayms=3000`)
const open = computed(() => `https://docs.google.com/presentation/d/${props.id}/present`)
function fullscreen() {
  box.value?.requestFullscreen?.()
}
</script>

<template>
  <div class="gi-deck">
    <div class="gi-deck-bar">
      <button class="ds-btn ds-btn--ghost" type="button" @click="fullscreen">{{ en ? 'Full screen' : 'Plein écran' }}</button>
      <a class="ds-btn ds-btn--ghost" :href="open" target="_blank" rel="noopener">{{ en ? 'Open in a new tab ↗' : 'Ouvrir dans un nouvel onglet ↗' }}</a>
    </div>
    <div ref="box" class="gi-deck-frame">
      <iframe :src="src" :title="title || 'Deck'" allowfullscreen loading="lazy" />
    </div>
  </div>
</template>

<style scoped>
.gi-deck-bar { display: flex; flex-wrap: wrap; gap: .75rem; margin-bottom: 1rem; }
.gi-deck-bar .ds-btn { height: 2.75rem; padding-inline: 1.25rem; text-decoration: none; }
.gi-deck-frame { aspect-ratio: 16 / 9; width: 100%; border: 2px solid var(--hard-color, #0c0c09); background: #fff; }
.gi-deck-frame iframe { width: 100%; height: 100%; border: 0; display: block; }
@media print { .gi-deck { display: none; } }
</style>
