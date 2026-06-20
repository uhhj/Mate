<template>
  <view class="page">
    <view class="hero">
      <view class="hero-main">
        <text class="brand">玩伴同行</text>
        <text class="subtitle">贵阳线下公开场所陪玩与活动搭子平台</text>
        <text class="hero-desc">覆盖南明区、云岩区、观山湖区、花溪区等贵阳本地活动场景。</text>
      </view>

      <view class="safe-badge">
        <text class="safe-badge-text">仅限公开场所</text>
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
        <text class="section-more" @tap="openList('all')">全部</text>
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
              <text class="merchant-meta">{{ item.city }} · {{ item.district }} · {{ item.orderCount }} 单</text>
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
        平台仅支持公开场所活动陪同。禁止上门、酒店、私人住宅、车内等非公开空间服务。
      </text>
    </view>
  </view>
</template>

<script setup>
import { mockMerchants } from '@/common/mock-merchants.js'

const merchants = mockMerchants

const categories = [
  '桌游搭子',
  '剧本杀搭子',
  'KTV搭子',
  '探店搭子',
  '展会搭子',
  '运动搭子'
]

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
</script>

<style scoped>
.page {
  min-height: 100vh;
  padding: 24rpx 24rpx 48rpx;
  background: #f6f7f9;
  max-width: 480px;
  margin: 0 auto;
}

.hero {
  position: relative;
  padding: 38rpx 30rpx;
  border-radius: 30rpx;
  background: linear-gradient(135deg, #12b886 0%, #22c1c3 100%);
  box-shadow: 0 12rpx 30rpx rgba(18, 184, 134, 0.22);
  overflow: hidden;
}

.hero-main {
  position: relative;
  z-index: 2;
}

.brand {
  display: block;
  color: #ffffff;
  font-size: 46rpx;
  font-weight: 900;
  line-height: 1.2;
}

.subtitle {
  display: block;
  margin-top: 14rpx;
  color: #ffffff;
  font-size: 26rpx;
  font-weight: 700;
  line-height: 1.45;
}

.hero-desc {
  display: block;
  margin-top: 12rpx;
  color: rgba(255, 255, 255, 0.88);
  font-size: 24rpx;
  line-height: 1.55;
}

.safe-badge {
  position: absolute;
  right: 24rpx;
  top: 24rpx;
  padding: 8rpx 16rpx;
  border-radius: 999rpx;
  background: rgba(255, 255, 255, 0.22);
}

.safe-badge-text {
  color: #ffffff;
  font-size: 22rpx;
  font-weight: 800;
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
