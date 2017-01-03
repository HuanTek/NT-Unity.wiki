#Null Touch插件API说明

**说明：**
关于Null Touch动捕手套的接口说明。
提供给Null Touch动捕手套设备的开发者说明文档。包括设备的连接，状态检测，弯曲传感器数据、九轴传感器的校准和数据获取。震动电机调用接口，手部手指关节的物理交互控制函数。
左右手手势识别接口。


##设备连接与状态检测

说明：
幻境动捕设备的连接接口、读取弯曲传感器配置文件接口、设备在运行过程中的连接状态检测接口。

###  **Namespace**

> `NT_CSDK_API`

###  **Structs**  

>- `NT_STATE: 设备连接状态.`

###  **Enums**

>- `NT_CONN_STATE: 设备连接状态.`  
>- `NT_RET_STATE: SDK成功、失败定义.`  
>- `NT_FILE_OPERATE: 文件操作结果.`  
>- `NT_CONN_ERR_CODE: 连接错误代码定义.`   
>- `NT_EXCEPTIONS: 手套异常返回信息.`
>- `NT_TYPE: 请求数据类型.`
>- `NT_HAND: 区分左右手.`

###  **Static Functions**

>- `void LoadLibrary(): 加载DLL`
>- `NT_FILE_OPERATE NT_ReadFlexConfig(): 读取弯曲传感器配置文件.`
>- `NT_RET_STATE NT_GetState(): 获取设备的断开和连接状态.`
>- `NT_CONN_ERR_CODE NT_ConnectGlove(): 连接动捕设备.`
>- `NT_RET_STATE NT_Exit(): 关闭串口连接.`
>- `void FreeLibrary(): 卸载DLL.`

##数据获取与设置  

**说明：**
左右手指弯曲传感器数据传输接口，左右手九轴传感器数据传输接口。动捕手套震动电机配置接口。

###  **Namespace**

> `NT_CSDK_API`

###  **Structs**

>- `NT_QUATERNION: 四元数.`
>- `NT_VECTOR: 欧拉角.`
>- `NT_FINGERS: 弯曲传感器数据值.`
>- `NT_DATA: 数据接收.`
>- `NT_VBT_MOD: 振动模式参数调节.`

###  **Enums**

>- `NT_ERR_GETDATA: 获取数据时发生错误信息码返回.`
>- `NT_TYPE: 请求数据类型.`
>- `NT_MOTORS: 制定震动点击的枚举，可以制定多个电机,以相同的模式进行震动.`
>- `NT_HAND: 区分左右手.`
>
###  **Public Functions**

>- `void InitHand(): 初始化手部，设置手指起始角度`。
>- `void InitDefaultTouch(): 初始化默认碰撞器`
>- `void SetFingerRotate(NT_FINGERS fingers): 设置手指旋转`
>- `void RefreshMems(NT_DATA LeftData, NT_DATA RightData, Transform LeftController,Transform RightController): 设置九轴的初始朝向。手柄的位置信息.`
>- `void RefreshMems(NT_DATA LeftData, NT_DATA RightData): 设置九轴初始朝向.`
>- `void SetLeftMemsData(NT_DATA LeftData,Transform hand): 设置左手九轴传感器四元数数据到手部模型.`
>- `void SetRightMemsData(NT_DATA RightData, Transform hand): 设置右手九轴传感器四元数数据到手部模型.`
>- `Quaternion GetLeftMemsQuaternion(NT_DATA HandData): 获取校准后的左手四元数数据.`
>- `Quaternion GetRightMemsQuaternion(NT_DATA HandData): 获取校准后的右手四元数数据.`



###  **Static Functions**

>- `NT_ERR_GETDATA NT_GetData(NT_HAND hand, NT_TYPE type, ref NT_DATA data): 获取设备传输的传感器数据.`
>- `NT_RET_STATE NT_SetVibration(NT_HAND hand, NT_VBT_MOD vbt_mod): 震动电机`


##物理交互控制

**说明：**
手部关节的物理交互处理，碰撞事件处理。交互物体的抓取类型设置。

###Enums
>- `NT_TouchType: 碰撞的物理类型`
>- `NT_TouchAttachType: 碰撞体挂靠类型 `

###  **Public Functions**

>- `void Init(): 初始化方法，根据挂靠方案、物理碰撞方案，生成碰撞体`
>- `bool IsTouchEnterNull():判断碰撞进入事件是否为空`
>- `bool IsTouchStayNull():判断碰撞持续事件是否为空`
>- `bool IsTouchEndNull():判断碰撞离开事件是否为空`
>- `void CallTouchEnter(GameObject gameObject):调用碰撞进入事件`
>- `void CallTouchStay(GameObject gameObject):调用碰撞持续事件`
>- `void CallTouchEnd(GameObject gameObject):调用碰撞离开事件`


##手势识别

**说明：**
读取左手手势识别模型的参数。
输入弯曲传感器数据,实时计算手部姿态，返回识别到的手势编号信息。

###  **Namespace**

> `NT_Gest`

###Enums

>- `NT_GestureType: 手势类型`

###  **Public Functions**

>- `void LoadHandModel(): 加载手势模型`
>- `int RecongLeftGesture(float[] hand,int size,double error = 0.2f)： 识别左手手势`
>- `int RecongRightGesture(float[] hand, int size, double error = 0.2f): 识别右手手势`
>- `void InitGestureConfig():初始化手势配置信息 `
>- `void Init(): 初始化`
>- `void GestureUpdate(): 更新手势状态`
>- `void ResetGestureDuring(float time): 重设手势检测时间间隔`