<template>
  <view class="page">
    <view class="header-card">
      <view>
        <text class="page-title">贵阳活动广场</text>
        <text class="page-desc">商家和用户可以发布动态、照片、评论和点赞。</text>
      </view>

      <view class="publish-button" @tap="goCreate">
        <text class="publish-button-text">发布</text>
      </view>
    </view>

    <view class="post-card" v-for="post in posts" :key="post.id">
      <view class="author-row">
        <view class="avatar" @tap="openAuthor(post)">
          <text class="avatar-text">{{ post.authorAvatarText }}</text>
        </view>

        <view class="author-main">
          <view class="author-name-row">
            <text class="author-name">{{ post.authorName }}</text>
            <view class="badge" :class="post.authorType">
              <text class="badge-text">{{ post.authorBadge }}</text>
            </view>
          </view>
          <text class="author-meta">{{ post.city }} · {{ post.district }} · {{ post.createdAt }}</text>
        </view>
      </view>

      <text class="content">{{ post.content }}</text>

      <view class="image-grid" v-if="post.images && post.images.length">
        <view class="image-box" v-for="(img, index) in post.images" :key="index">
          <image v-if="img" class="real-image" :src="img" mode="aspectFill" />
          <view v-else class="image-placeholder">
            <text class="image-text">动态照片</text>
          </view>
        </view>
      </view>

      <view class="action-row">
        <view class="action-button" :class="{ active: post.liked }" @tap="toggleLike(post)">
          <text class="action-text">{{ post.liked ? '已赞' : '点赞' }} {{ post.likeCount }}</text>
        </view>
        <view class="action-button">
          <text class="action-text">评论 {{ post.commentCount }}</text>
        </view>
      </view>

      <view class="comment-list" v-if="post.comments && post.comments.length">
        <view class="comment-item" v-for="comment in post.comments" :key="comment.id">
          <text class="comment-author">{{ comment.authorName }}：</text>
          <text class="comment-content">{{ comment.content }}</text>
        </view>
      </view>

      <view class="comment-input-row">
        <input
          class="comment-input"
          v-model="commentInputs[post.id]"
          placeholder="写一条评论..."
          confirm-type="send"
          @confirm="sendComment(post)"
        />
        <view class="send-button" @tap="sendComment(post)">
          <text class="send-button-text">发送</text>
        </view>
      </view>
    </view>
  </view>
</template>

<script setup>
import { reactive, ref } from 'vue'
import { onShow } from '@dcloudio/uni-app'
import { mockPosts } from '@/common/mock-posts.js'

const posts = ref([])
const commentInputs = reactive({})

function loadPosts() {
  const localPosts = uni.getStorageSync('square_local_posts') || []
  posts.value = [...localPosts, ...mockPosts].map(item => ({
    ...item,
    comments: item.comments || [],
    images: item.images || [],
    likeCount: typeof item.likeCount === 'number' ? item.likeCount : 0,
    commentCount: typeof item.commentCount === 'number' ? item.commentCount : (item.comments || []).length
  }))
}

onShow(() => {
  loadPosts()
})

function goCreate() {
  uni.navigateTo({
    url: '/pages/square/create'
  })
}

function openAuthor(post) {
  if (post.authorType === 'merchant' && post.merchantId) {
    uni.navigateTo({
      url: `/pages/service/detail?id=${post.merchantId}`
    })
  } else {
    uni.showToast({
      title: '用户主页下一步开发',
      icon: 'none'
    })
  }
}

function toggleLike(post) {
  post.liked = !post.liked

  if (post.liked) {
    post.likeCount += 1
  } else {
    post.likeCount = Math.max(0, post.likeCount - 1)
  }
}

