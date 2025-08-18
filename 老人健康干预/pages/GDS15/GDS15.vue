<template>
	<view class="content">
		<view class="page-name">抑郁症GDS-15量表</view>
		<form @submit="onSubmit">


			<view class="question-wrap">
				<view class="question-title">1.对生活满意(否得1分，是得0分)</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="1" />
				</view>
			</view>


			<view class="question-wrap">
				<view class="question-title">2.放弃活动和兴趣(是得1分，否得0分)</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="2" />
				</view>
			</view>


			<view class="question-wrap">
				<view class="question-title">3.感觉生活空虚(是得1分，否得0分)</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="3" />
				</view>
			</view>


			<view class="question-wrap">
				<view class="question-title">4.经常感到无聊(是得1分，否得0分)</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="4" />
				</view>
			</view>


			<view class="question-wrap">
				<view class="question-title">5.对未来充满希望(否得1分，是得0分)</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="5" />
				</view>
			</view>


			<view class="question-wrap">
				<view class="question-title">6.被烦恼困扰(是得1分，否得0分)</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="6" />
				</view>
			</view>


			<view class="question-wrap">
				<view class="question-title">7.感到快乐(否得1分，是得0分)</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="7" />
				</view>
			</view>


			<view class="question-wrap">
				<view class="question-title">8.害怕不好的事情发生(是得1分，否得0分)</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="8" />
				</view>
			</view>


			<view class="question-wrap">
				<view class="question-title">9.感到幸福(否得1分，是得0分)</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="9" />
				</view>
			</view>


			<view class="question-wrap">
				<view class="question-title">10.感到无助(是得1分，否得0分)</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="10" />
				</view>
			</view>


			<view class="question-wrap">
				<view class="question-title">11.容易坐立不安(是得1分，否得0分)</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="11" />
				</view>
			</view>


			<view class="question-wrap">
				<view class="question-title">12.宁愿待在家里不愿外出(是得1分，否得0分)</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="12" />
				</view>
			</view>


			<view class="question-wrap">
				<view class="question-title">13.对未来担忧(是得1分，否得0分)</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="13" />
				</view>
			</view>


			<view class="question-wrap">
				<view class="question-title">14.记忆力明显变差(是得1分，否得0分)</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="14" />
				</view>
			</view>


			<view class="question-wrap">
				<view class="question-title">15.活着很有意义(否得1分，是得0分)</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="15" />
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
					1: "", //对生活满意
					2: "", //放弃活动和兴趣
					3: "", //感觉生活空虚
					4: "", //经常感到无聊
					5: "", //对未来充满希望
					6: "", //被烦恼困扰
					7: "", //感到快乐
					8: "", //害怕不好的事情发生
					9: "", //感到幸福
					10: "", //感到无助 
					11: "", //容易坐立不安
					12: "", //宁愿待在家里不愿外出
					13: "", //对未来担忧
					14: "", //记忆力明显变差
					15: "" //活着很有意义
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