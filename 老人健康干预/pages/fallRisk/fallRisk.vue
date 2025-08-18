<template>
	<view class="content">
		<view class="page-name">跌倒风险筛查表</view>
		<form @submit="onSubmit">


			<view class="question-wrap">
				<view class="question-title">1.跌倒史(是得10分，否得0分)</view>
				<view class="question-con">
					<input type="text" placeholder="近3个月内是否发生过跌倒？(请输入得分)..." class="input-text" name="fall" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">2.平衡能力(大于等于15秒得0分，5~14秒得5分，小于5秒或无法完成得10分)</view>
				<view class="question-con">
					<input type="text" placeholder="闭眼单腿站立时间(请输入得分)..." class="input-text" name="balance" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">3.步态观察(无得0分，轻度得5分，显著得10分)</view>
				<view class="question-con">
					<input type="text" placeholder="行走时是否有拖步、摇晃？(请输入得分)..." class="input-text" name="gait" />
				</view>
			</view>


			<view class="question-wrap">
				<view class="question-title">1.慢性疾病(每增加1种+5分，最高15分)</view>
				<view class="question-con">
					<input type="text" placeholder="确诊疾病数量(请输入得分)..." class="input-text" name="disease" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">2.药物风险(镇静剂/抗精神病药：每种+3分，最高9分，利尿剂：每种+2分)</view>
				<view class="question-con">
					<input type="text" placeholder="服用高风险药物：镇静剂/抗精神病药(请输入得分)..." class="input-text" name="sedative" />
				</view>
				<view class="question-con">
					<input type="text" placeholder="服用高风险药物：利尿剂(请输入得分)..." class="input-text" name="diuretic" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">3.认知功能(正常得0分，轻度障碍得3分，中重度得6分)</view>
				<view class="question-con">
					<input type="text" placeholder="MMSE评分（按教育程度）(请输入得分)..." class="input-text" name="cognition" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">4.日常活动能力(100分得0分，61~99分得3分，小于等于60分得6分)</view>
				<view class="question-con">
					<input type="text" placeholder="Barthel指数（ADL）(请输入得分)..." class="input-text"
						name="activityAbility" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">5.下肢肌力(≥12次（男）/10次（女）得0分，每减少2次+1.5分)</view>
				<view class="question-con">
					<input type="text" placeholder="30秒椅子站立次数(请输入得分)..." class="input-text" name="lowerLimb" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">6.视力障碍(矫正视力小于0.5或视野缺损得4.5分)</view>
				<view class="question-con">
					<input type="text" placeholder="(请输入得分)..." class="input-text" name="vision" />
				</view>
			</view>
			<view class="question-wrap">
				<view class="question-title">7.居家安全(地面湿滑加3分，杂物堆积加3分，照明不足加3分)</view>
				<view class="question-con">
					<input type="text" placeholder="存在隐患数量(请输入得分)..." class="input-text" name="homeSafety" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">8.社区设施(无坡道/扶手加3分，人行道破损加3分)</view>
				<view class="question-con">
					<input type="text" placeholder="(请输入得分)..." class="input-text" name="communityFacilities" />
				</view>
			</view>


			<view>
				<button form-type="submit" type="primary">提交</button>
			</view>
		</form>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				message: {
					fall: "", //跌倒史
					balance: "", //平衡能力
					gait: "", //步态观察
					disease: "", //慢性疾病
					sedative: "", //镇静剂
					diuretic: "", //利尿剂
					cognition: "", //认知功能
					activityAbility: "", //日常活动能力
					lowerLimb: "", // 下肢肌力
					vision: "", //视力障碍
					homeSafety: "", //居家安全 
					communityFacilities: "" //社区设施
				}
			};
		}
	}
</script>

<style lang="scss">
	.content {
		margin: 20rpx;

	}

	.page-name {
		font-size: 36rpx;
		line-height: 2;
		text-align: center;
	}

	.question-wrap {
		margin: 20rpx 0;
	}

	.question-title {
		font-size: 28rpx;
	}

	.question-con {
		margin-left: 20rpx;
	}

	.input-text {
		height: 1.5em;
		line-height: 1.5em;
		border: 1rpx solid #d1d1d1;
		border-radius: 8rpx;
		padding: 0 6rpx;
	}


	.title {
		font-size: 36rpx;
		color: #8f8f94;
	}
</style>