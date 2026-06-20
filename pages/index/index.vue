<template>
	<view class="page">
		<view class="hero">
			<view class="app-name">玩伴同行</view>
			<view class="subtitle">线上游戏陪玩与线下公开场所活动搭子平台</view>
		</view>

		<view class="section">
			<view class="section-title">选择陪玩方式</view>
			<view class="entry-grid">
				<view class="entry-card online" @click="goServiceList('online')">
					<view class="entry-title">线上陪玩</view>
					<view class="entry-desc">游戏开黑、语音陪伴、轻松组队</view>
				</view>
				<view class="entry-card offline" @click="goServiceList('offline')">
					<view class="entry-title">线下陪玩</view>
					<view class="entry-desc">公开场所活动搭子，安全见面</view>
				</view>
			</view>
		</view>

		<view class="section">
			<view class="section-title">热门分类</view>
			<view class="category-grid">
				<view class="category-item" v-for="item in categories" :key="item">
					{{ item }}
				</view>
			</view>
		</view>

		<view class="section">
			<view class="section-title">推荐服务</view>
			<view
				class="service-card"
				v-for="service in services"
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
					<button class="detail-btn" size="mini" @click.stop="goDetail(service.id)">查看详情</button>
				</view>
			</view>
		</view>
	</view>
</template>

<script setup>
const categories = ['游戏陪玩', '桌游搭子', '剧本杀搭子', '运动搭子', '展会搭子', '探店搭子']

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

const goServiceList = (type) => {
	uni.navigateTo({
		url: `/pages/service/list?type=${type}`
	})
}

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

.hero {
	padding: 42rpx 32rpx;
	border-radius: 24rpx;
	background: linear-gradient(135deg, #18a887, #38c2d0);
	color: #ffffff;
	box-shadow: 0 16rpx 36rpx rgba(24, 168, 135, 0.22);
}

.app-name {
	font-size: 48rpx;
	font-weight: 700;
	line-height: 1.3;
}

.subtitle {
	margin-top: 14rpx;
	font-size: 26rpx;
	line-height: 1.6;
	opacity: 0.92;
}

.section {
	margin-top: 34rpx;
}

.section-title {
	margin-bottom: 18rpx;
	font-size: 32rpx;
	font-weight: 700;
	color: #172625;
}

.entry-grid {
	display: grid;
	grid-template-columns: repeat(2, 1fr);
	gap: 20rpx;
}

.entry-card {
	padding: 30rpx 24rpx;
	border-radius: 20rpx;
	color: #ffffff;
	box-sizing: border-box;
}

.entry-card.online {
	background: #18a887;
}

.entry-card.offline {
	background: #2b8fd8;
}

.entry-title {
	font-size: 34rpx;
	font-weight: 700;
}

.entry-desc {
	margin-top: 12rpx;
	font-size: 24rpx;
	line-height: 1.5;
	opacity: 0.92;
}

.category-grid {
	display: grid;
	grid-template-columns: repeat(3, 1fr);
	gap: 16rpx;
}

.category-item {
	padding: 22rpx 10rpx;
	border-radius: 16rpx;
	background: #ffffff;
	color: #253b39;
	font-size: 26rpx;
	text-align: center;
	box-shadow: 0 8rpx 24rpx rgba(31, 52, 49, 0.06);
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

.city {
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

.detail-btn {
	margin: 0;
	padding: 0 22rpx;
	border-radius: 999rpx;
	background: #18a887;
	color: #ffffff;
	font-size: 24rpx;
	line-height: 56rpx;
}

.detail-btn::after {
	border: none;
}
</style>
