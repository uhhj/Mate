<template>
  <view class="page">
    <view class="notice-box" :class="currentNotice.theme">
      <view class="notice-left">
          <view class="notice-badge">
            <text class="notice-badge-text">{{ currentNotice.badge }}</text>
          </view>

          <text class="notice-title">{{ currentNotice.title }}</text>
          <text class="notice-desc">{{ currentNotice.desc }}</text>

          <view class="notice-dots">
            <view
              class="notice-dot"
              v-for="(item, index) in notices"
              :key="item.id"
              :class="{ active: noticeIndex === index }"
            />
          </view>
      </view>

      <view class="notice-arrow" @tap.stop="nextNotice">
        <text class="notice-arrow-text">›</text>
      </view>
    </view>

    <view class="section">
      <view class="section-title-row">
        <text class="section-title">热门分类</text>
      </view>

      <view class="category-grid">
        <view
          class="category-item"
          v-for="item in categories"
          :key="item"
          @tap="openList(item)"
        >
          <text class="category-text">{{ item }}</text>
        </view>
      </view>
    </view>

    <view class="section">
      <view class="section-title-row">
        <text class="section-title">贵阳陪玩商家推荐</text>
        <text class="section-more" @tap="goTalent">全部</text>
      </view>

      <view
        class="merchant-card"
        v-for="item in merchants"
        :key="item.id"
        @tap="openDetail(item.id)"
      >
        <view class="cover">
          <view class="cover-placeholder">
            <text class="cover-title">{{ item.name.slice(0, 2) }}</text>
            <text class="cover-subtitle">商家照片位</text>
          </view>

          <view class="category-badge">
            <text class="category-badge-text">{{ item.category }}</text>
          </view>
        </view>

        <view class="merchant-body">
          <view class="merchant-top">
            <view>
              <text class="merchant-name">{{ item.name }}</text>
              <text class="merchant-meta">贵阳 · {{ item.district }} · {{ item.orderCount }} 单</text>
            </view>

            <view class="rating">
              <text class="rating-text">★ {{ item.rating }}</text>
            </view>
          </view>

          <text class="merchant-title">{{ item.title }}</text>
          <text class="merchant-desc">{{ item.description }}</text>

          <view class="tag-row">
            <view class="mini-tag" v-for="tag in item.tags" :key="tag">
              <text class="mini-tag-text">{{ tag }}</text>
            </view>
          </view>

          <view class="merchant-footer">
            <text class="price">¥{{ item.price }}<text class="price-unit">/{{ item.unit }}</text></text>
            <view class="detail-button" @tap.stop="openDetail(item.id)">
              <text class="detail-button-text">查看商家</text>
            </view>
          </view>
        </view>
      </view>
    </view>

    <view class="safety-card">
      <text class="safety-title">线下安全边界</text>
      <text class="safety-desc">
        平台仅支持公开场所活动陪同，禁止上门、酒店、私人住宅、车内等非公开空间服务。
      </text>
    </view>
  </view>
</template>

<script setup>
import { computed, ref } from 'vue'
import { mockMerchants } from '@/common/mock-merchants.js'

const merchants = mockMerchants

const noticeIndex = ref(0)

const notices = [
  {
    id: 'safe',
    badge: '平台安全公约',
    title: '拒绝黄赌毒',
    desc: '平台仅支持贵阳公开场所活动陪同，严禁低俗、违法、私下交易等内容。',
    theme: 'notice-safe'
  },
  {
    id: 'hire',
    badge: '商家招募中',
    title: '贵阳达人入驻',
    desc: '桌游、剧本杀、探店、展会、运动等公开场所活动达人均可申请入驻。',
    theme: 'notice-hire'
  },
  {
    id: 'info',
    badge: '平台说明',
    title: '玩伴同行',
    desc: '贵阳线下公开场所陪玩与活动搭子平台，先展示商家与达人，后续接入预约下单。',
    theme: 'notice-info'
  }
]

const currentNotice = computed(() => {
  return notices[noticeIndex.value]
})

const categories = [
  '桌游搭子',
  '剧本杀搭子',
  'KTV搭子',
  '探店搭子',
  '展会搭子',
  '运动搭子'
]

function nextNotice() {
  noticeIndex.value = (noticeIndex.value + 1) % notices.length
}

function openList(category) {
  uni.navigateTo({
    url: `/pages/service/list?category=${encodeURIComponent(category)}`
  })
}

function openDetail(id) {
  uni.navigateTo({
    url: `/pages/service/detail?id=${id}`
  })
}

function goTalent() {
  uni.switchTab({
    url: '/pages/talent/index'
  })
}
</script>

<style scoped>
.page {
  min-height: 100vh;
  padding: 24rpx 24rpx 48rpx;
  background: #f6f7f9;
  max-width: 480px;
  margin: 0 auto;
}

.notice-box {
  position: relative;
  min-height: 250rpx;
  padding: 34rpx 96rpx 30rpx 30rpx;
  border-radius: 30rpx;
  overflow: hidden;
  box-shadow: 0 12rpx 30rpx rgba(18, 184, 134, 0.24);
  display: flex;
  align-items: center;
}

