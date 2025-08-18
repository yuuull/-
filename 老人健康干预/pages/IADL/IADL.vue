<template>
	<view class="content">
		<view class="page-name">工具性日常生活量表</view>
		<form @submit="onSubmit">

			<view class="question-wrap">
				<view class="question-title">1.购物（独立规划清单、完成采购、支付及搬运分值1分，需陪同但自主选择商品分值2分，仅能完成部分环节（如在线下单）分值3分，完全依赖他人分值4分）
				</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="1" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">2.做饭（独立完成备菜、烹饪、清洁厨房分值1分，需简化流程（如使用半成品）分值2分，需他人监督安全（如关火）分值3分，无法参与烹饪分值4分）
				</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="2" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">3.家务管理（独立完成清洁、整理、垃圾分类分值1分，仅完成轻度家务（如叠被子）分值2分，需工具辅助（如扫地机器人）分值3分，完全依赖他人分值4分）
				</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="3" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">4.洗衣（独立操作洗衣机、晾晒、收纳分值1分吗，需帮助操作设备或分拣衣物分值2分，仅能手洗小件物品分值3分，完全由他人代劳分值4分）</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="4" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">5.使用交通工具（独立乘坐公交/地铁/出租车或自驾分值1分，需规划路线或陪同乘车分值2分，仅能使用社区接驳车分值3分，完全依赖他人接送分值4分）
				</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="5" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">6.财务管理（独立管理收支、存取款、使用移动支付分值1分，需协助核对账单分值2分，仅能保管小额现金分值3分，完全无法管理财务分值4分）</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="6" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">7.药物管理（自主按医嘱服药（包括分药、记录用药时间）分值1分，需用药盒辅助记忆分值2分，需他人提醒剂量分值3分，完全依赖他人给药分值4分）
				</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="7" />
				</view>
			</view>

			<view class="question-wrap">
				<view class="question-title">8.通讯（打电话）（独立拨号、接听、处理来电信息分值1分，需预存号码或使用语音助手分值2分，仅能接听熟人电话分值3分，无法使用电话分值4分）
				</view>
				<view class="question-con">
					<input type="text" placeholder="请输入得分..." class="input-text" name="8" />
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
					1: "", //购物
					2: "", //做饭
					3: "", //家务管理
					4: "", //洗衣
					5: "", //使用交通工具
					6: "", //财务管理
					7: "", //药物管理
					8: "" //通讯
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