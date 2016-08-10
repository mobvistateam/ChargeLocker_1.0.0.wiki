#1.产品功能介绍
1）当用户插入电源或充电状态下点击电源开关，显示充电锁页面  
2）当用户处于未充电状态，不展示充电锁  
3）开发者调用了初始化后，插拔电源自动开启充电锁  
4）开发者调用startLock后，如果在充电状态下，立即展示充电锁  
5）开发者调用stopLock后，关闭充电锁

#2.集成步骤
##2.1集成准备
###2.1.1申请账号
开发者从MobVista运营人员获取到账号、密码后，登录M系统后台 http://mmonetization.com/user/login申请账号
###2.1.2获取AppKey
开发者每个账号都有对应的API Key，请求广告时需要用到该参数，它可以从M系统后台获取。 登录M系统后台，在AD Unit -> App界面，可以查看到该账号的API Key
###2.1.3获取AppID
开发者每创建一个应用后，系统会自动生成App id，可在AD Unit -> App界面查看到已创建的应用以及对应的App id
###2.1.4获取UnitID
开发者每创建一个广告位后，系统会自动生成Unit id，可在AD Unit -> AD Unit界面查看到已创建的广告位以及对应的Unit id

##3基本功能集成
###3.1添加jar包
从Mobvsita运营获取locker_loker.jar包  把该jar包添加到应用libs文件夹下
###3.2配置清单文件
####3.2.1清单文件中添加以下权限
    <uses-permission android:name="com.android.launcher.permission.INSTALL_SHORTCUT" />
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.ACCESS_MOCK_LOCATION" />
    <!-- These permissions are strongly recommended and will result in higher performance -->
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
####3.2.2清单文件Application的节点添加以下代码

        <meta-data
            android:name="com.google.android.gms.version"
            android:value="@integer/google_play_services_version" />
            
        <activity
            android:name="com.mobvista.msdk.locker.activity.LockerActivity"
            android:clearTaskOnLaunch="true"
            android:exported="false"
            android:launchMode="singleTask"
            android:screenOrientation="portrait"
            android:theme="@style/Theme.Swipe.Back" >
        </activity>

        <service android:name="com.mobvista.msdk.locker.service.LockService" />

        <receiver android:name="com.mobvista.msdk.locker.receiver.BatteryStatusReceiver" >
            <intent-filter>
                <action android:name="android.intent.action.ACTION_POWER_CONNECTED" />
                <action android:name="android.intent.action.ACTION_POWER_DISCONNECTED" />
            </intent-filter>
        </receiver>
####3.2.2.1如果需要集成AdMode广告 则清单文件Application的节点下添加以下代码 否则不需要添加以下代码
        <meta-data
            android:name="com.google.android.gms.version"
            android:value="@integer/google_play_services_version" />
        <activity
            android:name="com.google.android.gms.ads.AdActivity"
            android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|smallestScreenSize|screenSize"
            android:theme="@android:style/Theme.Translucent" />

    
##3.3在Application的onCreate进行初始化

		BatteryLock lock = BatteryLockFactory.createBattryLock();
		Map<String, Object> map = lock.getLockConfigurationMap(
				"24282",//AppId
				"7c22942b749fe6a6e361b675e96b3ee9", //AppKey
				"493",//UnitId
				BatteryLockConstans.LAYOUT_VERTICAL_SLIDE//广告滑动方向（竖向和横向）
				);
				
		/******此部分代码用户可选 根据实际情况设置******/
		//设置充电锁页面背景颜色
		map.put(BatteryLockConstans.LOCKER_MAIN_BG_COLOR, R.color.violet);
		//设置Intall按钮的背景资源id
		map.put(BatteryLockConstans.LOCKER_ADVIEW_ADCALL_BG_ID, R.color.violet);
		//水平滑动时，指示器选中状态的背景资源id
		map.put(BatteryLockConstans.LOCKER_ADVIEW_HORIZONTAL_INDICATOR_SEL_ID, R.color.violet);
		//水平滑动时，指示器未选中状态的背景资源id
		map.put(BatteryLockConstans.LOCKER_ADVIEW_HORIZONTAL_INDICATOR_NOR_ID, R.color.violet);
		//广告title部分的背景资源id
		map.put(BatteryLockConstans.LOCKER_ADVIEW_TITLE_BG_ID, R.color.violet);
		/******此部分代码可选 用户根据实际情况设置******/
		
		lock.init(map, this);
		
##3.4打开充电锁 如果在充电状态下，立即展示充电锁
BatteryLock lock = BatteryLockFactory.createBattryLock();
		lock.startLocker(this);  
		
##3.5关闭充电锁
BatteryLock lock = BatteryLockFactory.createBattryLock();
		lock.stopLocker(this);

##3.6混淆 在混淆文件中添加以下代码

-keepattributes Signature   
-keepattributes *Annotation*   
-keep class com.locker.** {*;}
-keep interface com.locker.** {*; }  
-keep class android.support.v4.** { *; }  
-dontwarn com.locker.**   
-keep class **.R$* { public static final int locker*; }
