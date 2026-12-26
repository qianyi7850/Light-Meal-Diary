<script>
	// 应用级生命周期：整个应用只执行一次，所有页面共享
	export default {
		onLaunch() {
			// 延迟到下一帧再跳转，确保页面栈已初始化完成
			setTimeout(() => {
				uni.reLaunch({
					url: '/pages/login/login'
				})
			}, 0)
		},
		onShow() {
			console.log('轻食日记 App Show')
		},
		onHide() {
			console.log('轻食日记 App Hide')
		}
	}
</script>

<style lang="scss">
	@import "uview-plus/index.scss";

	// 全局页面样式：浅绿背景、深绿文字、统一字体
	page {
		background-color: #F5F8F4;
		color: #263A30;
		font-size: 28rpx;
		line-height: 1.5;
		font-family: -apple-system, BlinkMacSystemFont, "PingFang SC", "Helvetica Neue", "Microsoft YaHei", sans-serif;
	}

	view,
	text,
	input,
	textarea,
	button,
	image,
	scroll-view {
		box-sizing: border-box;
	}

	// 去掉 button 组件自带的伪元素边框
	button::after {
		border: none;
	}
</style>
