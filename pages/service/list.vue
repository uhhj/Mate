<template>
	<view class="page">
		<view class="page-title">{{ pageTitle }}</view>

		<view v-if="filteredServices.length" class="service-list">
			<view
				class="service-card"
				v-for="service in filteredServices"
				:key="service.id"
				@click="goDetail(service.id)"
			>
				<view class="card-header">
					<view>
						<view class="nickname">{{ service.nickname }}</view>
						<view class="city">{{ service.city }} · {{ service.category }}</view>
					</view>
					<view class="type-tag" :class="service.type">
						{{ service.type === 'online' ? '线上' : '线下' }}
					</view>
				</view>
				<view class="service-title">{{ service.title }}</view>
				<view class="service-desc">{{ service.description }}</view>
				<view class="card-footer">
					<view class="price">¥{{ service.price }}/小时</view>
					<view class="duration">{{ service.duration }}</view>
				</view>
			</view>
		</view>

		<view v-else class="empty">暂无服务</view>
	</view>
</template>

<script setup>
import { computed, ref } from 'vue'
import { onLoad } from '@dcloudio/uni-app'

const type = ref('online')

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

const pageTitle = computed(() => (type.value === 'offline' ? '线下陪玩' : '线上陪玩'))

const filteredServices = computed(() => {
	return services.filter((service) => service.type === type.value)
})

onLoad((options) => {
	type.value = options.type === 'offline' ? 'offline' : 'online'
	uni.setNavigationBarTitle({
		title: pageTitle.value
	})
})

const goDetail = (id) => {
	uni.navigateTo({
		url: `/pages/service/detail?id=${id}`
	})
}
</script>

<style scoped>
.page {
	min-height: 100vh;
	padding: 28rpx;
	background: #f5f7f8;
	box-sizing: border-box;
}

.page-title {
	margin-bottom: 24rpx;
	font-size: 42rpx;
	font-weight: 700;
	color: #172625;
}

.service-card {
	margin-bottom: 20rpx;
	padding: 26rpx;
	border-radius: 20rpx;
	background: #ffffff;
	box-shadow: 0 8rpx 24rpx rgba(31, 52, 49, 0.07);
}

.card-header,
.card-footer {
	display: flex;
	align-items: center;
	justify-content: space-between;
	gap: 20rpx;
}

.nickname {
	font-size: 30rpx;
	font-weight: 700;
	color: #172625;
}

.city,
.duration {
	margin-top: 8rpx;
	font-size: 24rpx;
	color: #7a8a88;
}

.type-tag {
	flex-shrink: 0;
	padding: 8rpx 16rpx;
	border-radius: 999rpx;
	font-size: 22rpx;
	color: #ffffff;
}

.type-tag.online {
	background: #18a887;
}

.type-tag.offline {
	background: #2b8fd8;
}

.service-title {
	margin-top: 22rpx;
	font-size: 32rpx;
	font-weight: 700;
	color: #172625;
}

.service-desc {
	margin-top: 12rpx;
	font-size: 26rpx;
	line-height: 1.6;
	color: #5f6f6d;
}

.card-footer {
	margin-top: 22rpx;
}

.price {
	font-size: 32rpx;
	font-weight: 700;
	color: #f06a3d;
}

.empty {
	margin-top: 180rpx;
	color: #7a8a88;
	font-size: 30rpx;
	text-align: center;
}
</style>
