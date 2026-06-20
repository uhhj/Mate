<template>
  <view class="page">
    <view v-if="merchant">
      <view class="photo-hero">
        <view class="photo-placeholder">
          <text class="photo-title">{{ merchant.name.slice(0, 2) }}</text>
          <text class="photo-desc">商家封面照片位</text>
        </view>
      </view>

      <view class="detail-card">
        <view class="top-row">
          <view>
            <text class="merchant-name">{{ merchant.name }}</text>
            <text class="merchant-meta">{{ merchant.city }} · {{ merchant.district }} · {{ merchant.category }}</text>
          </view>
          <view class="rating-card">
            <text class="rating-text">★ {{ merchant.rating }}</text>
          </view>
        </view>

        <text class="merchant-title">{{ merchant.title }}</text>

        <view class="price-row">
          <text class="price">¥{{ merchant.price }}</text>
          <text class="unit">/{{ merchant.unit }}</text>
        </view>

        <view class="section">
          <text class="section-title">商家照片</text>
          <view class="photo-grid">
            <view class="small-photo" v-for="(photo, index) in merchant.photos" :key="index">
              <text class="small-photo-text">照片 {{ index + 1 }}</text>
            </view>
          </view>
          <text class="photo-tip">后续接入上传功能后，这里可以展示商家真实照片。</text>
        </view>

        <view class="section">
          <text class="section-title">商家介绍</text>
          <text class="section-desc">{{ merchant.description }}</text>
        </view>

        <view class="section">
          <text class="section-title">服务项目</text>
          <view class="tag-row">
            <view class="mini-tag" v-for="item in merchant.services" :key="item">
              <text class="mini-tag-text">{{ item }}</text>
            </view>
          </view>
        </view>

        <view class="section">
          <text class="section-title">支持场所</text>
          <view class="tag-row">
            <view class="place-tag" v-for="item in merchant.placeTypes" :key="item">
              <text class="place-tag-text">{{ item }}</text>
            </view>
          </view>
        </view>

        <view class="safety-card">
          <text class="safety-title">线下安全提示</text>
          <text class="safety-desc">
            当前服务范围暂定为贵阳市。平台仅支持公开场所活动陪同。禁止上门、酒店、私人住宅、车内等非公开空间服务。请在订单内沟通和确认服务。
          </text>
        </view>
      </view>

      <view class="bottom-bar">
        <view class="order-button" @tap="createOrder">
          <text class="order-button-text">预约商家</text>
        </view>
      </view>
    </view>

    <view v-else class="empty-card">
      <text class="empty-title">商家不存在</text>
      <text class="empty-desc">请返回首页重新选择商家。</text>
    </view>
  </view>
</template>

<script setup>
import { computed, ref } from 'vue'
import { onLoad } from '@dcloudio/uni-app'
import { getMerchantById } from '@/common/mock-merchants.js'

const merchantId = ref('')

const merchant = computed(() => {
  return getMerchantById(merchantId.value)
})

onLoad((query) => {
  merchantId.value = query && query.id ? query.id : ''
})

function createOrder() {
  uni.showToast({
    title: '预约下单功能下一步开发',
    icon: 'none'
  })
}
</script>

<style scoped>
.page {
  min-height: 100vh;
  padding-bottom: 160rpx;
  background: #f6f7f9;
  max-width: 480px;
  margin: 0 auto;
}

.photo-hero {
  height: 360rpx;
  background: #dff7ef;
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
  font-size: 58rpx;
  font-weight: 900;
}

.photo-desc {
  margin-top: 10rpx;
  color: #667085;
  font-size: 26rpx;
}

.detail-card {
  margin: -34rpx 24rpx 0;
  position: relative;
  z-index: 2;
  padding: 28rpx;
  border-radius: 30rpx;
  background: #ffffff;
  box-shadow: 0 12rpx 30rpx rgba(15, 23, 42, 0.08);
}

.top-row {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 20rpx;
}

.merchant-name {
  display: block;
  color: #111827;
  font-size: 38rpx;
  font-weight: 900;
  line-height: 1.25;
}

.merchant-meta {
  display: block;
  margin-top: 10rpx;
  color: #8a8f99;
  font-size: 24rpx;
}

.rating-card {
  flex-shrink: 0;
  padding: 10rpx 16rpx;
  border-radius: 999rpx;
  background: #fff7ed;
}

.rating-text {
  color: #f97316;
  font-size: 24rpx;
  font-weight: 900;
}

.merchant-title {
  display: block;
  margin-top: 26rpx;
  color: #1f2933;
  font-size: 32rpx;
  font-weight: 900;
  line-height: 1.4;
}

.price-row {
  margin-top: 24rpx;
  display: flex;
  align-items: flex-end;
}

.price {
  color: #ff6b35;
  font-size: 48rpx;
  font-weight: 900;
}

.unit {
  margin-left: 6rpx;
  margin-bottom: 8rpx;
  color: #ff6b35;
  font-size: 24rpx;
}

.section {
  margin-top: 34rpx;
}

.section-title {
  display: block;
  color: #111827;
  font-size: 30rpx;
  font-weight: 900;
}

.section-desc {
  display: block;
  margin-top: 14rpx;
  color: #667085;
  font-size: 25rpx;
  line-height: 1.7;
}

.photo-grid {
  margin-top: 18rpx;
  display: flex;
  gap: 14rpx;
}

.small-photo {
  flex: 1;
  height: 150rpx;
  border-radius: 18rpx;
  background: linear-gradient(135deg, #e7f9f2 0%, #e9f3ff 100%);
  display: flex;
  align-items: center;
  justify-content: center;
}

.small-photo-text {
  color: #12b886;
  font-size: 22rpx;
  font-weight: 800;
}

.photo-tip {
  display: block;
  margin-top: 14rpx;
  color: #98a2b3;
  font-size: 22rpx;
  line-height: 1.5;
}

.tag-row {
  display: flex;
  flex-wrap: wrap;
  gap: 12rpx;
  margin-top: 16rpx;
}

.mini-tag {
  padding: 8rpx 14rpx;
  border-radius: 999rpx;
  background: #f2f4f7;
}

.mini-tag-text {
  color: #667085;
  font-size: 22rpx;
}

.place-tag {
  padding: 8rpx 14rpx;
  border-radius: 999rpx;
  background: #e7f9f2;
}

.place-tag-text {
  color: #12b886;
  font-size: 22rpx;
  font-weight: 800;
}

.safety-card {
  margin-top: 34rpx;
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

.empty-card {
  margin: 24rpx;
  padding: 60rpx 24rpx;
  border-radius: 24rpx;
  background: #ffffff;
  text-align: center;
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

.bottom-bar {
  position: fixed;
  left: 0;
  right: 0;
  bottom: 0;
  padding: 20rpx 24rpx 34rpx;
  background: #ffffff;
  box-shadow: 0 -8rpx 24rpx rgba(15, 23, 42, 0.08);
}

.order-button {
  max-width: 480px;
  margin: 0 auto;
  height: 92rpx;
  border-radius: 999rpx;
  background: #12b886;
  display: flex;
  align-items: center;
  justify-content: center;
}

.order-button-text {
  color: #ffffff;
  font-size: 30rpx;
  font-weight: 900;
}
</style>
