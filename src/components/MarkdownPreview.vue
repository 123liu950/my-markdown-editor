<template>
  <div class="preview preview-root" :class="{ dark: isDark }">
    <transition name="preview-switch" mode="out-in">
      <el-skeleton v-if="loading" :rows="12" animated />
      <div v-else class="preview-layout">
        <div class="content">
          <div class="markdown-body" v-html="html"></div>
        </div>

        <div v-if="headings.length" class="toc" :class="{ collapsed: !tocExpanded }">
          <div class="toc-header">
            <div class="toc-title">目录</div>
            <button class="toc-toggle" type="button" @click="toggleToc">
              {{ tocExpanded ? '收起' : '展开' }}
            </button>
          </div>

          <div v-show="tocExpanded" class="toc-items">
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
  width: 200px;
  padding: 12px 8px;
  border-left: 1px solid var(--el-border-color-lighter, #ebeef5);
  overflow: auto;
  position: absolute;
  right: 0;
  top: 50%;
  transform: translateY(-50%);
  max-height: 80vh;
  flex-shrink: 0;
  z-index: 20;
  transition: width 0.2s ease, padding 0.2s ease;
}

.toc.collapsed {
  width: 44px;
  padding: 12px 4px;
}

.preview-switch-enter-active,
.preview-switch-leave-active {
  transition: opacity 0.15s ease, transform 0.15s ease;
}

.preview-switch-enter-from,
.preview-switch-leave-to {
  opacity: 0;
  transform: translateY(4px);
}

.toc-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 6px;
  margin-bottom: 8px;
}

.toc-title {
  font-weight: 600;
  color: var(--el-text-color-secondary, #909399);
}

.toc.collapsed .toc-title {
  display: none;
}

.toc-toggle {
  border: 0;
  background: transparent;
  color: var(--el-text-color-regular, #606266);
  cursor: pointer;
  font-size: 12px;
  white-space: nowrap;
}

.toc-item {
  padding: 2px 0;
}

.toc-link {
  border: 0;
  background: transparent;
  color: var(--el-text-color-regular, #606266);
  cursor: pointer;
  font-size: 12px;
  max-width: 180px;
  text-align: left;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.content {
  height: 100%;
  overflow: auto;
  padding: 0 16px 0 16px;
}

.toc.collapsed .toc-items {
  display: none;
}

.preview-root.dark .markdown-body {
  background-color: transparent !important;
  color: var(--el-text-color-regular) !important;
}

.preview-root.dark .markdown-body h1,
.preview-root.dark .markdown-body h2,
.preview-root.dark .markdown-body h3,
.preview-root.dark .markdown-body h4,
.preview-root.dark .markdown-body h5,
.preview-root.dark .markdown-body h6 {
  color: var(--el-text-color-primary) !important;
}

.preview-root.dark .markdown-body p,
.preview-root.dark .markdown-body li {
  color: var(--el-text-color-regular) !important;
}

.preview-root.dark .markdown-body a {
  color: var(--el-color-primary) !important;
}

.preview-root.dark .markdown-body blockquote {
  color: var(--el-text-color-secondary) !important;
}

.preview-root.dark .markdown-body pre,
.preview-root.dark .markdown-body code {
  background-color: rgba(0, 0, 0, 0.3) !important;
  color: var(--el-text-color-primary) !important;
}

.preview-root:not(.dark) .markdown-body {
  background-color: var(--el-bg-color-page, #fff) !important;
  color: var(--el-text-color-regular, #606266) !important;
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
  color: var(--el-text-color-regular, #606266) !important;
}

.preview-root:not(.dark) .markdown-body pre,
.preview-root:not(.dark) .markdown-body code {
  background-color: var(--el-fill-color-lighter, #f5f7fa) !important;
  color: var(--el-text-color-primary, #303133) !important;
}

.preview-root:not(.dark) .markdown-body table {
  color: var(--el-text-color-regular, #606266) !important;
}

.preview-root:not(.dark) .markdown-body th,
.preview-root:not(.dark) .markdown-body td {
  border-color: var(--el-border-color-lighter, #ebeef5) !important;
}

.preview-root:not(.dark) .markdown-body hr {
  border-top-color: var(--el-border-color-lighter, #ebeef5) !important;
}

.preview-root:not(.dark) .toc {
  background: var(--el-bg-color-page, #fff) !important;
}

.preview-root:not(.dark) .toc-link,
.preview-root:not(.dark) .toc-toggle {
  color: var(--el-text-color-regular, #606266) !important;
}
</style>

