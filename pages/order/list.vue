<template>
  <view class="page">
    <view class="header-card">
      <text class="page-title">我的订单</text>
      <text class="page-desc">查看待预约、待确认、服务中和已完成订单。</text>
    </view>

    <view class="empty-card">
      <view class="empty-icon">
        <text class="empty-icon-text">单</text>
      </view>
      <text class="empty-title">暂无订单</text>
      <text class="empty-desc">预约商家后，你的订单会显示在这里。</text>
      <view class="empty-button" @tap="goHome">
        <text class="empty-button-text">去首页看看</text>
      </view>
    </view>
  </view>
</template>

<script setup>
function goHome() {
  uni.switchTab({
    url: '/pages/index/index'
  })
}
</script>

<style scoped>
.page {
  min-height: 100vh;
  padding: 24rpx;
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
  margin-top: 28rpx;
  padding: 70rpx 30rpx;
  border-radius: 28rpx;
  background: #ffffff;
  text-align: center;
  box-shadow: 0 10rpx 26rpx rgba(15, 23, 42, 0.07);
}

.empty-icon {
  width: 112rpx;
  height: 112rpx;
  margin: 0 auto 24rpx;
  border-radius: 999rpx;
  background: #e7f9f2;
  display: flex;
  align-items: center;
  justify-content: center;
}

.empty-icon-text {
  font-size: 48rpx;
  color: #12b886;
  font-weight: 900;
}

.empty-title {
  display: block;
  color: #111827;
  font-size: 34rpx;
  font-weight: 900;
}

.empty-desc {
  display: block;
  margin-top: 14rpx;
  color: #8a8f99;
  font-size: 24rpx;
  line-height: 1.6;
}

.empty-button {
  margin: 34rpx auto 0;
  width: 220rpx;
  height: 76rpx;
  border-radius: 999rpx;
  background: #12b886;
  display: flex;
  align-items: center;
  justify-content: center;
}

.empty-button-text {
  color: #ffffff;
  font-size: 26rpx;
  font-weight: 800;
}
</style>
