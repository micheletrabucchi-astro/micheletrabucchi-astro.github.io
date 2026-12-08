<script setup>
  import { ref, useId } from 'vue';
  import { useResizeObserver } from '@vueuse/core';

  defineProps({
    font: { type: String, required: true }
  });

  const abstract = ref(null);
  const expanded = ref(false);
  const hasOverflow = ref(false);
  const id = useId();
  const previewLines = 5;

  useResizeObserver(abstract, () => {
    const el = abstract.value;
    if (!el) return;
    const lineHeight = parseFloat(getComputedStyle(el).lineHeight);
    hasOverflow.value = el.getBoundingClientRect().height > previewLines * lineHeight + 1;
  });
</script>

<template>
  <div class="abstract-preview">
    <div :id="id" class="abstract-window" :class="{ collapsed: hasOverflow && !expanded }">
      <p ref="abstract" class="abstract"><slot></slot></p>
    </div>
    <button v-if="hasOverflow" type="button" class="abstract-toggle"
      :aria-expanded="expanded" :aria-controls="id" @click="expanded = !expanded">
      {{ expanded ? 'Show less' : 'Show more' }}
    </button>
  </div>
</template>

<style scoped>
  .abstract-preview, .abstract-window {
    display: contents;
  }
  .abstract {
    padding: 10px 30px 10px 30px;
    font-size: 14pt;
    font-family: v-bind(font);
    font-style: normal;
    font-weight: 300;
    color: #414141;
    margin-bottom: 10px;
    text-align: justify;
  }
  .abstract-toggle {
    display: none;
  }
  @media (max-width: 1279px) {
    .abstract-preview {
      display: block;
      width: 100%;
      max-width: 75ch;
      font-family: v-bind(font);
      padding: 10px 0;
      margin-bottom: 10px;
    }
    .abstract-window {
      display: block;
    }
    .abstract {
      padding: 0;
      margin: 0;
      font-size: 1rem;
      line-height: 1.6;
      text-align: left;
    }
    .abstract-window.collapsed {
      max-height: 8rem;
      overflow: hidden;
      mask-image: linear-gradient(to bottom, black 60%, transparent 100%);
    }
    .abstract-toggle {
      display: block;
      margin: 0 auto;
      padding: 0 12px;
      min-height: 44px;
      border: 0;
      background: transparent;
      color: #414141;
      font: inherit;
      text-decoration: underline;
      cursor: pointer;
    }
  }
</style>
