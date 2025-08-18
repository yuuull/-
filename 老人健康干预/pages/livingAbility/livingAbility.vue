<template>
	<view class="content">
		<view class="page-name">老年人自主生活能力评估表</view>
		<form @submit="onSubmit">


			<view class="question-wrap">
				<view class="question-title">1.进食（独立完成（无辅助工具或帮助）（分值范围10分），需部分帮助（如切食物、摆盘）（分值范围5分），全依赖他人（分值范围0分））</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="" />
				</view>
			</view>



			<view class="question-wrap">
				<view class="question-title">2.洗澡（独立完成（包括进出浴缸、擦洗身体）（分值范围5分），需他人帮助（分值范围0分））</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">3.个人卫生（独立完成洗脸、刷牙、梳头等（分值范围5分），需他人帮助（分值范围0分））</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">4.穿衣（独立完成（包括系扣子、拉拉链）（分值范围10分），需部分帮助（穿鞋袜）（分值范围5分），完全依赖他人（分值范围0分））</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">5.大便控制（完全自主控制，无失禁（分值范围10分），偶有失禁（每周＜1次）（分值范围5分），完全失禁或需他人处理（分值范围0分））</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="" />
				</view>

			</view>

			<view class="question-wrap">
				<view class="question-title">6.小便控制（完全自主控制，无失禁（分值范围10分），偶有失禁（每周＜1次）（分值范围5分），完全失禁或需他人处理（分值范围0分））</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">7.如厕（独立完成（包括擦拭、穿脱衣裤、使用便盆）（分值范围10分），需部分帮助（如扶稳身体）（分值范围5分），完全依赖他人（分值范围0分））
				</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">
					8.床椅转移（独立完成（包括使用轮椅或助行器）（分值范围15分），需部分帮助（如搀扶或口头指导）（分值范围10分，需两人帮助或使用机械辅助（分值范围5分），完全无法移动（分值范围0分））</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">
					9.平地行走（≥45米）（独立完成（可使用助行器）（分值范围15分），需部分帮助（如搀扶）（分值范围10分），仅能轮椅移动（分值范围5分），完全依赖他人（分值范围0分））</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="" />
				</view>

			</view>

			<view class="question-wrap">
				<view class="question-title">10.上下楼梯（独立完成（可使用扶手或辅助工具））（分值范围10分），需部分帮助（如搀扶或口头指导），无法完成（分值范围0分））</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="" />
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
					2: "", //洗澡
					3: "", //个人卫生
					4: "", //穿衣
					5: "", //大便控制
					6: "", //小便控制
					7: "", //如厕
					8: "", //床椅转移
					9: "", //平地行走
					10: "" //上下楼梯 
				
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