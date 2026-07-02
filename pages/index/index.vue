<template>
	<view class="content">
		<button class="choose-btn" @click="chooseImage">选择图片</button>
		<image v-if="imageUrl" class="preview" :src="imageUrl" mode="aspectFit"></image>
		<view v-else class="tip">请选择一张图片</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				imageUrl: ''
			}
		},
		methods: {
			chooseImage() {
				uni.chooseImage({
					count: 1,
					sizeType: ['original', 'compressed'],
					sourceType: ['album', 'camera'],
					success: (res) => {
						this.imageUrl = res.tempFilePaths[0]
					},
					fail: (err) => {
						console.error('chooseImage fail', err)
						uni.showToast({
							title: '选择失败',
							icon: 'none'
						})
					}
				})
			}
		}
	}
</script>

<style>
	.content {
		display: flex;
		flex-direction: column;
		align-items: center;
		padding: 40rpx;
	}

	.choose-btn {
		margin-top: 200rpx;
		width: 300rpx;
	}

	.preview {
		margin-top: 40rpx;
		width: 600rpx;
		height: 600rpx;
		background-color: #f0f0f0;
	}

	.tip {
		margin-top: 40rpx;
		color: #999;
	}
</style>
