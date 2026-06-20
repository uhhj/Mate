<template>
	<view class="page">
		<view class="page-title">我的订单</view>
		<view class="empty-card">
			<view class="empty-icon">订单</view>
			<view class="empty-title">暂无订单</view>
			<view class="empty-desc">完成下单功能后，你的订单会显示在这里。</view>
		</view>
	</view>
</template>

<script setup>
</script>

<style scoped>
.page {
	min-height: 100vh;
	padding: 28rpx;
	background: #f5f7f8;
	box-sizing: border-box;
}

.page-title {
	font-size: 42rpx;
	font-weight: 700;
	color: #172625;
}

.empty-card {
	margin-top: 120rpx;
	padding: 54rpx 34rpx;
	border-radius: 22rpx;
	background: #ffffff;
	text-align: center;
	box-shadow: 0 8rpx 24rpx rgba(31, 52, 49, 0.07);
}

.empty-icon {
	display: inline-flex;
	align-items: center;
	justify-content: center;
	width: 112rpx;
	height: 112rpx;
	border-radius: 50%;
	background: #e7f8f4;
	color: #18a887;
	font-size: 28rpx;
	font-weight: 700;
}

.empty-title {
	margin-top: 28rpx;
	font-size: 34rpx;
	font-weight: 700;
	color: #172625;
}

.empty-desc {
	margin-top: 14rpx;
	font-size: 26rpx;
	line-height: 1.6;
	color: #7a8a88;
}
</style>
