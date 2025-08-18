<template>
	<view class="content">
		<view class="page-name">老年人自主生活能力评估表</view>
		<form @submit="onSubmit">


			<view class="question-wrap">
				<view class="question-title">1.进食（独立完成取食、使用餐具、吞咽，无需帮助分值1分，需辅助餐具（如防滑垫）或少量帮助（如切食物）分值2分，需喂食或完全依赖他人分值3分）
				</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="1" />
				</view>
			</view>



			<view class="question-wrap">
				<view class="question-title">2.穿衣（独立完成选择衣物、穿脱（包括系扣/拉链/鞋带）分值1分，需部分帮助（如穿袜子）分值2分，完全依赖他人穿衣分值3分）</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="2" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">3.梳洗（独立完成洗脸、刷牙、梳头、剃须（男性）或盘发（女性）分值1分，需提醒或辅助工具（如电动牙刷）分值2分，完全依赖他人分值3分）</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="3" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">4.上厕所（独立完成如厕、清洁、整理衣物分值1分，需辅助（如搀扶起身、提醒时间）分值2分，完全依赖他人或使用尿布分值3分）</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="4" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">5.行走室内（独立行走或使用助行器（如拐杖）移动≥10米分值1分，需搀扶或轮椅辅助分值2分，完全卧床无法移动分值3分）</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="5" />
				</view>

			</view>

			<view class="question-wrap">
				<view class="question-title">6.洗澡（独立完成进出浴室、调节水温、擦洗全身分值1分，需他人准备物品或部分擦洗分值2分，完全依赖他人洗澡分值3分）</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="6" />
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
					1: "", //进食
					2: "", //穿衣
					3: "", //梳洗
					4: "", //上厕所
					5: "", //行走室内
					6: "" //洗澡
				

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