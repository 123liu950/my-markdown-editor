<template>
  <div class="app-root">
    <div class="main-layout">
      <el-aside class="left-aside" :class="{ collapsed: asideCollapsed }">
        <div class="aside-content">
          <NoteList
            :notes="notes"
            :activeNoteId="activeNoteId"
            @create="handleCreate"
            @select="handleSelect"
            @delete="handleDelete"
            @rename="handleRename"
          />
        </div>
      </el-aside>

      <button class="aside-toggle-btn" :class="{ collapsed: asideCollapsed }" @click="toggleAside" :title="asideCollapsed ? '展开侧边栏' : '收起侧边栏'">
        {{ asideCollapsed ? '→' : '←' }}
      </button>

      <main class="right-main">
        <div v-if="loading" class="loading-area">
          <el-skeleton :rows="10" animated />
        </div>

        <div v-else class="right-content">
          <template v-if="isMobile">
            <el-tabs v-model="mobileTab" stretch class="mobile-tabs">
              <el-tab-pane label="编辑" name="edit">
                <div class="pane-body">
                  <MarkdownEditor
                    v-if="activeNote"
                    :content="activeNote.content"
                    :noteId="activeNote.id"
                    :noteTitle="activeNote.title"
                    @update:content="handleContentChange"
                    @request-save="handleRequestSave"
                  />
                  <div v-else class="empty-right">暂无笔记，点击左侧「新建笔记」开始创作</div>
                </div>
              </el-tab-pane>
              <el-tab-pane label="预览" name="preview">
                <div class="pane-body">
                  <div v-if="saveHint" class="save-hint">{{ saveHint }}</div>
                  <MarkdownPreview
                    :content="activeNote ? activeNote.content : ''"
                    :loading="previewLoading"
                    :isDark="isDark"
                  />
                </div>
              </el-tab-pane>
            </el-tabs>
          </template>

          <template v-else>
            <div class="desktop-toolbar">
              <div class="toolbar-left">
                <span class="brand-icon">📝</span>
                <span class="brand-text">Markdown</span>
              </div>
              <div class="toolbar-right">
                <template v-if="activeNote">
                  <button class="toolbar-btn" @click="triggerImage">插入图片</button>
                  <button class="toolbar-btn" @click="exportPdf">导出 PDF</button>
                </template>
                <button class="theme-btn" @click="toggleTheme" :title="isDark ? '切换到浅色模式' : '切换到深色模式'">
                  {{ isDark ? '☀️' : '🌙' }}
                </button>
              </div>
            </div>
            <div class="desktop-split" ref="desktopSplitRef">
              <div class="editor-col" :style="getEditorStyle()">
                <MarkdownEditor
                  v-if="activeNote"
                  :content="activeNote.content"
                  :noteId="activeNote.id"
                  :noteTitle="activeNote.title"
                  :selection="selection"
                  @update:content="handleContentChange"
                  @request-save="handleRequestSave"
                  @update:selection="handleSelectionUpdate"
                />
                <div v-else class="empty-right">暂无笔记，点击左侧「新建笔记」开始创作</div>
              </div>
              <div class="split-handle" @mousedown="onDragStart">
                <div class="split-handle-bar"></div>
              </div>
              <div class="preview-col">
                <div v-if="saveHint" class="save-hint">{{ saveHint }}</div>
                <MarkdownPreview
                  :content="activeNote ? activeNote.content : ''"
                  :loading="previewLoading"
                  :isDark="isDark"
                />
              </div>
            </div>
          </template>
        </div>
      </main>
    </div>
  </div>
</template>

<script setup>
import { computed, onBeforeUnmount, onMounted, ref, watch, nextTick } from 'vue'
import { ElMessage } from 'element-plus'
import hlGithub from 'highlight.js/styles/github.css?url'
import hlGithubDark from 'highlight.js/styles/github-dark.css?url'

import NoteList from './components/NoteList.vue'
import MarkdownEditor from './components/MarkdownEditor.vue'
import MarkdownPreview from './components/MarkdownPreview.vue'

import { createEmptyNote, loadState, saveState } from './lib/storage'
import { renderMarkdown } from './lib/markdown'

