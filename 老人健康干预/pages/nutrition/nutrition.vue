<template>
	<view class="content">
		<view class="page-name">营养不良评估表</view>
		<form @submit="onSubmit">

			<view class="question-wrap">
				<view class="question-title">1.体重变化(大于3kg得0分，不知道得1分，1-3kg得2分，无体重下降得3分)</view>
				<view class="question-con">
					<input type="text" placeholder="过去3个月内体重下降多少？(请输入得分)..." class="input-text" name="1" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">2.BMI(小于18.5得0分，18.5-21.9得1分，22-27.9得2分，大于等于28得3分)</view>
				<view class="question-con">
					<input type="text" placeholder="BMI值（kg/m²）= 体重(kg)/身高²(m)(请输入得分)..." class="input-text" name="2" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">3.活动能力(卧床/轮椅得0分，需辅助工具得1分，可自主外出得2分)</view>
				<view class="question-con">
					<input type="text" placeholder="日常活动是否需要帮助？(请输入得分)..." class="input-text" name="3" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">4.急性疾病(是得0分，否得2分)</view>
				<view class="question-con">
					<input type="text" placeholder="过去3个月心理应激/急性疾病？(请输入得分)..." class="input-text" name="4" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">5.认知状态(严重痴呆得0分，轻度痴呆得1分，无得2分)</view>
				<view class="question-con">
					<input type="text" placeholder="是否有严重记忆障碍或痴呆？(请输入得分)..." class="input-text" name="5" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">6.小腿围(小于31得0分，大于等于31得2分)</view>
				<view class="question-con">
					<input type="text" placeholder="您的小腿围是多少？(请输入得分)..." class="input-text" name="6" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">7.上臂围(小于21cm得0分，21-21.9cm得0.5分,大于等于22cm得1分)</view>
				<view class="question-con">
					<input type="text" placeholder="非优势手臂，肘部弯曲90°时的上臂中点(请输入得分)..." class="input-text" name="7" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title"> 8.小腿围(小于31cm得0分，大于等于31cm得1分)</view>
				<view class="question-con">
					<input type="text" placeholder="坐姿时小腿最粗处(请输入得分)..." class="input-text" name="8" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">9.生活方式(否（与家人同住）得0分，是（独居）得1分)</view>
				<view class="question-con">
					<input type="text" placeholder="是否独居？(请输入得分)..." class="input-text" name="9" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">10.用药情况(大于3种得0分，1-3种得1分，不用药得2分)</view>
				<view class="question-con">
					<input type="text" placeholder="每日服用≥3种药物？(请输入得分)..." class="input-text" name="10" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">11.皮肤病变(是得0分，否得1分)</view>
				<view class="question-con">
					<input type="text" placeholder="是否有压疮或溃疡？(请输入得分)..." class="input-text" name="11" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">12.每日正餐次数(1餐得0分，2餐得1分，3餐得2分)</view>
				<view class="question-con">
					<input type="text" placeholder="每日规律进餐次数？(请输入得分)..." class="input-text" name="12" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">13.蛋白质摄入(0-1种得0分，≥2种得1分)</view>
				<view class="question-con">
					<input type="text" placeholder="每日摄入肉/蛋/乳制品？(请输入得分)..." class="input-text" name="13" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">14.果蔬摄入(否得0分，是得1分)</view>
				<view class="question-con">
					<input type="text" placeholder="每日蔬菜水果摄入量？(请输入得分)..." class="input-text" name="14" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">15.液体摄入(小于3杯得0分，3-5杯得0.5分，大于5杯得1分)</view>
				<view class="question-con">
					<input type="text" placeholder="每日饮水（含汤/茶）量？(请输入得分)..." class="input-text" name="15" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">16.自主进食能力(无法自主进食得0分，需部分协助得1分，自主进食得2分)</view>
				<view class="question-con">
					<input type="text" placeholder="进食方式？(请输入得分)..." class="input-text" name="16" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">17.自评健康(不如同龄人得0分，不确定得0.5分，一样或更好得1分)</view>
				<view class="question-con">
					<input type="text" placeholder="与同龄人健康对比？(请输入得分)..." class="input-text" name="17" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">18.自评营养(营养不良得0分，不确定得1分，无问题得2分)</view>
				<view class="question-con">
					<input type="text" placeholder="您认为自己营养充足吗？(请输入得分)..." class="input-text" name="18" />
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
					1: "", //体重变化
					2: "", //BMI
					3: "", //活动能力
					4: "", //急性疾病
					5: "", //认知状态
					6: "", //小腿围
					7: "", //上臂围
					8: "", //小腿围
					9: "", //生活方式
					10: "", //用药情况 
					11: "", //皮肤病变
					12: "", //每日正餐次数
					13: "", //蛋白质摄入
					14: "", //果蔬摄入
					15: "", //液体摄入
					16: "", //自主进食能力
					17: "", //自评健康
					18: "" //自评营养
					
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