.notice-safe {
  background: linear-gradient(135deg, #12b886 0%, #22c1c3 100%);
}

.notice-hire {
  background: linear-gradient(135deg, #0ea5e9 0%, #12b886 100%);
}

.notice-info {
  background: linear-gradient(135deg, #10b981 0%, #6366f1 100%);
}

.notice-left {
  width: 100%;
}

.notice-badge {
  align-self: flex-start;
  display: inline-flex;
  padding: 8rpx 16rpx;
  border-radius: 999rpx;
  background: rgba(255, 255, 255, 0.22);
}

.notice-badge-text {
  color: #ffffff;
  font-size: 22rpx;
  font-weight: 800;
}

.notice-title {
  display: block;
  margin-top: 18rpx;
  color: #ffffff;
  font-size: 46rpx;
  font-weight: 900;
  line-height: 1.2;
}

.notice-desc {
  display: block;
  margin-top: 12rpx;
  color: rgba(255, 255, 255, 0.94);
  font-size: 24rpx;
  line-height: 1.55;
}

.notice-arrow {
  position: absolute;
  right: 24rpx;
  top: 50%;
  transform: translateY(-50%);
  width: 64rpx;
  height: 64rpx;
  border-radius: 999rpx;
  background: rgba(255, 255, 255, 0.24);
  display: flex;
  align-items: center;
  justify-content: center;
}

.notice-arrow-text {
  color: #ffffff;
  font-size: 58rpx;
  font-weight: 700;
  line-height: 1;
  transform: translateY(-3rpx);
}

.notice-dots {
  display: flex;
  gap: 10rpx;
  margin-top: 24rpx;
}

.notice-dot {
  width: 12rpx;
  height: 12rpx;
  border-radius: 999rpx;
  background: rgba(255, 255, 255, 0.45);
}

.notice-dot.active {
  width: 32rpx;
  background: #ffffff;
}

.section {
  margin-top: 34rpx;
}

.section-title-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 18rpx;
}

.section-title {
  color: #1f2933;
  font-size: 32rpx;
  font-weight: 900;
}

.section-more {
  color: #12b886;
  font-size: 24rpx;
  font-weight: 800;
}

.category-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 16rpx;
}

.category-item {
  width: calc((100% - 32rpx) / 3);
  height: 76rpx;
  border-radius: 18rpx;
  background: #ffffff;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 8rpx 22rpx rgba(15, 23, 42, 0.05);
}

.category-text {
  color: #344054;
  font-size: 24rpx;
  font-weight: 700;
}

.merchant-card {
  margin-bottom: 24rpx;
  border-radius: 28rpx;
  background: #ffffff;
  overflow: hidden;
  box-shadow: 0 12rpx 30rpx rgba(15, 23, 42, 0.08);
}

.cover {
  position: relative;
  height: 260rpx;
  background: #dff7ef;
}

.cover-placeholder {
  height: 100%;
  background: linear-gradient(135deg, #dff7ef 0%, #e9f3ff 100%);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.cover-title {
  color: #12b886;
  font-size: 48rpx;
  font-weight: 900;
}

.cover-subtitle {
  margin-top: 8rpx;
  color: #667085;
  font-size: 24rpx;
}

.category-badge {
  position: absolute;
  left: 20rpx;
  bottom: 20rpx;
  padding: 8rpx 16rpx;
  border-radius: 999rpx;
  background: rgba(17, 24, 39, 0.72);
}

.category-badge-text {
  color: #ffffff;
  font-size: 22rpx;
  font-weight: 800;
}

.merchant-body {
  padding: 24rpx;
}

.merchant-top {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
}

.merchant-name {
  display: block;
  color: #111827;
  font-size: 30rpx;
  font-weight: 900;
}

.merchant-meta {
  display: block;
  margin-top: 8rpx;
  color: #8a8f99;
  font-size: 22rpx;
}

.rating {
  padding: 8rpx 14rpx;
  border-radius: 999rpx;
  background: #fff7ed;
}

.rating-text {
  color: #f97316;
  font-size: 22rpx;
  font-weight: 800;
}

.merchant-title {
  display: block;
  margin-top: 20rpx;
  color: #1f2933;
  font-size: 30rpx;
  font-weight: 900;
  line-height: 1.35;
}

.merchant-desc {
  display: block;
  margin-top: 10rpx;
  color: #667085;
  font-size: 24rpx;
  line-height: 1.6;
}

.tag-row {
  display: flex;
  flex-wrap: wrap;
  gap: 10rpx;
  margin-top: 16rpx;
}

.mini-tag {
  padding: 6rpx 12rpx;
  border-radius: 999rpx;
  background: #f2f4f7;
}

.mini-tag-text {
  color: #667085;
  font-size: 22rpx;
}

.merchant-footer {
  margin-top: 22rpx;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.price {
  color: #ff6b35;
  font-size: 34rpx;
  font-weight: 900;
}

.price-unit {
  color: #ff6b35;
  font-size: 22rpx;
  font-weight: 600;
}

.detail-button {
  padding: 16rpx 30rpx;
  border-radius: 999rpx;
  background: #12b886;
}

.detail-button-text {
  color: #ffffff;
  font-size: 24rpx;
  font-weight: 900;
}

.safety-card {
  margin-top: 26rpx;
  padding: 24rpx;
  border-radius: 22rpx;
  background: #fff7ed;
  border: 1rpx solid #fed7aa;
}

.safety-title {
  display: block;
  color: #c2410c;
  font-size: 28rpx;
  font-weight: 900;
}

.safety-desc {
  display: block;
  margin-top: 12rpx;
  color: #9a3412;
  font-size: 24rpx;
  line-height: 1.6;
}
</style>