const notes = ref([])
const activeNoteId = ref(null)
const loading = ref(true)
const previewLoading = ref(false)
const isMobile = ref(false)
const mobileTab = ref('edit')
const isDark = ref(false)
const asideCollapsed = ref(false)
const saveHint = ref('')
let saveHintTimer = null
const desktopSplitRef = ref(null)
const editorWidth = ref(520)
const selection = ref({ start: 0, end: 0 })

let previewTimer = null

const activeNote = computed(() => notes.value.find((n) => n.id === activeNoteId.value) || null)

function triggerImage() {
  const input = document.createElement('input')
  input.type = 'file'
  input.accept = 'image/*'
  input.onchange = (e) => {
    const file = e.target.files?.[0]
    if (!file) return
    const reader = new FileReader()
    reader.onload = () => {
      const base64 = String(reader.result || '')
      if (base64) {
        handleInsertMarkdown(`![image](${base64})`)
      }
    }
    reader.readAsDataURL(file)
  }
  input.click()
}

function escapeHtml(s) {
  return String(s || '')
    .replaceAll('&', '&amp;')
    .replaceAll('<', '&lt;')
    .replaceAll('>', '&gt;')
    .replaceAll('"', '&quot;')
    .replaceAll("'", '&#39;')
}

function exportPdf() {
  const noteTitle = activeNote.value?.title || 'Markdown 笔记'
  const result = renderMarkdown(activeNote.value?.content || '')
  const w = window.open('', '_blank')
  if (!w) {
    ElMessage.warning('浏览器拦截了弹窗，无法导出 PDF')
    return
  }

  w.document.open()
  w.document.write(`<!doctype html><html><head><meta charset="UTF-8"/><title>${escapeHtml(noteTitle)}</title></head><body></body></html>`)

  const head = w.document.head
  Array.from(document.querySelectorAll('style, link[rel="stylesheet"]')).forEach((node) => {
    head.appendChild(node.cloneNode(true))
  })

  w.document.body.innerHTML = `<h1 style="margin:0 0 16px;font-size:20px;">${escapeHtml(noteTitle)}</h1><div class="markdown-body">${result.html}</div>`
  w.document.close()
  w.focus()
  setTimeout(() => {
    w.print()
  }, 200)
}

function handleInsertMarkdown(markdown) {
  const note = activeNote.value
  if (!note) return
  const content = note.content || ''
  const { start } = selection.value
  const before = content.slice(0, start)
  const after = content.slice(start)
  note.content = `${before}${markdown}${after}`
  note.updateTime = new Date().toISOString()
}

function handleSelectionUpdate(sel) {
  selection.value = sel
}

function getEditorStyle() {
  if (isMobile.value) return {}
  if (asideCollapsed.value) {
    return {}
  }
  return { width: `${editorWidth.value}px` }
}

function updateEditorWidth() {
  if (isMobile.value) return
  const split = desktopSplitRef.value
  if (!split) return
  const w = split.getBoundingClientRect().width
  const half = Math.floor(w / 2)
  editorWidth.value = half
}

function onDragStart(e) {
  if (isMobile.value) return
  const split = desktopSplitRef.value
  if (!split) return

  const startX = e.clientX
  const startWidth = editorWidth.value
  const minEditor = 260
  const minPreview = 260
  const splitWidth = split.getBoundingClientRect().width

  document.body.style.userSelect = 'none'

  function onMove(ev) {
    const dx = ev.clientX - startX
    const next = startWidth + dx
    const clamped = Math.max(minEditor, Math.min(splitWidth - minPreview, next))
    editorWidth.value = clamped
  }

  function onUp() {
    document.body.style.userSelect = ''
    window.removeEventListener('mousemove', onMove)
    window.removeEventListener('mouseup', onUp)
  }

  window.addEventListener('mousemove', onMove)
  window.addEventListener('mouseup', onUp)
}

function setHljsTheme(dark) {
  const id = 'hljs-theme-link'
  let link = document.getElementById(id)
  if (!link) {
    link = document.createElement('link')
    link.id = id
    link.rel = 'stylesheet'
    document.head.appendChild(link)
  }
  link.href = dark ? hlGithubDark : hlGithub
}

function applyTheme(dark) {
  const html = document.documentElement
  const body = document.body
  if (dark) {
    html.classList.add('dark')
    body.classList.add('dark')
  } else {
    html.classList.remove('dark')
    body.classList.remove('dark')
  }
  setHljsTheme(dark)
  isDark.value = dark
}

