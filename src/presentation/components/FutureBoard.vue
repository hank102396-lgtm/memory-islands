<script setup>
import { ref } from 'vue'
import { ClipboardList, Send, Sparkles } from 'lucide-vue-next'

const props = defineProps({
  plans: { type: Array, default: () => [] },
  loading: { type: Boolean, default: false },
  saving: { type: Boolean, default: false },
  error: { type: String, default: '' },
})

const emit = defineEmits(['submit'])
const draft = ref('')

function submitPlan() {
  const content = draft.value.trim()
  if (!content || props.saving) return
  emit('submit', content)
  draft.value = ''
}

function formatDate(value) {
  if (!value) return ''
  return new Intl.DateTimeFormat('zh-TW', { month: 'numeric', day: 'numeric' }).format(new Date(value))
}
</script>

<template>
  <aside class="future-board" aria-labelledby="future-board-title">
    <div class="future-board-heading">
      <div class="future-board-title-wrap">
        <span class="future-board-icon"><ClipboardList :size="17" /></span>
        <div>
          <p class="future-board-kicker">OUR LITTLE PLANS</p>
          <h2 id="future-board-title">未來一起做什麼？</h2>
        </div>
      </div>
      <span class="future-board-count">{{ plans.length }} 件</span>
    </div>

    <form class="future-board-form" @submit.prevent="submitPlan">
      <input
        v-model="draft"
        type="text"
        maxlength="120"
        placeholder="寫下想和對方一起做的事…"
        aria-label="想一起做的事"
        :disabled="saving"
      />
      <button type="submit" aria-label="新增願望" :disabled="saving || !draft.trim()">
        <Send :size="15" />
      </button>
    </form>

    <p v-if="error" class="future-board-error">{{ error }}</p>

    <div v-if="loading" class="future-board-empty">正在打開我們的布告欄⋯</div>
    <div v-else-if="plans.length" class="future-plan-list">
      <article v-for="plan in plans" :key="plan.id" class="future-plan-card">
        <Sparkles :size="14" class="future-plan-sparkle" />
        <div class="future-plan-copy">
          <p>{{ plan.content }}</p>
          <time :datetime="new Date(plan.createdAt).toISOString()">{{ formatDate(plan.createdAt) }}</time>
        </div>
      </article>
    </div>
    <div v-else class="future-board-empty">還沒有寫下第一個約定，先留一句給未來的我們吧。</div>
  </aside>
</template>
