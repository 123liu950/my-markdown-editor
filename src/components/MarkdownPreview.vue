<template>
  <div class="preview preview-root" :class="{ dark: isDark }">
    <transition name="preview-switch" mode="out-in">
      <el-skeleton v-if="loading" :rows="12" animated />
      <div v-else class="preview-layout">
        <div class="content" @mouseenter="onContentHover(true)" @mouseleave="onContentHover(false)">
          <div class="markdown-body" v-html="html"></div>
        </div>

        <div v-if="headings.length" class="toc" :class="{ collapsed: !tocExpanded }">
          <div class="toc-items" v-show="tocExpanded">
            <div class="toc-title">目录</div>
            <div
              v-for="h in headings"
              :key="h.id"
              class="toc-item"
              :style="{ paddingLeft: `${(h.level - 1) * 12}px` }"
            >
              <button class="toc-link" type="button" @click="scrollToHeading(h.id)">
                {{ h.text }}
              </button>
            </div>
          </div>
          <button class="toc-toggle-btn" type="button" @click="toggleToc" :title="tocExpanded ? '收起目录' : '展开目录'">
            {{ tocExpanded ? '»' : '«' }}
          </button>
        </div>
      </div>
    </transition>
  </div>
</template>

<script setup>
import { onBeforeUnmount, ref, watch } from 'vue'
import { renderMarkdown } from '../lib/markdown'

const props = defineProps({
  content: { type: String, default: '' },
  loading: { type: Boolean, default: false },
  isDark: { type: Boolean, default: false }
})

const html = ref('')
const headings = ref([])
const tocExpanded = ref(true)
let renderTimer = null

watch(
  () => props.content,
  (v) => {
    if (renderTimer) clearTimeout(renderTimer)
    renderTimer = setTimeout(() => {
      const result = renderMarkdown(v)
      html.value = result.html
      headings.value = result.headings || []
    }, 80)
  },
  { immediate: true }
)

function scrollToHeading(id) {
  const el = document.getElementById(id)
  if (!el) return
  el.scrollIntoView({ behavior: 'smooth', block: 'start' })
}

function toggleToc() {
  tocExpanded.value = !tocExpanded.value
}

function onContentHover(isHover) {
  const content = document.querySelector('.preview .content')
  if (content) {
    content.classList.toggle('show-scrollbar', isHover)
  }
}

onBeforeUnmount(() => {
  if (renderTimer) clearTimeout(renderTimer)
})
</script>

<style scoped>
.preview {
  height: 100%;
  overflow: hidden;
}

.preview-layout {
  height: 100%;
  position: relative;
}