function toggleTheme() {
  applyTheme(!document.documentElement.classList.contains('dark'))
}

function toggleAside() {
  asideCollapsed.value = !asideCollapsed.value
}

function persist() {
  saveState({ notes: notes.value, activeNoteId: activeNoteId.value })
}

function handleCreate() {
  const note = createEmptyNote()
  notes.value = [...notes.value, note]
  activeNoteId.value = note.id
  persist()
  ElMessage.success('笔记已创建')
}

function handleSelect(id) {
  activeNoteId.value = id
}

function handleDelete(id) {
  const next = notes.value.filter((n) => n.id !== id)
  notes.value = next
  if (activeNoteId.value === id) activeNoteId.value = next[0]?.id || null
  persist()
  ElMessage.success('笔记已删除')
}

function handleRename(payload) {
  if (!payload || typeof payload.id !== 'string') return
  const note = notes.value.find((n) => n.id === payload.id)
  if (!note) return
  note.title = String(payload.title || '').trim() || note.title
  note.updateTime = new Date().toISOString()
  persist()
  showSaveHint('标题已更新')
}

function handleContentChange(content) {
  const note = activeNote.value
  if (!note) return
  note.content = content
  note.updateTime = new Date().toISOString()
}

function handleRequestSave(payload) {
  persist()
  if (payload?.reason === 'debounced') showSaveHint('笔记已保存')
}

function showSaveHint(text) {
  saveHint.value = text
  if (saveHintTimer) clearTimeout(saveHintTimer)
  saveHintTimer = setTimeout(() => {
    saveHint.value = ''
  }, 1500)
}

function updateMobile() {
  isMobile.value = window.innerWidth < 1024
}

onMounted(() => {
  updateMobile()
  isDark.value = window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches
  applyTheme(isDark.value)

  nextTick(() => {
    if (isMobile.value) return
    const split = desktopSplitRef.value
    if (!split) return
    const w = split.getBoundingClientRect().width
    const minEditor = 260
    const minPreview = 260
    const half = Math.floor(w / 2)
    editorWidth.value = Math.max(minEditor, Math.min(w - minPreview, half))
  })

  const state = loadState()
  notes.value = state.notes
  activeNoteId.value = state.activeNoteId
  loading.value = false
  if (state.corrupted) ElMessage.warning('本地数据异常，已重置为空状态')

  window.addEventListener('resize', updateMobile)
})

onBeforeUnmount(() => {
  window.removeEventListener('resize', updateMobile)
  if (previewTimer) clearTimeout(previewTimer)
  if (saveHintTimer) clearTimeout(saveHintTimer)
})

watch(
  () => activeNoteId.value,
  async () => {
    previewLoading.value = true
    await nextTick()
    if (previewTimer) clearTimeout(previewTimer)
    previewTimer = setTimeout(() => {
      previewLoading.value = false
    }, 150)
  }
)

watch(asideCollapsed, async () => {
  await nextTick()
  updateEditorWidth()
})
</script>

<style scoped>
.app-root {
  height: 100%;
  display: flex;
  flex-direction: column;
}

.main-layout {
  flex: 1;
  display: flex;
  overflow: hidden;
  position: relative;
}

.left-aside {
  position: relative;
  width: 280px;
  border-right: 1px solid var(--app-border);
  background: var(--app-bg-primary);
  display: flex;
  flex-direction: column;
  overflow: hidden;
  transition: width 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  flex-shrink: 0;
}

.left-aside.collapsed {
  width: 0;
  border-right: none;
}

