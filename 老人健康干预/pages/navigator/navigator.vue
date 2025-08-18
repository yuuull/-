<template>
	<view class="content">
		<view @click="goIndex" class="icon">
			1.个人生物和社会信息采集表->
		</view>
		<view @click="goPersonalHealth" class="icon">
			2.个人健康信息采集表->
		</view>
		<view @click="goIntelligence" class="icon">
			3.简易智力状态检查表->
		</view>
		
		<view @click="goFallRisk" class="icon">
			4.跌倒风险筛查表->
		</view>
		
		<view @click="goNutrition" class="icon">
			5.营养不良评估表->
		</view>
		
		
		<view @click="goGDS15" class="icon">
			6.抑郁症GDS-15量表->
		</view>		
		
		<view @click="goLivingAbility" class="icon">
			7.老年人自主生活能力评估表->
		</view>
		<view @click="goPhysicalSelfCare" class="icon">
			8.躯体生活自理量表->
		</view>
		<view @click="goIADL" class="icon">
			9.工具性日常生活量表->
		</view>




	</view>
</template>

<script>
	export default {
		data() {
			return {

			};
		},
		methods: {
			goIndex() {
				uni.navigateTo({
					url: "/pages/index/index"
				})
			},
			goPersonalHealth() {
				uni.navigateTo({
					url: "/pages/personalHealth/personalHealth"
				})
			},
			goIntelligence() {
				uni.navigateTo({
					url: "/pages/intelligence/intelligence"
				})
			},
			goFallRisk() {
				uni.navigateTo({
					url: "/pages/fallRisk/fallRisk"
				})
			},
			goNutrition() {
				uni.navigateTo({
					url: "/pages/nutrition/nutrition"
				})
			},
			goGDS15() {
				uni.navigateTo({
					url: "/pages/GDS15/GDS15"
				})
			},
			goLivingAbility() {
				uni.navigateTo({
					url: "/pages/livingAbility/livingAbility"
				})
			},
			goPhysicalSelfCare() {
				uni.navigateTo({
					url: "/pages/physicalSelfCare/physicalSelfCare"
				})
			},
			goIADL() {
				uni.navigateTo({
					url: "/pages/IADL/IADL"
				})
			}
		}
	}
</script>

<style lang="scss">
	.content {
		margin: 20rpx;
		font-size: 36rpx;
	}

	.icon {
		height: 1.5em;
		line-height: 1.5em;
		border: 1rpx solid #d1d1d1;
		border-radius: 8rpx;
		padding: 0 6rpx;
	}
</style>