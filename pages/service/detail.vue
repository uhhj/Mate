<template>
	<view class="page">
		<view v-if="service" class="detail-card">
			<view class="type-tag" :class="service.type">
				{{ service.type === 'online' ? '线上服务' : '线下服务' }}
			</view>
			<view class="title">{{ service.title }}</view>

			<view class="info-list">
				<view class="info-row">
					<text class="label">陪玩昵称</text>
					<text class="value">{{ service.nickname }}</text>
				</view>
				<view class="info-row">
					<text class="label">城市</text>
					<text class="value">{{ service.city }}</text>
				</view>
				<view class="info-row">
					<text class="label">服务类型</text>
					<text class="value">{{ service.type === 'online' ? '线上' : '线下' }}</text>
				</view>
				<view class="info-row">
					<text class="label">分类</text>
					<text class="value">{{ service.category }}</text>
				</view>
				<view class="info-row">
					<text class="label">价格</text>
					<text class="value price">¥{{ service.price }}/小时</text>
				</view>
				<view class="info-row">
					<text class="label">时长</text>
					<text class="value">{{ service.duration }}</text>
				</view>
			</view>

			<view class="section-title">服务说明</view>
			<view class="description">{{ service.description }}</view>

			<view v-if="service.type === 'offline'" class="safe-tip">
				线下服务仅限公开场所，禁止上门、酒店、私人住宅、车内等非公开空间服务。
			</view>
		</view>

		<view v-else class="empty">未找到服务</view>

		<view class="bottom-bar">
			<button class="order-btn" @click="handleOrder">立即下单</button>
		</view>
	</view>
</template>

<script setup>
import { computed, ref } from 'vue'
import { onLoad } from '@dcloudio/uni-app'

const serviceId = ref(0)

const services = [
	{
		id: 1,
		nickname: '小鹿',
		city: '上海',
		title: '王者荣耀轻松上分陪玩',
		type: 'online',
		category: '游戏陪玩',
		price: 68,
		duration: '1小时起',
		description: '主打法师和辅助，适合娱乐开黑、语音聊天和新手指导。'
	},
	{
		id: 2,
		nickname: '阿辰',
		city: '杭州',
		title: '周末桌游新手友好搭子',
		type: 'offline',
		category: '桌游搭子',
		price: 88,
		duration: '2小时起',
		description: '可约公开桌游店，擅长规则讲解和带新人融入局。'
	},
	{
		id: 3,
		nickname: '星野',
		city: '北京',
		title: '英雄联盟双排娱乐陪玩',
		type: 'online',
		category: '游戏陪玩',
		price: 58,
		duration: '1小时起',
		description: '心态稳定不压力，主打下路组合和大乱斗娱乐。'
	},
	{
		id: 4,
		nickname: '南风',
		city: '广州',
		title: '城市探店拍照搭子',
		type: 'offline',
		category: '探店搭子',
		price: 98,
		duration: '2小时起',
		description: '公开商圈约见，可一起探店、拍照、规划轻松路线。'
	}
]

const service = computed(() => {
	return services.find((item) => item.id === serviceId.value)
})

onLoad((options) => {
	serviceId.value = Number(options.id || 0)
})

const handleOrder = () => {
	uni.showToast({
		title: '下单功能下一步开发',
		icon: 'none'
	})
}
</script>

<style scoped>
.page {
	min-height: 100vh;
	padding: 28rpx 28rpx 150rpx;
	background: #f5f7f8;
	box-sizing: border-box;
}

.detail-card {
	padding: 30rpx;
	border-radius: 22rpx;
	background: #ffffff;
	box-shadow: 0 8rpx 24rpx rgba(31, 52, 49, 0.07);
}

.type-tag {
	display: inline-flex;
	padding: 8rpx 18rpx;
	border-radius: 999rpx;
	font-size: 24rpx;
	color: #ffffff;
}

.type-tag.online {
	background: #18a887;
}

.type-tag.offline {
	background: #2b8fd8;
}

.title {
	margin-top: 20rpx;
	font-size: 42rpx;
	font-weight: 700;
	line-height: 1.35;
	color: #172625;
}

.info-list {
	margin-top: 28rpx;
	border-top: 1rpx solid #edf1f0;
}

.info-row {
	display: flex;
	align-items: center;
	justify-content: space-between;
	gap: 24rpx;
	padding: 22rpx 0;
	border-bottom: 1rpx solid #edf1f0;
}

.label {
	flex-shrink: 0;
	font-size: 26rpx;
	color: #7a8a88;
}

.value {
	font-size: 28rpx;
	color: #253b39;
	text-align: right;
}

.price {
	font-weight: 700;
	color: #f06a3d;
}

.section-title {
	margin-top: 30rpx;
	font-size: 30rpx;
	font-weight: 700;
	color: #172625;
}

.description {
	margin-top: 12rpx;
	font-size: 28rpx;
	line-height: 1.7;
	color: #5f6f6d;
}

.safe-tip {
	margin-top: 26rpx;
	padding: 22rpx;
	border-radius: 16rpx;
	background: #fff7ed;
	color: #b45309;
	font-size: 26rpx;
	line-height: 1.6;
}

.empty {
	margin-top: 220rpx;
	color: #7a8a88;
	font-size: 30rpx;
	text-align: center;
}

.bottom-bar {
	position: fixed;
	left: 0;
	right: 0;
	bottom: 0;
	padding: 18rpx 28rpx 34rpx;
	background: #ffffff;
	box-shadow: 0 -8rpx 24rpx rgba(31, 52, 49, 0.06);
}

.order-btn {
	border-radius: 999rpx;
	background: #18a887;
	color: #ffffff;
	font-size: 30rpx;
	line-height: 88rpx;
}

.order-btn::after {
	border: none;
}
</style>