.aside-content {
  height: 100%;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.aside-toggle-btn {
  position: absolute;
  left: 280px;
  top: 50%;
  transform: translateY(-50%);
  width: 20px;
  height: 48px;
  background: var(--app-bg-secondary);
  border: 1px solid var(--app-border);
  border-left: none;
  border-radius: 0 8px 8px 0;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 12px;
  color: var(--app-text-tertiary);
  transition: left 0.3s cubic-bezier(0.4, 0, 0.2, 1), background 0.2s ease, color 0.2s ease;
  z-index: 20;
}

.aside-toggle-btn:hover {
  background: var(--app-bg-hover);
  color: var(--app-text-primary);
}

.aside-toggle-btn.collapsed {
  left: 0;
  border-radius: 0 8px 8px 0;
  box-shadow: var(--app-shadow);
}

.right-main {
  flex: 1;
  padding: 0;
  overflow: hidden;
  position: relative;
  background: var(--app-bg-primary);
}

.loading-area {
  padding: 32px;
}

.right-content {
  height: 100%;
  display: flex;
  flex-direction: column;
}

.mobile-tabs {
  height: 100%;
  display: flex;
  flex-direction: column;
}

.mobile-tabs :deep(.el-tabs__header) {
  margin: 0;
  background: var(--app-bg-primary);
  padding: 0 16px;
}

.mobile-tabs :deep(.el-tabs__nav-wrap::after) {
  display: none;
}

.mobile-tabs :deep(.el-tabs__item) {
  color: var(--app-text-tertiary);
  font-weight: 500;
}

.mobile-tabs :deep(.el-tabs__item.is-active) {
  color: var(--app-primary);
}

.mobile-tabs :deep(.el-tabs__active-bar) {
  background-color: var(--app-primary);
}

.pane-body {
  height: calc(100% - 50px);
  overflow: auto;
  position: relative;
}

.desktop-toolbar {
  height: 48px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 16px;
  border-bottom: 1px solid var(--app-border);
  background: var(--app-bg-primary);
  flex-shrink: 0;
}

.toolbar-left {
  display: flex;
  align-items: center;
  gap: 8px;
}

.brand-icon {
  font-size: 18px;
}

.brand-text {
  font-size: 14px;
  font-weight: 600;
  color: var(--app-text-primary);
}

.toolbar-right {
  display: flex;
  align-items: center;
  gap: 8px;
}

.toolbar-btn {
  padding: 6px 12px;
  background: var(--app-bg-secondary);
  border: 1px solid var(--app-border);
  border-radius: var(--app-radius);
  color: var(--app-text-secondary);
  font-size: 13px;
  font-weight: 500;
  cursor: pointer;
  transition: var(--app-transition);
}

.toolbar-btn:hover {
  background: var(--app-bg-hover);
  color: var(--app-text-primary);
  border-color: var(--app-border);
}

.theme-btn {
  width: 32px;
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  border: none;
  background: transparent;
  border-radius: var(--app-radius);
  cursor: pointer;
  font-size: 14px;
  color: var(--app-text-secondary);
  transition: var(--app-transition);
}

.theme-btn:hover {
  background: var(--app-bg-hover);
  color: var(--app-text-primary);
}

.desktop-split {
  flex: 1;
  display: flex;
  overflow: hidden;
}

.editor-col {
  flex: 1;
  overflow: auto;
  background: var(--app-bg-primary);
}

.editor-col:not([style*="width"]) {
  flex: 1;
}

.editor-col[style*="width"] {
  flex: 0 0 auto;
}

.preview-col {
  flex: 1;
  overflow: hidden;
  padding: 0;
  position: relative;
  background: var(--app-bg-secondary);
}

.split-handle {
  width: 8px;
  cursor: col-resize;
  background: transparent;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.2s ease;
  position: relative;
  flex-shrink: 0;
}

.split-handle:hover {
  background: rgba(79, 70, 229, 0.08);
}

.split-handle:active {
  background: rgba(79, 70, 229, 0.15);
}

.split-handle-bar {
  width: 2px;
  height: 40px;
  background: var(--app-border);
  border-radius: 1px;
  transition: background 0.2s ease, height 0.2s ease, transform 0.2s ease;
}

.split-handle:hover .split-handle-bar {
  background: var(--app-primary);
  height: 60px;
  transform: scaleY(1.1);
}

.save-hint {
  position: absolute;
  top: 16px;
  right: 16px;
  z-index: 50;
  padding: 8px 16px;
  border-radius: var(--app-radius);
  background: var(--app-text-primary);
  color: white;
  font-size: 13px;
  font-weight: 500;
  pointer-events: none;
  box-shadow: var(--app-shadow-lg);
  animation: slideIn 0.2s ease;
}

@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateY(-4px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.empty-right {
  padding: 48px 24px;
  color: var(--app-text-tertiary);
  text-align: center;
  font-size: 14px;
}
</style>
