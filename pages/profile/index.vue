<template>
  <view class="page">
    <view class="profile-card">
      <view class="avatar">
        <text class="avatar-text">未</text>
      </view>

      <view class="user-info">
        <text class="nickname">未登录</text>
        <text class="user-desc">登录后可预约商家、申请商家入驻并查看订单。</text>
      </view>
    </view>

    <view class="button-card">
      <view class="main-button" @tap="nextStep('登录功能下一步开发')">
        <text class="main-button-text">登录 / 注册</text>
      </view>

      <view class="outline-button" @tap="nextStep('商家入驻下一步开发')">
        <text class="outline-button-text">申请商家入驻</text>
      </view>
    </view>

    <view class="menu-card">
      <view class="menu-item" @tap="nextStep('用户协议页面下一步开发')">
        <text class="menu-title">用户协议</text>
        <text class="menu-arrow">›</text>
      </view>

      <view class="menu-item" @tap="nextStep('隐私政策页面下一步开发')">
        <text class="menu-title">隐私政策</text>
        <text class="menu-arrow">›</text>
      </view>

      <view class="menu-item last" @tap="nextStep('线下安全须知页面下一步开发')">
        <text class="menu-title">线下安全须知</text>
        <text class="menu-arrow">›</text>
      </view>
    </view>

    <view class="safety-card">
      <text class="safety-title">平台安全边界</text>
      <text class="safety-desc">
        线下服务仅支持公开场所活动陪同，禁止上门、酒店、私人住宅、车内等非公开空间服务。
      </text>
    </view>
  </view>
</template>

<script setup>
function nextStep(title) {
  uni.showToast({
    title,
    icon: 'none'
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

.profile-card {
  padding: 30rpx;
  border-radius: 28rpx;
  background: linear-gradient(135deg, #12b886 0%, #22c1c3 100%);
  display: flex;
  align-items: center;
  box-shadow: 0 12rpx 30rpx rgba(18, 184, 134, 0.2);
}

.avatar {
  width: 112rpx;
  height: 112rpx;
  border-radius: 999rpx;
  background: rgba(255, 255, 255, 0.25);
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.avatar-text {
  color: #ffffff;
  font-size: 40rpx;
  font-weight: 900;
}

.user-info {
  margin-left: 24rpx;
  flex: 1;
}

.nickname {
  display: block;
  color: #ffffff;
  font-size: 36rpx;
  font-weight: 900;
}

.user-desc {
  display: block;
  margin-top: 10rpx;
  color: rgba(255, 255, 255, 0.9);
  font-size: 24rpx;
  line-height: 1.5;
}

.button-card {
  margin-top: 26rpx;
  padding: 24rpx;
  border-radius: 26rpx;
  background: #ffffff;
  box-shadow: 0 10rpx 26rpx rgba(15, 23, 42, 0.07);
}

.main-button {
  height: 86rpx;
  border-radius: 999rpx;
  background: #12b886;
  display: flex;
  align-items: center;
  justify-content: center;
}

.main-button-text {
  color: #ffffff;
  font-size: 28rpx;
  font-weight: 900;
}

.outline-button {
  margin-top: 18rpx;
  height: 86rpx;
  border-radius: 999rpx;
  border: 2rpx solid #12b886;
  display: flex;
  align-items: center;
  justify-content: center;
}

.outline-button-text {
  color: #12b886;
  font-size: 28rpx;
  font-weight: 900;
}

.menu-card {
  margin-top: 26rpx;
  border-radius: 26rpx;
  background: #ffffff;
  overflow: hidden;
  box-shadow: 0 10rpx 26rpx rgba(15, 23, 42, 0.07);
}

.menu-item {
  min-height: 96rpx;
  padding: 0 26rpx;
  border-bottom: 1rpx solid #eef0f3;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.menu-item.last {
  border-bottom: none;
}

.menu-title {
  color: #1f2933;
  font-size: 28rpx;
  font-weight: 700;
}

.menu-arrow {
  color: #98a2b3;
  font-size: 40rpx;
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
