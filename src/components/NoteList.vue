<template>
  <div class="note-list">
    <div class="header">
      <el-button type="primary" size="small" @click="$emit('create')">新建笔记</el-button>
      <el-input
        v-model="searchText"
        class="search"
        size="small"
        placeholder="搜索笔记"
        clearable
      />
    </div>

    <div v-if="!notes.length" class="empty">暂无笔记，点击新建开始创作</div>
    <div v-else-if="!filteredNotes.length" class="empty">没有匹配的笔记</div>

    <div v-else class="items">
      <div
        v-for="n in filteredNotes"
        :key="n.id"
        class="item"
        :class="{ active: n.id === activeNoteId }"
      >
        <div class="row">
          <el-input
            v-if="editingId === n.id"
            ref="titleInputRef"
            v-model="draftTitle"
            class="title-input"
            size="small"
            @keyup.enter="commitEdit(n.id)"
            @keyup.esc="cancelEdit"
            @blur="commitEdit(n.id)"
          />
          <span
            v-else
            class="title-text"
            @click="$emit('select', n.id)"
            @dblclick="startEdit(n)"
          >
            {{ n.title }}
          </span>
          <el-button type="danger" size="small" class="delete-btn" @click="handleDelete(n.id)">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M3 6h18M8 6V4a2 2 0 012-2h4a2 2 0 012 2v2m3 0v14a2 2 0 01-2 2H7a2 2 0 01-2-2V6h14z"/>
            </svg>
          </el-button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed, nextTick, ref } from 'vue'
import { ElMessageBox } from 'element-plus'

const props = defineProps({
  notes: { type: Array, default: () => [] },
  activeNoteId: { type: [String, null], default: null }
})

const emit = defineEmits(['create', 'select', 'delete', 'rename'])

const searchText = ref('')
const editingId = ref(null)
const draftTitle = ref('')
const titleInputRef = ref(null)

const filteredNotes = computed(() => {
  const normalize = (s) => String(s || '').toLowerCase().replace(/\s+/g, '')
  const q = normalize(searchText.value)
  if (!q) return props.notes
  return props.notes.filter((n) => {
    const title = normalize(n?.title)
    const content = normalize(n?.content)
    return title.includes(q) || content.includes(q)
  })
})

function handleDelete(id) {
  ElMessageBox.confirm('确认删除该笔记？此操作不可恢复。', '删除确认', {
    type: 'warning'
  })
    .then(() => {
      emit('delete', id)
    })
    .catch(() => {})
}

function getDefaultTitle() {
  const d = new Date()
  const y = d.getFullYear()
  const m = String(d.getMonth() + 1).padStart(2, '0')
  const day = String(d.getDate()).padStart(2, '0')
  return `未命名笔记 ${y}-${m}-${day}`
}

function startEdit(note) {
  if (!note) return
  editingId.value = note.id
  draftTitle.value = String(note.title || '')
  nextTick(() => {
    titleInputRef.value?.focus?.()
  })
}

function cancelEdit() {
  editingId.value = null
  draftTitle.value = ''
}

function commitEdit(id) {
  if (editingId.value !== id) return
  const next = String(draftTitle.value || '').trim()
  const finalTitle = next || getDefaultTitle()
  editingId.value = null
  draftTitle.value = ''
  emit('rename', { id, title: finalTitle })
}
</script>

<style scoped>
.note-list {
  height: 100%;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.header {
  padding: 12px;
  border-bottom: 1px solid var(--app-border-light);
  display: flex;
  flex-direction: column;
  gap: 10px;
  flex-shrink: 0;
}

.header :deep(.el-button) {
  width: 100%;
  background: var(--app-primary) !important;
  border-color: var(--app-primary) !important;
  color: white !important;
  font-weight: 500;
  padding: 8px 12px;
  border-radius: var(--app-radius);
  transition: var(--app-transition);
}

.header :deep(.el-button:hover) {
  background: var(--app-primary-dark) !important;
  border-color: var(--app-primary-dark) !important;
  transform: translateY(-1px);
  box-shadow: var(--app-shadow);
}

.search {
  width: 100%;
}

.search :deep(.el-input__wrapper) {
  background: var(--app-bg-secondary);
  border: 1px solid transparent;
  border-radius: var(--app-radius);
  box-shadow: none;
  transition: var(--app-transition);
}

.search :deep(.el-input__wrapper:hover) {
  border-color: var(--app-border);
}

.search :deep(.el-input__wrapper.is-focus) {
  border-color: var(--app-primary);
  box-shadow: 0 0 0 3px rgba(79, 70, 229, 0.1);
}

.search :deep(.el-input__inner) {
  color: var(--app-text-primary);
}

.search :deep(.el-input__inner::placeholder) {
  color: var(--app-text-tertiary);
}

.empty {
  padding: 24px 12px;
  color: var(--app-text-tertiary);
  text-align: center;
  font-size: 13px;
}

.items {
  flex: 1;
  overflow: auto;
  padding: 8px;
}

.item {
  padding: 10px 12px;
  margin-bottom: 2px;
  border-radius: var(--app-radius);
  transition: var(--app-transition);
  cursor: pointer;
}

.item:hover {
  background: var(--app-bg-secondary);
}

.item.active {
  background: rgba(79, 70, 229, 0.08);
}

.item.active .title-text {
  color: var(--app-primary) !important;
  font-weight: 600;
}

.row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
}

.title-text {
  flex: 1;
  max-width: 100%;
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
  color: var(--app-text-primary);
  font-weight: 500;
  font-size: 14px;
  line-height: 1.4;
  transition: var(--app-transition);
}

.item:hover .title-text {
  color: var(--app-text-primary);
}

.delete-btn {
  opacity: 0;
  transition: var(--app-transition);
  background: transparent !important;
  border: none !important;
  padding: 4px 6px !important;
  border-radius: 4px !important;
}

.delete-btn:hover {
  background: rgba(239, 68, 68, 0.1) !important;
}

.delete-btn svg {
  color: var(--app-text-tertiary);
  transition: var(--app-transition);
}

.delete-btn:hover svg {
  color: #ef4444;
}

.item:hover .delete-btn {
  opacity: 1;
}

.title-input {
  flex: 1;
  max-width: 180px;
}

.title-input :deep(.el-input__wrapper) {
  background: white;
  border: 1px solid var(--app-primary);
  box-shadow: 0 0 0 3px rgba(79, 70, 229, 0.1);
}

.title-input :deep(.el-input__inner) {
  color: var(--app-text-primary);
}
</style>

