<template>
  <view class="page">
    <view class="header-card">
      <text class="page-title">发布动态</text>
      <text class="page-desc">分享贵阳本地公开场所活动动态。</text>
    </view>

    <view class="form-card">
      <text class="label">发布身份</text>

      <view class="identity-row">
        <view
          class="identity-button"
          :class="{ active: authorType === 'user' }"
          @tap="authorType = 'user'"
        >
          <text class="identity-text">普通用户</text>
        </view>

        <view
          class="identity-button"
          :class="{ active: authorType === 'merchant' }"
          @tap="authorType = 'merchant'"
        >
          <text class="identity-text">商家</text>
        </view>
      </view>

      <view v-if="authorType === 'merchant'" class="select-card">
        <text class="label">选择商家</text>
        <picker :range="merchantNames" :value="merchantIndex" @change="onMerchantChange">
          <view class="picker-box">
            <text class="picker-text">{{ selectedMerchant.name }}</text>
            <text class="picker-arrow">›</text>
          </view>
        </picker>
      </view>

      <text class="label">动态文案</text>
      <textarea
        class="textarea"
        v-model="content"
        placeholder="分享贵阳本地公开场所活动动态..."
      />

      <view class="submit-button" @tap="submit">
        <text class="submit-text">发布动态</text>
      </view>
    </view>
  </view>
</template>

<script setup>
import { computed, ref } from 'vue'
import { mockMerchants } from '@/common/mock-merchants.js'

const content = ref('')
const authorType = ref('user')
const merchantIndex = ref(0)

const merchantNames = computed(() => mockMerchants.map(item => item.name))
const selectedMerchant = computed(() => mockMerchants[merchantIndex.value])

function onMerchantChange(e) {
  merchantIndex.value = Number(e.detail.value)
}

function submit() {
  const text = content.value.trim()

  if (!text) {
    uni.showToast({
      title: '请输入动态文案',
      icon: 'none'
    })
    return
  }

  const sensitiveWords = ['上门', '酒店', '宾馆', '私人住宅', '车内', '约会', '陪聊', '暧昧', '陪睡', '裸聊', '私下交易', '加微信', '微信号', 'QQ']

  if (sensitiveWords.some(word => text.includes(word))) {
    uni.showToast({
      title: '内容包含平台禁止信息',
      icon: 'none'
    })
    return
  }

  let post

  if (authorType.value === 'merchant') {
    const merchant = selectedMerchant.value
    post = {
      id: `local_post_${Date.now()}`,
      authorType: 'merchant',
      merchantId: merchant.id,
      authorName: merchant.name,
      authorAvatarText: merchant.name.slice(0, 2),
      authorBadge: '商家',
      city: '贵阳',
      district: merchant.district || '观山湖区',
      content: text,
      images: [],
      likeCount: 0,
      liked: false,
      commentCount: 0,
      comments: [],
      createdAt: '刚刚'
    }
  } else {
    post = {
      id: `local_post_${Date.now()}`,
      authorType: 'user',
      merchantId: '',
      authorName: '贵阳用户',
      authorAvatarText: '用',
      authorBadge: '用户',
      city: '贵阳',
      district: '观山湖区',
      content: text,
      images: [],
      likeCount: 0,
      liked: false,
      commentCount: 0,
      comments: [],
      createdAt: '刚刚'
    }
  }

  const localPosts = uni.getStorageSync('square_local_posts') || []
  localPosts.unshift(post)
  uni.setStorageSync('square_local_posts', localPosts)

  uni.showToast({
    title: '发布成功',
    icon: 'success'
  })

  setTimeout(() => {
    uni.navigateBack()
  }, 500)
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
  border-radius: 28rpx;
  background: linear-gradient(135deg, #12b886 0%, #22c1c3 100%);
}

.page-title {
  display: block;
  color: #ffffff;
  font-size: 40rpx;
  font-weight: 900;
}

.page-desc {
  display: block;
  margin-top: 10rpx;
  color: rgba(255, 255, 255, 0.9);
  font-size: 24rpx;
}

.form-card {
  margin-top: 24rpx;
  padding: 26rpx;
  border-radius: 28rpx;
  background: #ffffff;
}

.label {
  display: block;
  color: #111827;
  font-size: 28rpx;
  font-weight: 900;
  margin-bottom: 14rpx;
}

.identity-row {
  display: flex;
  gap: 16rpx;
  margin-bottom: 26rpx;
}

.identity-button {
  flex: 1;
  height: 80rpx;
  border-radius: 20rpx;
  background: #f2f4f7;
  display: flex;
  align-items: center;
  justify-content: center;
}

.identity-button.active {
  background: #e7f9f2;
  border: 2rpx solid #12b886;
}

.identity-text {
  color: #667085;
  font-size: 26rpx;
  font-weight: 800;
}

.identity-button.active .identity-text {
  color: #12b886;
}

.select-card {
  margin-bottom: 26rpx;
}

.picker-box {
  height: 86rpx;
  padding: 0 24rpx;
  border-radius: 20rpx;
  background: #f8fafc;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.picker-text {
  color: #1f2933;
  font-size: 26rpx;
  font-weight: 700;
}

.picker-arrow {
  color: #98a2b3;
  font-size: 42rpx;
}

.textarea {
  width: 100%;
  min-height: 220rpx;
  padding: 22rpx;
  border-radius: 22rpx;
  background: #f8fafc;
  color: #111827;
  font-size: 26rpx;
  line-height: 1.6;
}

.submit-button {
  margin-top: 30rpx;
  height: 92rpx;
  border-radius: 999rpx;
  background: #12b886;
  display: flex;
  align-items: center;
  justify-content: center;
}

.submit-text {
  color: #ffffff;
  font-size: 30rpx;
  font-weight: 900;
}
</style>
