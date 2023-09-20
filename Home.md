# AudioToolkit

AudioToolkit is a audio tool set to test audio record, play and acoustic etc on android platform.

## 1. 工程说明

AudioToolkit是音频工具集apk，apk主要包含3个界面对应工具集的三个模块

1. 基本音频功能测试：包含录音、播放、共享音频、oboe采集以及音频状态显示等，如下所示；

   ![img](https://github.com/arieshfut/AudioToolkit/blob/main/docs/imgs/%E5%9F%BA%E6%9C%AC%E5%8A%9F%E8%83%BD%E7%95%8C%E9%9D%A2.png)

2. 音频预研测试：存放音频调研或者预研的基本功能，比如alsa采集HDMI的调研；

3. 音频声学测试：存放音频声学相关测试流程或者功能，比如AEC测试的功能；


## 2. 使用说明

### 2.1 下载说明

 可直接下载apk [DownLoad](./docs/apk), 详细使用说明参见[AudioToolkit使用说明](./docs/apk/README.md)

### 2.2 使用说明
 
 打开apk选择对应的界面，进行测试和验证；

 常见使用场景：
 1. 采集系统音频数据
 
    1.1 采集音频数据：配置音频模式和录音参数，打开“是否录音”开关，点击开始测试，即可录音，录音文件路径见UI提示；
	
	1.2 开关3A算法：录音前切换“内置3A算法”只是将算法开关参数保存，等到录音启动时才会真的生效，是否生效见界面的内置3A状态。录音过程中切换“内置3A算法”，仅切换On或Off时才能有效，且选择后会立刻生效；
	
 2. 播放音频
 
    2.1 播放音频：设置播放音频参数，打开“播放音频”，点击开始测试即可，目前不支持播放数据手动选择路径，是使用的apk自带语料；
	
	2.2 同时采集和播放：设置好采集和播放音频参数后，打开“是否录音”和“播放音频”开关，点击开始测试，即可同时录音和播放；
	
 3. 采集播放与共享音频
 
    3.1 同时采集和共享音频：打开“是否录音”和“共享音频”开关，点击开始测试即可；

 4. 预研功能测试
 
     目前仅支持alsa采集功能，该功能在root系统版本中可通过alsa，针对特定的设备节点，采集对应格式的音频数据
	 
 5. 音频声学测试

     AEC测试和声学测试暂未实现，待后续补充功能。

## 3. 开发说明
* Android studio通过settings.gradle加载当前工程；
* 直接使用Android studio的debug功能进行调试；
* 编译生成的apk，安装到用户Android设备上；
* 打开apk选择对应的界面，进行测试和验证；

代码路径说明：
1. 基本UI布局：AudioToolkit\app\src\main\java\com\mindlinker\audiotools
2. 音频基本功能：AudioToolkit\app\src\main\java\com\mindlinker\audiotools\AudioModule
3. 音频预研功能：AudioToolkit\app\src\main\java\com\mindlinker\audiotools\PreResearch
4. 音频声学功能：AudioToolkit\app\src\main\java\com\mindlinker\audiotools\AcousticModule
5. Native C++模块：AudioToolkit\app\src\main\cpp