.toc {
  position: absolute;
  right: 0;
  top: 50%;
  transform: translateY(-50%);
  max-height: 80vh;
  z-index: 20;
  display: flex;
  transition: right 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.toc.collapsed {
  right: 0;
}

.toc-items {
  width: 200px;
  padding: 16px 12px;
  background: var(--app-bg-primary);
  border-left: 1px solid var(--app-border);
  overflow-y: auto;
  overflow-x: hidden;
  flex-shrink: 0;
}

.toc.collapsed .toc-items {
  display: none;
}

.toc-title {
  font-weight: 600;
  font-size: 12px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  color: var(--app-text-tertiary);
  margin-bottom: 12px;
  padding: 0 4px;
}

.toc-item {
  padding: 2px 0;
}

.toc-link {
  border: 0;
  background: transparent;
  color: var(--app-text-secondary);
  cursor: pointer;
  font-size: 13px;
  width: 100%;
  text-align: left;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  padding: 4px 8px;
  border-radius: 4px;
  transition: var(--app-transition);
}

.toc-link:hover {
  color: var(--app-primary);
  background: var(--app-bg-secondary);
}

.toc-toggle-btn {
  position: absolute;
  left: -24px;
  top: 50%;
  transform: translateY(-50%);
  width: 24px;
  height: 48px;
  background: var(--app-bg-secondary);
  border: 1px solid var(--app-border);
  border-right: none;
  border-radius: 8px 0 0 8px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 12px;
  color: var(--app-text-tertiary);
  transition: background 0.2s ease, color 0.2s ease;
}

.toc-toggle-btn:hover {
  background: var(--app-bg-hover);
  color: var(--app-text-primary);
}

.preview-switch-enter-active,
.preview-switch-leave-active {
  transition: opacity 0.2s ease, transform 0.2s ease;
}

.preview-switch-enter-from,
.preview-switch-leave-to {
  opacity: 0;
  transform: translateY(8px);
}

.content {
  height: 100%;
  overflow: auto;
  padding: 32px 24px;
  max-width: 800px;
  scrollbar-width: none;
  -ms-overflow-style: none;
}

.content::-webkit-scrollbar {
  width: 0;
  height: 0;
}

.content.show-scrollbar {
  scrollbar-width: thin;
  -ms-overflow-style: auto;
}

.content.show-scrollbar::-webkit-scrollbar {
  width: 8px;
  height: 8px;
}

.content.show-scrollbar::-webkit-scrollbar-track {
  background: transparent;
}

.content.show-scrollbar::-webkit-scrollbar-thumb {
  background: var(--app-border);
  border-radius: 4px;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.content.show-scrollbar:hover::-webkit-scrollbar-thumb {
  opacity: 1;
}

.preview-root.dark .markdown-body {
  background-color: transparent !important;
  color: var(--app-text-secondary) !important;
}

.preview-root.dark .markdown-body h1,
.preview-root.dark .markdown-body h2,
.preview-root.dark .markdown-body h3,
.preview-root.dark .markdown-body h4,
.preview-root.dark .markdown-body h5,
.preview-root.dark .markdown-body h6 {
  color: var(--app-text-primary) !important;
}

.preview-root.dark .markdown-body p,
.preview-root.dark .markdown-body li {
  color: var(--app-text-secondary) !important;
}

.preview-root.dark .markdown-body a {
  color: var(--app-primary-light) !important;
}

.preview-root.dark .markdown-body blockquote {
  color: var(--app-text-secondary) !important;
  background: var(--app-bg-secondary) !important;
}

.preview-root.dark .markdown-body pre,
.preview-root.dark .markdown-body code {
  background-color: var(--app-bg-secondary) !important;
  color: var(--app-text-primary) !important;
}

.preview-root:not(.dark) .markdown-body {
  background-color: transparent !important;
  color: var(--app-text-secondary) !important;
}

.preview-root:not(.dark) .markdown-body h1,
.preview-root:not(.dark) .markdown-body h2,
.preview-root:not(.dark) .markdown-body h3,
.preview-root:not(.dark) .markdown-body h4,
.preview-root:not(.dark) .markdown-body h5,
.preview-root:not(.dark) .markdown-body h6,
.preview-root:not(.dark) .markdown-body p,
.preview-root:not(.dark) .markdown-body li,
.preview-root:not(.dark) .markdown-body a,
.preview-root:not(.dark) .markdown-body blockquote {
  color: var(--app-text-secondary) !important;
}

.preview-root:not(.dark) .markdown-body pre,
.preview-root:not(.dark) .markdown-body code {
  background-color: var(--app-bg-secondary) !important;
  color: var(--app-text-primary) !important;
}

.preview-root:not(.dark) .markdown-body table {
  color: var(--app-text-secondary) !important;
}

.preview-root:not(.dark) .markdown-body th,
.preview-root:not(.dark) .markdown-body td {
  border-color: var(--app-border) !important;
}

.preview-root:not(.dark) .markdown-body hr {
  border-top-color: var(--app-border) !important;
}

.preview-root:not(.dark) .toc {
  background: var(--app-bg-primary) !important;
}

.preview-root:not(.dark) .toc-link {
  color: var(--app-text-secondary) !important;
}
</style>

