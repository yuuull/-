<template>
	<view class="content">
		<view class="page-name">个人生物和社会信息采集表</view>
		<form @submit="onSubmit">
			<view class="question-wrap">
				<view class="question-title">1.姓名</view>
				<view class="question-con">
					<input type="text" placeholder="请输入姓名..." class="input-text" name="username" v-model="message.username"/>
				</view>
			</view>
			
			<view class="question-wrap">
				<view class="question-title">2.身份证号</view>
				<view class="question-con">
					<input type="text" placeholder="请输入身份证号..." class="input-text" name="ID" />
				</view>
			</view>
			
			<view class="question-wrap">
				<view class="question-title">3.性别</view>
				<view class="question-con">
					<radio-group name="gender">
						<radio value="0">男</radio>
						<radio value="1">女</radio>
					</radio-group>
				</view>
			</view>
			
			<view class="question-wrap">
				<view class="question-title">4.年龄</view>
				<view class="question-con">
					<input type="text" placeholder="请输入年龄..." class="input-text" name="age"/>
				</view>
			</view>
			
			<view class="question-wrap">
				<view class="question-title">5.身高</view>
				<view class="question-con">
					<input type="text" placeholder="请输入身高..." class="input-text" name="height"/>
				</view>
			</view>
			
			<view class="question-wrap">
				<view class="question-title">6.体重</view>
				<view class="question-con">
					<input type="text" placeholder="请输入体重..." class="input-text" name="weight"/>
				</view>
			</view>
			
			<view class="question-wrap">
				<view class="question-title">7.民族</view>
				<view class="question-con">
					<picker :range="nationalityArr" name="nationality" :value="message.nationality" @change="nationalityChange">
						<view>
							点击选择民族：{{nationalityArr[message.nationality]}}
						</view>
					</picker>
				</view>
			</view>
			
			<view class="question-wrap">
				<view class="question-title">8.学历</view>
				<view class="question-con">
					<picker :range="educationBackgroundyArr" name="educationBackground" :value="message.educationBackground" @change="educationBackgroundChange">
						<view>
							点击选择学历：{{educationBackgroundyArr[message.educationBackground]}}
						</view>
					</picker>
				</view>
			</view>
			
			<view class="question-wrap">
				<view class="question-title">9.居住地</view>
				<view class="question-con">
					<input type="text" placeholder="请输入居住地..." class="input-text" name="age"/>
				</view>
			</view>
			
			<view class="question-wrap">
				<view class="question-title">10.长期居住地</view>
				<view class="question-con">
					<picker :range="permanentResidenceArr" name="permanentResidence" :value="message.permanentResidence" @change="permanentResidenceChange">
						<view>
							点击选择长期居住地类型：{{permanentResidenceArr[message.permanentResidence]}}
						</view>
					</picker>
				</view>
			</view>
			
			<view class="question-wrap">
				<view class="question-title">11.现住地类型</view>
				<view class="question-con">
					<picker :range="residenceTypeArr" name="residenceType" :value="message.residenceType" @change="residenceTypeChange">
						<view>
							点击选择现住地类型：{{residenceTypeArr[message.residenceType]}}
						</view>
					</picker>
				</view>
			</view>
			
			<view class="question-wrap">
				<view class="question-title">12.退休前职业</view>
				<view class="question-con">
					<picker :range="occupationArr" name="occupation" :value="message.occupation" @change="occupationChange">
						<view>
							点击选择退休前职业：{{occupationArr[message.occupation]}}
						</view>
					</picker>
				</view>
			</view>
			
			<view class="question-wrap">
				<view class="question-title">13.去年总收入区间</view>
				<view class="question-con">
					<picker :range="incomeRangeArr" name="incomeRange" :value="message.incomeRange" @change="incomeRangeChange">
						<view>
							点击选择收入区间：{{incomeRangeArr[message.incomeRange]}}
						</view>
					</picker>
				</view>
			</view>
			
			<view class="question-wrap">
				<view class="question-title">14.宗教信仰</view>
				<view class="question-con">
					<picker :range="religiousArr" name="religious" :value="message.religious" @change="religiousChange">
						<view>
							点击选择宗教信仰：{{religiousArr[message.religious]}}
						</view>
					</picker>
				</view>
			</view>
			
			<view class="question-wrap">
				<view class="question-title">15.户口类型</view>
				<view class="question-con">
					<picker :range="hukouTypeArr" name="hukouType" :value="message.hukouType" @change="hukouTypeChange">
						<view>
							点击选择户口类型：{{hukouTypeArr[message.hukouType]}}
						</view>
					</picker>
				</view>
			</view>
			
			<view class="question-wrap">
				<view class="question-title">16.婚姻状态</view>
				<view class="question-con">
					<picker :range="maritalStatusArr" name="maritalStatus" :value="message.maritalStatus" @change="maritalStatusChange">
						<view>
							点击选择婚姻状态：{{maritalStatusArr[message.maritalStatus]}}
						</view>
					</picker>
				</view>
			</view>
			
			<view class="question-wrap">
				<view class="question-title">17.参保社会养老保险种类</view>
				<view class="question-con">
					<picker :range="insuranceArr" name="insurance" :value="message.insurance" @change="insuranceChange">
						<view>
							点击选择参保社会养老保险种类：{{insuranceArr[message.insurance]}}
						</view>
					</picker>
				</view>
			</view>
			
			<view class="question-wrap">
				<view class="question-title">18.参保社会养老保险种类</view>
				<view class="question-con">
					<picker :range="medicalInsuranceArr" name="medicalInsurance" :value="message.medicalInsurance" @change="medicalInsuranceChange">
						<view>
							点击选择参保社会养老保险种类：{{medicalInsuranceArr[message.medicalInsurance]}}
						</view>
					</picker>
				</view>
			</view>
			<view >
				<button form-type="submit" type="primary">提交</button>
			</view>
		</form>

	</view>
