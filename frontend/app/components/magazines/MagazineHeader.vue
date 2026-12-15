<template>
  <header class="mag-header" :class="{ 'has-cover': image, compact: !coverUrl }">
    <img v-if="image" class="mag-backdrop" :src="image" alt="" aria-hidden="true" />
    <div class="mag-topbar">
      <NuxtLink class="mag-back" :to="backLink">← {{ backLabel }}</NuxtLink>
      <slot name="navigation" />
    </div>
    <div class="mag-header-panel">
      <div class="mag-header-copy">
        <h1 :class="{ 'long-title': title.length > 35 }">
          <NuxtLink v-if="titleHref" :to="titleHref">{{ title }}</NuxtLink
          ><template v-else>{{ title }}</template>
        </h1>
        <p v-if="subtitle">{{ subtitle }}</p>
        <slot />
        <p v-if="failed && coverUrl" class="mag-muted">Capa indisponível.</p>
      </div>
      <figure v-if="image" class="mag-header-cover">
        <button v-if="zoom" type="button" :aria-label="`Ampliar capa de ${title}`" @click="gallery?.open(0)">
          <img :src="image" :alt="`Capa de ${title}`" @error="failed = true" />
        </button>
        <NuxtLink v-else-if="coverHref" :to="coverHref"
          ><img :src="image" :alt="coverCaption || title" @error="failed = true"
        /></NuxtLink>
        <button v-if="zoom" type="button" class="mag-button" @click="gallery?.open(0)">Ver capa</button>
        <figcaption v-if="coverCaption">{{ coverCaption }}</figcaption>
      </figure>
    </div>
    <div v-if="$slots.personal" class="mag-personal"><slot name="personal" /></div>
    <MediaImageGallery
      v-if="zoom && coverUrl && !failed"
      ref="gallery"
      :title="title"
      :images="[coverUrl]"
      viewer-only
    />
  </header>
</template>
<script setup lang="ts">
import MediaImageGallery from '~/components/media/MediaImageGallery.vue'
const props = defineProps<{
  title: string
  subtitle?: string
  titleHref?: string
  backLink: string
  backLabel: string
  coverUrl?: string | null
  coverHref?: string
  coverCaption?: string
  zoom?: boolean
}>()
const { resolveMediaUrl } = useMediaUrl()
const failed = ref(false)
const image = computed(() => (!failed.value ? resolveMediaUrl(props.coverUrl) : null))
const gallery = ref<InstanceType<typeof MediaImageGallery> | null>(null)
watch(
  () => props.coverUrl,
  () => {
    failed.value = false
  },
)
</script>
<style scoped>
.mag-header {
  position: relative;
  isolation: isolate;
  overflow: hidden;
  display: grid;
  gap: 28px;
  padding: clamp(20px, 4vw, 36px);
  border: 1px solid var(--base-color-border);
  border-radius: 40px;
  background: var(--base-color-surface-strong);
}
.mag-backdrop {
  position: absolute;
  inset: -24px;
  width: calc(100% + 48px);
  height: calc(100% + 48px);
  object-fit: cover;
  filter: blur(24px);
  opacity: 0.06;
  z-index: -1;
  pointer-events: none;
}
.mag-topbar {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 16px 24px;
}
.mag-back {
  width: fit-content;
  font-size: 0.88rem;
  color: var(--base-color-text-secondary);
}
.mag-header-panel {
  display: grid;
  gap: 32px;
  align-items: start;
}
.has-cover .mag-header-panel {
  grid-template-columns: minmax(0, 1.1fr) minmax(0, 1fr);
}
h1 {
  margin: 0;
  font-size: clamp(2.4rem, 5.5vw, 4.6rem);
  line-height: 1.04;
  letter-spacing: -0.045em;
  overflow-wrap: anywhere;
}
h1.long-title {
  font-size: clamp(2rem, 4.5vw, 3.6rem);
}
.compact h1 {
  font-size: clamp(2rem, 5vw, 3.5rem);
}
h1 a {
  color: inherit;
  text-decoration: none;
}
h1 a:hover {
  text-decoration: underline;
  text-decoration-thickness: 2px;
  text-underline-offset: 6px;
}
.mag-header-copy {
  min-width: 0;
}
.mag-header-copy > p {
  margin: 20px 0 0;
  color: var(--base-color-text-secondary);
  font-size: 1.1rem;
  line-height: 1.6;
}
.mag-header-cover {
  display: grid;
  justify-items: center;
  align-content: start;
  gap: 12px;
  margin: 0;
  min-width: 0;
}
.mag-header-cover > button:first-child {
  background: transparent;
  padding: 0;
  border: 0;
  cursor: zoom-in;
}
.mag-header-cover img {
  display: block;
  width: auto;
  height: auto;
  max-width: 100%;
  max-height: 560px;
  object-fit: contain;
  border-radius: 12px;
}
.mag-header-cover figcaption {
  color: var(--base-color-text-secondary);
  font-size: 0.82rem;
  line-height: 1.5;
  text-align: center;
}
.mag-header-cover .mag-button {
  border: 1px solid var(--base-color-border);
  background: transparent;
  border-radius: 16px;
  min-height: 44px;
  padding: 10px 16px;
  color: inherit;
  cursor: pointer;
}
.mag-personal {
  border-top: 1px solid var(--base-color-border);
  padding-top: 24px;
  min-width: 0;
}
.mag-personal :deep(.comments-panel.editorial) {
  padding: 0;
  border: 0;
  border-radius: 0;
  background: transparent;
}
:focus-visible {
  outline: 2px solid var(--base-color-focus);
  outline-offset: 3px;
}
@media (max-width: 700px) {
  .has-cover .mag-header-panel {
    grid-template-columns: minmax(0, 1fr);
  }
  .mag-header {
    border-radius: 28px;
    gap: 24px;
  }
  .mag-header-cover img {
    max-height: 380px;
  }
}
</style>
