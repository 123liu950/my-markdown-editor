<template>
  <el-container class="app-root">
    <el-aside class="left-aside" :class="{ collapsed: asideCollapsed }">
      <div class="aside-toggle">
        <el-button size="small" @click="toggleAside">
          {{ asideCollapsed ? '展开' : '收起' }}
        </el-button>
      </div>
      <div class="aside-content">
        <div class="theme-bar">
          <el-button size="small" @click="toggleTheme">{{ isDark ? '浅色' : '深色' }}</el-button>
        </div>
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

    <el-main class="right-main">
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
          <div class="desktop-split" ref="desktopSplitRef">
            <div class="editor-col" :style="{ width: `${editorWidth}px` }">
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
            <div class="split-handle" @mousedown="onDragStart"></div>
            <div
              class="preview-col"
              :style="{ background: isDark ? 'var(--el-bg-color-page)' : '#fff' }"
            >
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
    </el-main>
  </el-container>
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

let previewTimer = null

const activeNote = computed(() => notes.value.find((n) => n.id === activeNoteId.value) || null)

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
</script>

<style scoped>
.app-root {
  height: 100%;
}

.left-aside {
  width: 280px;
  border-right: 1px solid var(--el-border-color-lighter, #ebeef5);
  padding: 12px 0;
  background: var(--el-bg-color-page, #fff);
  display: flex;
  flex-direction: column;
  overflow: hidden;
  transition: width 0.2s ease;
}

.left-aside.collapsed {
  width: 56px;
  padding: 12px 0;
}

.aside-toggle {
  padding: 0 8px 12px;
  flex-shrink: 0;
}

.aside-content {
  height: 100%;
  flex: 1;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  transition: opacity 0.2s ease, transform 0.2s ease;
  opacity: 1;
  transform: translateX(0);
}

.left-aside.collapsed .aside-content {
  opacity: 0;
  transform: translateX(-10px);
  pointer-events: none;
}

.theme-bar {
  padding: 0 12px 12px;
}

.right-main {
  padding: 0;
  overflow: hidden;
  position: relative;
}

.loading-area {
  padding: 24px;
}

.right-content {
  height: 100%;
}

.mobile-tabs {
  height: 100%;
  display: flex;
  flex-direction: column;
}

.pane-body {
  height: calc(100% - 50px);
  overflow: auto;
  position: relative;
}

.desktop-split {
  height: 100%;
  display: flex;
}

.editor-col {
  flex: 0 0 auto;
  overflow: auto;
}

.preview-col {
  flex: 1 1 auto;
  overflow: hidden;
  padding: 0;
  position: relative;
}

.split-handle {
  width: 8px;
  cursor: col-resize;
  background: transparent;
}

.split-handle:hover {
  background: var(--el-fill-color-lighter, rgba(0, 0, 0, 0.04));
}

.save-hint {
  position: absolute;
  top: 12px;
  right: 12px;
  z-index: 50;
  padding: 8px 12px;
  border-radius: 8px;
  background: var(--el-bg-color-overlay, rgba(0, 0, 0, 0.75));
  color: var(--el-text-color-primary, #fff);
  font-size: 13px;
  pointer-events: none;
}

.empty-right {
  padding: 24px;
  color: var(--el-text-color-secondary, #909399);
}
</style>
