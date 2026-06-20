<template>
  <view class="page">
    <view class="header-card">
      <text class="page-title">贵阳达人</text>
      <text class="page-desc">统一展示贵阳本地陪玩商家、照片、位置和关键词。</text>
    </view>

    <view class="search-card">
      <input
        class="search-input"
        v-model="keyword"
        placeholder="搜索商家、区域、分类、关键词"
        confirm-type="search"
      />

      <view class="filter-section">
        <text class="filter-title">分类筛选</text>
        <scroll-view scroll-x class="filter-scroll">
          <view class="filter-row">
            <view
              class="filter-pill"
              :class="{ active: selectedCategory === '全部' }"
              @tap="selectedCategory = '全部'"
            >
              <text class="filter-pill-text">全部</text>
            </view>

            <view
              class="filter-pill"
              v-for="item in categories"
              :key="item"
              :class="{ active: selectedCategory === item }"
              @tap="selectedCategory = item"
            >
              <text class="filter-pill-text">{{ item }}</text>
            </view>
          </view>
        </scroll-view>
      </view>

      <view class="filter-section">
        <text class="filter-title">区域筛选</text>
        <scroll-view scroll-x class="filter-scroll">
          <view class="filter-row">
            <view
              class="filter-pill"
              :class="{ active: selectedDistrict === '全部' }"
              @tap="selectedDistrict = '全部'"
            >
              <text class="filter-pill-text">全部</text>
            </view>

            <view
              class="filter-pill"
              v-for="item in districts"
              :key="item"
              :class="{ active: selectedDistrict === item }"
              @tap="selectedDistrict = item"
            >
              <text class="filter-pill-text">{{ item }}</text>
            </view>
          </view>
        </scroll-view>
      </view>
    </view>

    <view class="section-title-row">
      <text class="section-title">达人列表</text>
      <text class="section-count">{{ filteredMerchants.length }} 位</text>
    </view>

    <view v-if="filteredMerchants.length === 0" class="empty-card">
      <text class="empty-title">暂无达人</text>
      <text class="empty-desc">请更换筛选条件后再试。</text>
    </view>

    <view
      class="merchant-card"
      v-for="item in filteredMerchants"
      :key="item.id"
      @tap="openDetail(item.id)"
    >
      <view class="photo">
        <text class="photo-title">{{ item.name.slice(0, 2) }}</text>
        <text class="photo-desc">达人照片位</text>
      </view>

      <view class="content">
        <view class="top-row">
          <view>
            <text class="name">{{ item.name }}</text>
            <text class="meta">贵阳 · {{ item.district }} · {{ item.category }}</text>
          </view>
          <text class="rating">★ {{ item.rating }}</text>
        </view>

        <text class="title">{{ item.title }}</text>
        <text class="desc">{{ item.description }}</text>

        <view class="tag-row">
          <view class="tag" v-for="tag in item.tags" :key="tag">
            <text class="tag-text">#{{ tag }}</text>
          </view>
        </view>

        <view class="footer">
          <text class="price">¥{{ item.price }}/{{ item.unit }}</text>
          <text class="detail">查看详情</text>
        </view>
      </view>
    </view>
  </view>
</template>

<script setup>
import { computed, ref } from 'vue'
import { mockMerchants } from '@/common/mock-merchants.js'

const keyword = ref('')
const selectedCategory = ref('全部')
const selectedDistrict = ref('全部')

const categories = computed(() => {
  return Array.from(new Set(mockMerchants.map(item => item.category)))
})

const districts = computed(() => {
  return Array.from(new Set(mockMerchants.map(item => item.district)))
})

const filteredMerchants = computed(() => {
  const key = keyword.value.trim().toLowerCase()

  return mockMerchants.filter(item => {
    const matchCategory = selectedCategory.value === '全部' || item.category === selectedCategory.value
    const matchDistrict = selectedDistrict.value === '全部' || item.district === selectedDistrict.value

    const searchText = [
      item.name,
      item.city,
      item.district,
      item.category,
      item.title,
      item.description,
      ...(item.tags || []),
      ...(item.services || []),
      ...(item.placeTypes || [])
    ].join(' ').toLowerCase()

    const matchKeyword = !key || searchText.includes(key)

    return matchCategory && matchDistrict && matchKeyword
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
  line-height: 1.5;
}

.search-card {
  margin-top: 24rpx;
  padding: 24rpx;
  border-radius: 28rpx;
  background: #ffffff;
  box-shadow: 0 10rpx 26rpx rgba(15, 23, 42, 0.07);
}

.search-input {
  height: 78rpx;
  padding: 0 24rpx;
  border-radius: 999rpx;
  background: #f2f4f7;
  color: #111827;
  font-size: 25rpx;
}

.filter-section {
  margin-top: 22rpx;
}

.filter-title {
  display: block;
  margin-bottom: 14rpx;
  color: #111827;
  font-size: 26rpx;
  font-weight: 900;
}

.filter-scroll {
  white-space: nowrap;
}

.filter-row {
  display: flex;
  gap: 12rpx;
}

.filter-pill {
  flex-shrink: 0;
  padding: 12rpx 20rpx;
  border-radius: 999rpx;
  background: #f2f4f7;
}

.filter-pill.active {
  background: #e7f9f2;
  border: 2rpx solid #12b886;
}

.filter-pill-text {
  color: #667085;
  font-size: 23rpx;
  font-weight: 800;
}

.filter-pill.active .filter-pill-text {
  color: #12b886;
}

.section-title-row {
  margin-top: 34rpx;
  margin-bottom: 18rpx;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.section-title {
  color: #1f2933;
  font-size: 32rpx;
  font-weight: 900;
}

.section-count {
  color: #12b886;
  font-size: 24rpx;
  font-weight: 800;
}

.empty-card {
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

.merchant-card {
  margin-bottom: 24rpx;
  border-radius: 28rpx;
  background: #ffffff;
  overflow: hidden;
  box-shadow: 0 12rpx 30rpx rgba(15, 23, 42, 0.08);
}

.photo {
  height: 240rpx;
  background: linear-gradient(135deg, #dff7ef 0%, #e9f3ff 100%);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.photo-title {
  color: #12b886;
  font-size: 50rpx;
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

.name {
  display: block;
  color: #111827;
  font-size: 32rpx;
  font-weight: 900;
}

.meta {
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

.title {
  display: block;
  margin-top: 18rpx;
  color: #1f2933;
  font-size: 28rpx;
  font-weight: 800;
}

.desc {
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

.tag {
  padding: 6rpx 12rpx;
  border-radius: 999rpx;
  background: #f2f4f7;
}

.tag-text {
  color: #667085;
  font-size: 22rpx;
}

.footer {
  margin-top: 22rpx;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.price {
  color: #ff6b35;
  font-size: 30rpx;
  font-weight: 900;
}

.detail {
  color: #12b886;
  font-size: 24rpx;
  font-weight: 900;
}
</style>
