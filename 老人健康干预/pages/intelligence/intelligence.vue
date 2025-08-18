<template>
	<view class="content">
		<view class="page-name">简易智力状态检查表</view>
		<form @submit="onSubmit">
			<view class="question-wrap">
				<view class="question-title">1.时间定向(每项正确得一分，错误得零分)</view>
				<view class="question-con">
					<input type="text" placeholder="现在是哪一年？(请输入得分)..." class="input-text" name="1" />
				</view>
				<view class="question-con">
					<input type="text" placeholder="哪个季节？(请输入得分)..." class="input-text" name="2" />
				</view>
				<view class="question-con">
					<input type="text" placeholder="几月份？(请输入得分)..." class="input-text" name="3" />
				</view>
				<view class="question-con">
					<input type="text" placeholder="今天是几号？(请输入得分)..." class="input-text" name="4" />
				</view>
				<view class="question-con">
					<input type="text" placeholder="星期几？(请输入得分)..." class="input-text" name="5" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">2.地点定向(每项正确得一分，错误得零分)</view>
				<view class="question-con">
					<input type="text" placeholder="我们现在在哪个国家或地区？(请输入得分)..." class="input-text" name="6" />
				</view>
				<view class="question-con">
					<input type="text" placeholder="哪个省份？(请输入得分)..." class="input-text" name="7" />
				</view>
				<view class="question-con">
					<input type="text" placeholder="哪个城市？(请输入得分)..." class="input-text" name="8" />
				</view>
				<view class="question-con">
					<input type="text" placeholder="这里是哪条街道/社区？(请输入得分)..." class="input-text" name="9" />
				</view>
				<view class="question-con">
					<input type="text" placeholder="这是几楼/什么医院？(请输入得分)..." class="input-text" name="10" />
				</view>
			</view>


			<view class="question-wrap">
				<view class="question-title">3.即刻记忆(每项正确得一分，错误得零分)</view>
				<view class="question-con">
					<input type="text" placeholder="复述以下3个词（如“皮球、国旗、树木”），重复至受试者记住(请输入得分)..." class="input-text"
						name="11" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">4.延时记忆(每项正确得一分，错误得零分)</view>
				<view class="question-con">
					<input type="text" placeholder="5分钟后再次回忆上述3个词(请输入得分)..." class="input-text" name="12" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">5.连续减7(每项正确得一分，错误得零分)</view>
				<view class="question-con">
					<input type="text" placeholder="从100开始连续减7（100→93→86→79→72），共5次(请输入得分)..." class="input-text"
						name="13" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">6.命名(每项正确得一分，错误得零分)</view>
				<view class="question-con">
					<input type="text" placeholder="这是什么？（展示铅笔）(请输入得分)..." class="input-text" name="14" />
				</view>
				<view class="question-con">
					<input type="text" placeholder="这是什么？（展示手表）(请输入得分)..." class="input-text" name="15" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">7.复述句子(每项正确得一分，错误得零分)</view>
				<view class="question-con">
					<input type="text" placeholder="请复述：“如果而且但是”(请输入得分)..." class="input-text" name="16" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">8.阅读理解(每项正确得一分，错误得零分)</view>
				<view class="question-con">
					<input type="text" placeholder="请按卡片指示做：“闭上你的眼睛”(请输入得分)..." class="input-text" name="17" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">9.书写能力(每项正确得一分，错误得零分)</view>
				<view class="question-con">
					<input type="text" placeholder="请写一句完整的句子（需包含主语、谓语）(请输入得分)..." class="input-text" name="18" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">10.图形模仿(每项正确得一分，错误得零分)</view>
				<view class="question-con">
					<input type="text" placeholder="请临摹此交叉五边形（允许轻微误差）(请输入得分)..." class="input-text" name="19" />
				</view>
			</view>


			<view class="question-wrap">
				<view class="question-title">11.画钟试验(每项正确得一分，错误得零分)</view>
				<view class="question-con">
					<input type="text" placeholder="请画一个钟表，标出时间“11点10分”(请输入得分)..." class="input-text" name="20" />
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
					1: "", //年份
					2: "", //季节
					3: "", //月份
					4: "", //日期
					5: "", //星期
					6: "", //地区
					7: "", //省份
					8: "", //城市
					9: "", //街道/社区
					10: "", //楼层/医院 
					11: "", //即刻记忆
					12: "", //延时记忆
					13: "", //连续减7
					14: "", //命名1
					15: "", //命名2
					16: "", //复述句子
					17: "", //阅读理解
					18: "", //书写能力
					19: "", //图形模仿
					20: "" //画钟试验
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