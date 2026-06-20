<template>
  <view class="page">
    <view class="header-card">
      <text class="page-title">{{ pageTitle }}</text>
      <text class="page-desc">当前仅展示贵阳本地公开场所陪玩商家。</text>
    </view>

    <view v-if="filteredMerchants.length === 0" class="empty-card">
      <text class="empty-title">暂无商家</text>
      <text class="empty-desc">当前分类暂时没有可展示的陪玩商家。</text>
    </view>

    <view
      v-for="item in filteredMerchants"
      :key="item.id"
      class="merchant-card"
      @tap="openDetail(item.id)"
    >
      <view class="photo">
        <view class="photo-placeholder">
          <text class="photo-title">{{ item.name.slice(0, 2) }}</text>
          <text class="photo-desc">商家照片位</text>
        </view>
      </view>

      <view class="content">
        <view class="top-row">
          <view>
            <text class="merchant-name">{{ item.name }}</text>
            <text class="merchant-meta">{{ item.city }} · {{ item.district }} · {{ item.category }}</text>
          </view>
          <text class="rating">★ {{ item.rating }}</text>
        </view>

        <text class="merchant-title">{{ item.title }}</text>
        <text class="merchant-desc">{{ item.description }}</text>

        <view class="tag-row">
          <view class="mini-tag" v-for="tag in item.tags" :key="tag">
            <text class="mini-tag-text">{{ tag }}</text>
          </view>
        </view>

        <view class="footer">
          <text class="price">¥{{ item.price }}<text class="price-unit">/{{ item.unit }}</text></text>
          <view class="button" @tap.stop="openDetail(item.id)">
            <text class="button-text">查看商家</text>
          </view>
        </view>
      </view>
    </view>
  </view>
</template>

<script setup>
import { computed, ref } from 'vue'
import { onLoad } from '@dcloudio/uni-app'
import { mockMerchants } from '@/common/mock-merchants.js'

const currentCategory = ref('all')

const pageTitle = computed(() => {
  if (currentCategory.value === 'all') return '全部陪玩商家'
  return currentCategory.value
})

const filteredMerchants = computed(() => {
  if (currentCategory.value === 'all') return mockMerchants
  return mockMerchants.filter(item => item.category === currentCategory.value)
})

onLoad((query) => {
  currentCategory.value = query && query.category ? decodeURIComponent(query.category) : 'all'
  uni.setNavigationBarTitle({
    title: pageTitle.value
  })
})

function openDetail(id) {
  uni.navigateTo({
    url: `/pages/service/detail?id=${id}`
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

.header-card {
  padding: 30rpx;
  border-radius: 26rpx;
  background: linear-gradient(135deg, #12b886 0%, #22c1c3 100%);
  box-shadow: 0 12rpx 30rpx rgba(18, 184, 134, 0.2);
}

.page-title {
  display: block;
  color: #ffffff;
  font-size: 40rpx;
  font-weight: 900;
}

.page-desc {
  display: block;
  margin-top: 12rpx;
  color: rgba(255, 255, 255, 0.9);
  font-size: 24rpx;
  line-height: 1.5;
}

.empty-card {
  margin-top: 24rpx;
  padding: 60rpx 24rpx;
  border-radius: 24rpx;
  background: #ffffff;
  text-align: center;
  box-shadow: 0 10rpx 26rpx rgba(15, 23, 42, 0.06);
}

.empty-title {
  display: block;
  color: #111827;
  font-size: 30rpx;
  font-weight: 900;
}

.empty-desc {
  display: block;
  margin-top: 12rpx;
  color: #8a8f99;
  font-size: 24rpx;
}

.merchant-card {
  margin-top: 24rpx;
  border-radius: 28rpx;
  background: #ffffff;
  overflow: hidden;
  box-shadow: 0 12rpx 30rpx rgba(15, 23, 42, 0.08);
}

.photo {
  height: 240rpx;
  background: #e7f9f2;
}

.photo-placeholder {
  height: 100%;
  background: linear-gradient(135deg, #dff7ef 0%, #e9f3ff 100%);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.photo-title {
  color: #12b886;
  font-size: 46rpx;
  font-weight: 900;
}

.photo-desc {
  margin-top: 8rpx;
  color: #667085;
  font-size: 24rpx;
}

.content {
  padding: 24rpx;
}

.top-row {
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
  color: #f97316;
  font-size: 24rpx;
  font-weight: 900;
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

.footer {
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

.button {
  padding: 16rpx 30rpx;
  border-radius: 999rpx;
  background: #12b886;
}

.button-text {
  color: #ffffff;
  font-size: 24rpx;
  font-weight: 900;
}
</style>
