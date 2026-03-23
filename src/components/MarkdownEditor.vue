<template>
  <div class="editor">
    <div class="toolbar">
      <el-button size="small" @click="triggerImage">插入图片</el-button>
      <el-button size="small" @click="exportPdf">导出 PDF</el-button>
      <input
        ref="fileInputRef"
        type="file"
        accept="image/*"
        class="file-input"
        @change="handleFileChange"
      />
    </div>

    <div class="editor-body">
      <el-input
        ref="inputRef"
        type="textarea"
        :rows="22"
        :modelValue="content"
        @update:modelValue="handleInput"
      />
    </div>
  </div>
</template>

<script setup>
import { nextTick, onBeforeUnmount, ref, watch } from 'vue'
import { ElMessage } from 'element-plus'
import { renderMarkdown } from '../lib/markdown'

const props = defineProps({
  content: { type: String, default: '' },
  noteId: { type: [String, null], default: null },
  noteTitle: { type: String, default: '' }
})

const emit = defineEmits(['update:content', 'request-save'])

const inputRef = ref(null)
const fileInputRef = ref(null)
const selection = ref({ start: 0, end: 0 })

let debounceTimer = null
let periodicTimer = null
const dirty = ref(false)

function clearTimers() {
  if (debounceTimer) clearTimeout(debounceTimer)
  debounceTimer = null
  if (periodicTimer) clearInterval(periodicTimer)
  periodicTimer = null
}

function request(reason) {
  if (!props.noteId) return
  emit('request-save', { noteId: props.noteId, reason })
}

function scheduleDebounce() {
  if (debounceTimer) clearTimeout(debounceTimer)
  debounceTimer = setTimeout(() => {
    dirty.value = false
    clearTimers()
    request('debounced')
  }, 1000)
}

function startPeriodicIfNeeded() {
  if (periodicTimer) return
  periodicTimer = setInterval(() => {
    if (!dirty.value) return
    request('periodic')
  }, 3000)
}

function handleInput(v) {
  emit('update:content', v)
  dirty.value = true
  startPeriodicIfNeeded()
  scheduleDebounce()
}

function getTextareaEl() {
  const root = inputRef.value?.$el
  if (!root) return null
  return root.querySelector('textarea')
}

function captureSelection() {
  const ta = getTextareaEl()
  if (!ta) return
  selection.value = {
    start: ta.selectionStart ?? 0,
    end: ta.selectionEnd ?? 0
  }
}

function insertMarkdown(markdown) {
  const text = String(props.content || '')
  const start = selection.value.start
  const end = selection.value.end
  const before = text.slice(0, start)
  const after = text.slice(end)
  const next = `${before}${markdown}${after}`
  handleInput(next)

  nextTick(() => {
    const ta = getTextareaEl()
    if (!ta) return
    const pos = start + markdown.length
    ta.focus()
    ta.setSelectionRange(pos, pos)
  })
}

function triggerImage() {
  if (!props.noteId) return
  captureSelection()
  fileInputRef.value?.click()
}

function handleFileChange(e) {
  const file = e.target.files?.[0]
  if (!file) return
  const reader = new FileReader()
  reader.onload = () => {
    const base64 = String(reader.result || '')
    if (!base64) return
    const insert = `![image](${base64})`
    insertMarkdown(insert)
  }
  reader.readAsDataURL(file)
  e.target.value = ''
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
  const noteTitle = props.noteTitle || 'Markdown 笔记'
  const result = renderMarkdown(props.content)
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

watch(
  () => props.noteId,
  () => {
    dirty.value = false
    clearTimers()
  }
)

onBeforeUnmount(() => {
  dirty.value = false
  clearTimers()
})
</script>

<style scoped>
.editor {
  height: 100%;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.toolbar {
  flex-shrink: 0;
  padding: 8px 12px;
  border-bottom: 1px solid var(--el-border-color-lighter, #ebeef5);
  background: var(--el-bg-color-page, #fff);
  display: flex;
  gap: 8px;
  align-items: center;
}

.file-input {
  display: none;
}

.editor-body {
  flex: 1;
  overflow: hidden;
}

.editor-body :deep(.el-textarea) {
  height: 100%;
}

.editor-body :deep(.el-textarea__inner) {
  height: 100%;
  resize: none;
}
</style>