</template>


<script>
	export default {
		data() {
			return {
				message:{
					username:"",//姓名
					ID:"",//身份证号
					gender:"",//性别 
					age:"",//年龄
					height:"",//身高
					weight:"",//体重 
					nationality:"",//民族 
					educationBackground:"",// 学历
					residence:"",//居住地
					permanentResidence:"",//长期居住地 
					residenceType:"",//现住地类型
					occupation:"",//退休前职业
					incomeRange:"",//收入区间
					religious:"",//宗教信仰
					hukouType:"",//户口类型
					maritalStatus:"",//婚姻状态	
					insurance:"",//参保社会养老保险种类
					medicalInsurance:""//社会医疗保险
				},
				nationalityArr:["汉族","蒙古族","回族","藏族","维吾尔族","苗族","彝族","壮族","布依族","朝鲜族","满族","侗族","瑶族","白族","土家族","哈尼族","哈萨克族","傣族","黎族","傈僳族","佤族","畲族","高山族","拉祜族","水族","东乡族","纳西族","景颇族","柯尔克孜族","土族","达斡尔族","仫佬族","羌族","布朗族","撒拉族","毛南族","仡佬族","锡伯族","阿昌族","普米族","塔吉克族","怒族","乌孜别克族","俄罗斯族","鄂温克族","德昂族","保安族","裕固族","京族","塔塔尔族","独龙族","鄂伦春族","赫哲族","门巴族","珞巴族","基诺族"],
				educationBackgroundyArr:["未接受正规教育","文盲","小学","初中","高中/中专/技校","大专或以上"],
				residenceTypeArr:["城或镇中心区","城乡或镇乡结合区","农村","特殊区域"],
				permanentResidenceArr:["城市社区","农村自有住宅","养老机构","与子女/孙辈同住","牧区流动性住所","宗教场所附属居所","其他"],
				occupationArr:["党政机关/事业单位人员","企业管理者/职业经理人","专业技术人员","商业/服务业从业人员","工人/技术工人","农林牧渔从业者","自由职业/个体经营者","军人/警察/消防员","文化艺术工作者","家庭主妇/主夫","从未正式工作"],
				incomeRangeArr:["2000元以下","2000-5000元","5000-10000元","10000-20000元","20000-30000元","30000元以上"],
				religiousArr:["佛教","道教","伊斯兰教","天主教","基督教","其他"],
				hukouTypeArr:["农业户口","非农业户口","统一居民户口","没有户口"],
				maritalStatusArr:["已婚且配偶健在","丧偶","离异","未婚（从未结婚）"],
				insuranceArr:["政府机关/事业单位养老保险","企业职工养老保险","城镇居民养老保险","新型农村居民社会养老保险（新农保）","城乡居民养老保险","其他"],
				medicalInsuranceArr:["城镇职工医疗保险（医保）","城乡居民医疗保险（合并城镇居民和新型农村合作医疗保险）","城镇居民医疗保险","新型农村合作医疗保险","公费医疗","其他"]
			}
		},
		onLoad() {

		},
		methods: {
			onSubmit(e){
				console.log(e);
			},
			nationalityChange(e){
				this.message.nationality=e.detail.value
			},
			educationBackgroundChange(e){
				this.message.educationBackground=e.detail.value
			},
			residenceTypeChange(e){
				this.message.residenceType=e.detail.value
			},
			permanentResidenceChange(e){
				this.message.permanentResidence=e.detail.value
			},
			occupationChange(e){
				this.message.occupation=e.detail.value
			},
			incomeRangeChange(e){
				this.message.incomeRange=e.detail.value
			},
			religiousChange(e){
				this.message.religious=e.detail.value
			},
			hukouTypeChange(e){
				this.message.hukouType=e.detail.value
			},
			maritalStatusChange(e){
				this.message.maritalStatus=e.detail.value
			},
			insuranceChange(e){
				this.message.insurance=e.detail.value
			},
			medicalInsuranceChange(e){
				this.message.medicalInsurance=e.detail.value
			}
		}
	}
</script>

<style>
	.content {
		margin:20rpx;

	}
	.page-name{
		font-size: 36rpx;
		line-height: 2;
		text-align: center;
	}
	
	.question-wrap{
		margin:20rpx 0;
	}
	
	.question-title{
		font-size:28rpx;
	}
	.question-con{
		margin-left:20rpx;
	}
	.input-text{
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
