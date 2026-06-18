<script setup>
import { computed } from 'vue';
import { TOOL_STATUSES } from '../constants/toolOptions';
import { averageRating, favorableRate } from '../utils/ratings';
import ReviewForm from './ReviewForm.vue';

const props = defineProps({
  tool: {
    type: Object,
    default: null
  },
  isOwner: {
    type: Boolean,
    default: false
  }
});

const emit = defineEmits(['status-change', 'review', 'edit']);

const ownerAverage = computed(() => (props.tool ? averageRating(props.tool.ownerReviews) : 0));
const ownerGoodRate = computed(() => (props.tool ? favorableRate(props.tool.ownerReviews) : 0));

const formattedCreatedAt = computed(() => {
  if (!props.tool?.createdAt) return '';
  return new Date(props.tool.createdAt).toLocaleDateString('zh-CN', {
    year: 'numeric',
    month: 'long',
    day: 'numeric'
  });
});

const formattedEditTime = (isoString) => {
  const date = new Date(isoString);
  return date.toLocaleString('zh-CN', {
    year: 'numeric',
    month: '2-digit',
    day: '2-digit',
    hour: '2-digit',
    minute: '2-digit'
  });
};

const fieldLabels = {
  name: '工具名称',
  location: '存放位置',
  contact: '联系方式',
  availability: '可借用时段',
  photo: '工具照片',
  pricing: '押金或租金',
  condition: '新旧程度',
  ownerName: '联系人',
  status: '状态'
};

function formatValue(field, value) {
  if (field === 'photo') {
    return value ? '[已设置照片]' : '[无照片]';
  }
  return value || '（空）';
}

function submitReview(target, review) {
  emit('review', target, review);
}
</script>

<template>
  <aside class="panel detail-panel">
    <template v-if="tool">
      <div class="detail-photo">
        <img v-if="tool.photo" :src="tool.photo" :alt="tool.name" />
        <div v-else>{{ tool.name.slice(0, 2) }}</div>
      </div>

      <div class="detail-title">
        <div>
          <p>{{ tool.category }} · {{ tool.condition }}</p>
          <h2>{{ tool.name }}</h2>
        </div>
        <div class="detail-actions">
          <select :value="tool.status" :disabled="!isOwner" @change="emit('status-change', $event.target.value)">
            <option v-for="status in TOOL_STATUSES" :key="status" :value="status">{{ status }}</option>
          </select>
          <button v-if="isOwner" class="secondary-button" type="button" @click="emit('edit')">编辑</button>
        </div>
      </div>

      <dl class="detail-grid">
        <div>
          <dt>存放位置</dt>
          <dd>{{ tool.location }}</dd>
        </div>
        <div>
          <dt>费用</dt>
          <dd>{{ tool.pricing }}</dd>
        </div>
        <div>
          <dt>可借用时段</dt>
          <dd>{{ tool.availability }}</dd>
        </div>
        <div>
          <dt>联系人方式</dt>
          <dd>{{ tool.contact }}</dd>
        </div>
      </dl>

      <div class="owner-summary">
        <div>
          <span>拥有者</span>
          <strong>{{ tool.ownerName }}</strong>
        </div>
        <div>
          <span>共享次数</span>
          <strong>{{ tool.shareCount }}</strong>
        </div>
        <div>
          <span>好评率</span>
          <strong>{{ ownerGoodRate || 0 }}%</strong>
        </div>
        <div>
          <span>均分</span>
          <strong>{{ ownerAverage || '暂无' }}</strong>
        </div>
      </div>

      <div class="reviews-block">
        <ReviewForm label="借用者评价工具拥有者" @submit="submitReview('owner', $event)" />
        <ReviewForm label="工具拥有者评价借用者" @submit="submitReview('borrower', $event)" />
      </div>

      <div class="reviews-list">
        <h3>工具评价</h3>
        <article v-for="review in tool.ownerReviews" :key="review.id">
          <span>{{ '★'.repeat(review.rating) }}</span>
          <p>{{ review.text }}</p>
          <small>{{ review.reviewer }} · {{ review.createdAt }}</small>
        </article>
        <p v-if="!tool.ownerReviews.length" class="muted">暂无工具评价</p>

        <h3>借用者评价</h3>
        <article v-for="review in tool.borrowerReviews" :key="review.id">
          <span>{{ '★'.repeat(review.rating) }}</span>
          <p>{{ review.text }}</p>
          <small>{{ review.reviewer }} · {{ review.createdAt }}</small>
        </article>
        <p v-if="!tool.borrowerReviews.length" class="muted">暂无借用者评价</p>
      </div>

      <div class="edit-history-section">
        <div class="inline-heading">
          <h3>编辑历史</h3>
          <small class="muted">首次发布：{{ formattedCreatedAt }}</small>
        </div>
        <div v-if="tool.editHistory && tool.editHistory.length" class="edit-history-list">
          <article v-for="record in tool.editHistory" :key="record.id" class="edit-record">
            <header>
              <strong>{{ formattedEditTime(record.editedAt) }}</strong>
              <span>修改了 {{ record.changes.length }} 项</span>
            </header>
            <ul>
              <li v-for="(change, idx) in record.changes" :key="idx">
                <span class="change-field">{{ fieldLabels[change.field] || change.field }}</span>
                <span class="change-old">{{ formatValue(change.field, change.oldValue) }}</span>
                <span class="change-arrow">→</span>
                <span class="change-new">{{ formatValue(change.field, change.newValue) }}</span>
              </li>
            </ul>
          </article>
        </div>
        <p v-else class="muted">暂无编辑记录</p>
      </div>
    </template>
    <div v-else class="empty-state">请选择一个工具查看详情</div>
  </aside>
</template>
