	//移动手机号校验
	function checkTelNum(value) {
		//移动号码校验
		var orignalValue = value.replace(/-/g, "");
		/**
		 * 手机号码:
		 * 13[0-9], 14[5,7], 15[0, 1, 2, 3, 5, 6, 7, 8, 9], 17[6, 7, 8], 18[0-9], 170[0-9]
		 * 移动号段: 134,135,136,137,138,139,150,151,152,157,158,159,182,183,184,187,188,147,178,1705
		 * 联通号段: 130,131,132,155,156,185,186,145,176,1709
		 * 电信号段: 133,153,180,181,189,177,1700
		 * var pattern_chnel = /(^1(3[4-9]|5[012789]|8[23478])\d{8}$)|(^1705\d{7}$)/;
		 *  if(!pattern_chnel.test(orignalValue)){//非移动手机号码
			* 	  return 2;
			*  }
		 */
		var pattern_chnel = /(^1(3[4-9]|5[012789]|8[23478])\d{8}$)|(^1705\d{7}$)/;
			 if(!pattern_chnel.test(orignalValue)){//非移动手机号码
			 return 2;
		  }
		/*var pattern_chnel = /(^1\d{10}$)/;
		if (!pattern_chnel.test(orignalValue)) {//非移动手机号码
			return 2;
		}*/
	}

[Go To Home](https://github.com/Ryan1985/PrivateUsefulThings/wiki)