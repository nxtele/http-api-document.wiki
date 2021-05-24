**前言**  
本文为您介绍了NXphone-SDK的功能说明以及参数和返回值描述。  

**SDK使用**  
NXphone-SDK的项目已开源至Sonatype中央仓库，您可在配置文件中添加jar包依赖如下所示。  
Username和Password是您调用NXphone-SDK的账密，可以在牛信云平台生成和管理；  

引入工程配置  
- 主工程gradle 配置  
`
maven { url 'https://repo1.maven.org/maven2/' }
`  
- app工程gradle配置  
`
implementation 'com.nxcloud.nxphone:sips:0.0.19'
`  
- Module模块enable dataBinding
```
android {
    ...
    dataBinding {
        enabled = true
    }
    ...
}
```

**软件架构**  
sip基础上集成开发SDK。  
<br><br>

**软功能使用(NxcallSdkUtil)**   
- 调用方法  
1）获取NxcallUtil实例。NxcallSdkUtil.getInstance(Context context)  
2）设置nxcall电话监听（非必须）。NxcallSdkUtil.setNxcallListener(NxcallListener nxcallListener)  
3）初始化（必须初始化，只能初始化一次）。NxcallSdkUtil.init(Activity activity, View view, Chronometer mChronometer)  
4）登录账户。boolean nxLogin(String username, String password)  
5）测速登录。boolean nxPreLogin(String username, String password)  
6）拨打号码。int nxcall(String number, String orderid)  
7）销毁。void onDestroy()  

- 参数说明  
  1）获取NxcallUtil实例  

|参数名|必选|类型|说明|
|:----     |:---|:----- |-----              |
|context    |是  |Context |   界面activity的引用   |  
<br>
　　2）设置nxcall电话监听  

|参数名|必选|类型|说明|
|:----     |:---|:----- |-----              |
|nxcallListener    |是  |NxcallListener |   无   |  
<br>
　　3）init初始化  

|参数名|必选|类型|说明|
|:----     |:---|:----- |-----              |
|activity   |是  |Activity  |   无   |
|view |否  |View |   悬浮窗口view，可null   |
|mChronometer |否  |Chronometer|   悬浮窗口时间显示控件，可null   |  
<br>
　　4）登录账户  

|参数名|必选|类型|说明|
|:----     |:---|:----- |-----              |
|username |是  |String  |   账户  |
|password |是  |String |   密码   |  
<br>
　　5）测速登录  

|参数名|必选|类型|说明|
|:----     |:---|:----- |-----              |
|username |是  |String  |   账户  |
|password |是  |String |   密码   |  
<br>
　　6）拨打号码  

|参数名|必选|类型|说明|
|:----     |:---|:----- |-----              |
|number |是  |String  |   拨打号码，如果为空，自动跳转输入号码界面；如果不为空直接拨号  |
|orderid |否  |String |   订单ID，客户自定义，用以识别队列；若为空则会自动生成   |  

返回值  
`
返回NxcallStateCode，具体状态码下面列出
`  
<br>
　　7）销毁  

|参数名|必选|类型|说明|
|:----     |:---|:----- |-----              |
|无 |  |  |     |  
<br>  

- NxcallStateCode拨号状态对应返回值  

|返回值|说明|
|:----- |-----|
|1 |成功  |
|-1000 |未登录 |
|-1001 |SIP未连接  |
|-1002 |正在通话中  |
|-1003 |拨号码异常   |  
<br>

- 具体代码步骤示例  
1）初始化  
```
NxcallSdkUtil.getInstance(getApplicationContext())
            .setNxcallListener(this) 
.init(this, null, null);
```  
　　2）登录
```
NxcallSdkUtil.getInstance(getApplicationContext())
            .nxLogin("username", "password");
```  
　　3）拨打号码
```
NxcallSdkUtil.getInstance(getApplicationContext())
            .nxcall("number", "orderid");
```  
　　4）销毁  
```
NxcallSdkUtil.getInstance(getApplicationContext())
            .onDestroy();
```