function sendComment(post) {
  const value = (commentInputs[post.id] || '').trim()

  if (!value) {
    uni.showToast({
      title: '请输入评论内容',
      icon: 'none'
    })
    return
  }

  post.comments.push({
    id: `comment_${Date.now()}`,
    authorName: '我',
    content: value
  })

  post.commentCount = post.comments.length
  commentInputs[post.id] = ''

  uni.showToast({
    title: '评论成功',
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

.header-card {
  padding: 30rpx;
  border-radius: 28rpx;
  background: linear-gradient(135deg, #12b886 0%, #22c1c3 100%);
  box-shadow: 0 12rpx 30rpx rgba(18, 184, 134, 0.22);
  display: flex;
  justify-content: space-between;
  gap: 20rpx;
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

.publish-button {
  height: 64rpx;
  padding: 0 22rpx;
  border-radius: 999rpx;
  background: #ffffff;
  display: flex;
  align-items: center;
  justify-content: center;
}

.publish-button-text {
  color: #12b886;
  font-size: 24rpx;
  font-weight: 900;
}

.post-card {
  margin-top: 24rpx;
  padding: 26rpx;
  border-radius: 28rpx;
  background: #ffffff;
  box-shadow: 0 12rpx 30rpx rgba(15, 23, 42, 0.08);
}

.author-row {
  display: flex;
  align-items: center;
}

.avatar {
  width: 88rpx;
  height: 88rpx;
  border-radius: 999rpx;
  background: #e7f9f2;
  display: flex;
  align-items: center;
  justify-content: center;
}

.avatar-text {
  color: #12b886;
  font-size: 26rpx;
  font-weight: 900;
}

.author-main {
  margin-left: 18rpx;
  flex: 1;
}

.author-name-row {
  display: flex;
  align-items: center;
  gap: 10rpx;
}

.author-name {
  color: #111827;
  font-size: 28rpx;
  font-weight: 900;
}

.badge {
  padding: 5rpx 12rpx;
  border-radius: 999rpx;
}

.badge.merchant {
  background: #e7f9f2;
}

.badge.user {
  background: #f2f4f7;
}

.badge-text {
  color: #12b886;
  font-size: 20rpx;
  font-weight: 800;
}

.badge.user .badge-text {
  color: #667085;
}

.author-meta {
  display: block;
  margin-top: 8rpx;
  color: #98a2b3;
  font-size: 22rpx;
}

.content {
  display: block;
  margin-top: 22rpx;
  color: #1f2933;
  font-size: 27rpx;
  line-height: 1.7;
}

.image-grid {
  margin-top: 20rpx;
  display: flex;
  flex-wrap: wrap;
  gap: 12rpx;
}

.image-box {
  width: calc((100% - 24rpx) / 3);
  height: 150rpx;
  border-radius: 18rpx;
  overflow: hidden;
  background: #e7f9f2;
}

.real-image {
  width: 100%;
  height: 100%;
}

.image-placeholder {
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, #dff7ef 0%, #e9f3ff 100%);
  display: flex;
  align-items: center;
  justify-content: center;
}

.image-text {
  color: #12b886;
  font-size: 22rpx;
  font-weight: 800;
}

.action-row {
  margin-top: 22rpx;
  display: flex;
  gap: 16rpx;
}

.action-button {
  padding: 12rpx 20rpx;
  border-radius: 999rpx;
  background: #f2f4f7;
}

.action-button.active {
  background: #e7f9f2;
}

.action-text {
  color: #667085;
  font-size: 23rpx;
  font-weight: 800;
}

.action-button.active .action-text {
  color: #12b886;
}

.comment-list {
  margin-top: 18rpx;
  padding: 18rpx;
  border-radius: 18rpx;
  background: #f8fafc;
}

.comment-item {
  margin-bottom: 10rpx;
}

.comment-author {
  color: #344054;
  font-size: 23rpx;
  font-weight: 900;
}

.comment-content {
  color: #667085;
  font-size: 23rpx;
}

.comment-input-row {
  margin-top: 18rpx;
  display: flex;
  align-items: center;
  gap: 12rpx;
}

.comment-input {
  flex: 1;
  height: 72rpx;
  padding: 0 22rpx;
  border-radius: 999rpx;
  background: #f2f4f7;
  color: #111827;
  font-size: 24rpx;
}

.send-button {
  height: 72rpx;
  padding: 0 24rpx;
  border-radius: 999rpx;
  background: #12b886;
  display: flex;
  align-items: center;
  justify-content: center;
}

.send-button-text {
  color: #ffffff;
  font-size: 24rpx;
  font-weight: 900;
}
</style>
