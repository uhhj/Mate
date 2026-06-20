<template>
	<view class="page">
		<view class="profile-card">
			<view class="avatar"></view>
			<view class="user-name">未登录</view>
			<view class="button-row">
				<button class="main-btn" @click="showLoginToast">登录 / 注册</button>
				<button class="outline-btn" @click="showApplyToast">申请成为陪玩</button>
			</view>
		</view>

		<view class="menu-card">
			<view class="menu-item" @click="showDocToast">
				<text>用户协议</text>
				<text class="arrow">›</text>
			</view>
			<view class="menu-item" @click="showDocToast">
				<text>隐私政策</text>
				<text class="arrow">›</text>
			</view>
			<view class="menu-item" @click="showDocToast">
				<text>线下安全须知</text>
				<text class="arrow">›</text>
			</view>
		</view>
	</view>
</template>

<script setup>
const showLoginToast = () => {
	uni.showToast({
		title: '登录功能下一步开发',
		icon: 'none'
	})
}

const showApplyToast = () => {
	uni.showToast({
		title: '陪玩入驻下一步开发',
		icon: 'none'
	})
}

const showDocToast = () => {
	uni.showToast({
		title: '文档页面下一步开发',
		icon: 'none'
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

.profile-card,
.menu-card {
	border-radius: 22rpx;
	background: #ffffff;
	box-shadow: 0 8rpx 24rpx rgba(31, 52, 49, 0.07);
}

.profile-card {
	padding: 44rpx 28rpx 34rpx;
	text-align: center;
}

.avatar {
	width: 132rpx;
	height: 132rpx;
	margin: 0 auto;
	border-radius: 50%;
	background: linear-gradient(135deg, #dff7f1, #bceaf0);
	border: 6rpx solid #ffffff;
	box-shadow: 0 8rpx 24rpx rgba(24, 168, 135, 0.18);
}

.user-name {
	margin-top: 22rpx;
	font-size: 34rpx;
	font-weight: 700;
	color: #172625;
}

.button-row {
	display: flex;
	gap: 18rpx;
	margin-top: 34rpx;
}

.main-btn,
.outline-btn {
	flex: 1;
	margin: 0;
	border-radius: 999rpx;
	font-size: 26rpx;
	line-height: 76rpx;
}

.main-btn {
	background: #18a887;
	color: #ffffff;
}

.outline-btn {
	background: #eefaf7;
	color: #18a887;
}

.main-btn::after,
.outline-btn::after {
	border: none;
}

.menu-card {
	margin-top: 28rpx;
	padding: 0 26rpx;
}

.menu-item {
	display: flex;
	align-items: center;
	justify-content: space-between;
	padding: 30rpx 0;
	border-bottom: 1rpx solid #edf1f0;
	font-size: 30rpx;
	color: #253b39;
}

.menu-item:last-child {
	border-bottom: none;
}

.arrow {
	color: #9aa7a5;
	font-size: 42rpx;
	line-height: 1;
}
</style>
