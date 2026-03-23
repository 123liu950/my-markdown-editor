<template>
  <div class="editor" @mouseenter="onEditorHover(true)" @mouseleave="onEditorHover(false)">
    <div class="editor-body">
      <el-input
        ref="inputRef"
        type="textarea"
        :rows="22"
        :modelValue="content"
        @update:modelValue="handleInput"
        @click="captureSelection"
        @keyup="captureSelection"
      />
    </div>
  </div>
</template>

<script setup>
import { nextTick, onBeforeUnmount, ref, watch, onMounted } from 'vue'

const props = defineProps({
  content: { type: String, default: '' },
  noteId: { type: [String, null], default: null },
  noteTitle: { type: String, default: '' },
  selection: { type: Object, default: () => ({ start: 0, end: 0 }) }
})

const emit = defineEmits(['update:content', 'request-save', 'insert-markdown', 'update:selection'])

const inputRef = ref(null)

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
  const sel = {
    start: ta.selectionStart ?? 0,
    end: ta.selectionEnd ?? 0
  }
  emit('update:selection', sel)
}

function onEditorHover(isHover) {
  const editor = document.querySelector('.editor')
  if (editor) {
    editor.classList.toggle('show-scrollbar', isHover)
  }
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

.editor-body {
  flex: 1;
  overflow: auto;
  padding: 0;
  scrollbar-width: none;
  -ms-overflow-style: none;
}

.editor-body::-webkit-scrollbar {
  width: 0;
  height: 0;
}

.editor.show-scrollbar .editor-body {
  scrollbar-width: thin;
  -ms-overflow-style: auto;
}

.editor.show-scrollbar .editor-body::-webkit-scrollbar {
  width: 8px;
  height: 8px;
}

.editor.show-scrollbar .editor-body::-webkit-scrollbar-track {
  background: transparent;
}

.editor.show-scrollbar .editor-body::-webkit-scrollbar-thumb {
  background: var(--app-border);
  border-radius: 4px;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.editor.show-scrollbar:hover .editor-body::-webkit-scrollbar-thumb {
  opacity: 1;
}

.editor-body :deep(.el-textarea) {
  height: 100%;
}

.editor-body :deep(.el-textarea__inner) {
  height: 100%;
  resize: none;
  border: none !important;
  padding: 24px;
  font-family: 'SF Mono', Monaco, Consolas, 'Liberation Mono', 'Courier New', monospace;
  font-size: 14px;
  line-height: 1.7;
  color: var(--app-text-primary);
  background: var(--app-bg-primary);
  caret-color: var(--app-primary);
  overflow: auto;
}

.editor-body :deep(.el-textarea__inner::-webkit-scrollbar) {
  width: 0;
  height: 0;
}

.editor.show-scrollbar .editor-body :deep(.el-textarea__inner::-webkit-scrollbar) {
  width: 8px;
  height: 8px;
}

.editor.show-scrollbar .editor-body :deep(.el-textarea__inner::-webkit-scrollbar-thumb) {
  background: var(--app-border);
  border-radius: 4px;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.editor.show-scrollbar:hover .editor-body :deep(.el-textarea__inner::-webkit-scrollbar-thumb) {
  opacity: 1;
}

.editor-body :deep(.el-textarea__inner:focus) {
  outline: none;
}

.editor-body :deep(.el-textarea__inner::placeholder) {
  color: var(--app-text-tertiary);
}
</style>
