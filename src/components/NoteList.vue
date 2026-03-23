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
          <el-button
            v-else
            text
            class="title"
            @click="$emit('select', n.id)"
            @dblclick="startEdit(n)"
          >
            {{ n.title }}
          </el-button>
          <el-button link type="danger" size="small" @click="handleDelete(n.id)">删除</el-button>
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
  height: auto;
  flex: 1;
  display: flex;
  flex-direction: column;
}

.header {
  padding: 0 12px 12px;
  border-bottom: 1px solid var(--el-border-color-lighter, #ebeef5);
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.search {
  width: 100%;
}

.empty {
  padding: 16px 12px;
  color: var(--el-text-color-secondary, #909399);
}

.items {
  flex: 1;
  overflow: auto;
}

.item {
  padding: 8px 12px;
}

.item.active {
  background: var(--el-fill-color-lighter, #f5f7fa);
}

.row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
}

.title {
  max-width: 190px;
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}

.title-input {
  width: 190px;
}
</style>

