Welcome to the BabyOS wiki!

# 喂养说明

- 美食：     通用的功能模块
- 零食：     能被BOS消化的驱动代码
- 喂食方式：  

1. 发送代码至邮箱notrynohigh@outlook.com
2. 推送至https://github.com/notrynohigh/BabyOS
3. 推送至https://gitee.com/notrynohigh/BabyOS

------

# 驱动说明

驱动分为硬件接口和硬件无关两个部分。以SPI FLASH为例，硬件接口部分指SPI和CS引脚控制，硬件无关部分指SPI FLASH基于硬件接口之上实现的相关操作（休眠、唤醒、读、写、擦除等）。
这样分开是因为在实际项目中会涉及到一个MCU连接多个相同设备的场景，例如使用了2个SPIFLASH，那么这两个SPIFLASH设备的驱动可以共用硬件无关代码，只需要各自实现硬件接口部分代码即可。

```c
typedef struct bDriverInterface
{
    int (*init)(struct bDriverInterface *);
    int (*open)(void);
    int (*close)(void);
    int (*ctl)(uint8_t cmd, void *param);
    int (*write)(uint32_t addr, uint8_t *pbuf, uint16_t len);
    int (*read)(uint32_t addr, uint8_t *pbuf, uint16_t len);
    void *_private;
}bDriverInterface_t;
```

上述结构中，_private是给硬件接口和私有变量准备。
设备驱动的h文件中会有一个以Private_t结尾的结构体，这个结构体便是用来放硬件接口和私有变量的。

```c
typedef struct
{
    uint8_t (*pSPI_ReadWriteByte)(uint8_t);
    void (*pCS_Control)(uint8_t);
}bW25X_Private_t;
```

接下来就是如何将驱动的硬件无关部分和硬件接口部分结合成为一个完整的驱动。在b_driver.h有如下所示的宏便是来做这件事的：

```c
#define NEW_W25X_DRV(name, hal)         bW25X_Driver_t name = {.init = bW25X_Init,._private = &hal}
```

一个完整的SPI FLASH驱动是这样形成的：

```c
NEW_W25X_DRV(bW25X_Driver, bW25X_Private); //形成驱动bW25X_Driver
```

# 添加设备

将使用到的设备依次列在b_device_list.h，如下所示。

```C
B_DEVICE_REG(W25QXX, bW25X_Driver, "flash")    //添加flash设备
B_DEVICE_REG(SUART, SUART_Driver, "suart")     //添加串口设备
    //依次是： 设备   驱动接口   描述
```

# 使用说明

## 初始化部分

```C
bInit();  //最先调用此函数，这个函数里会依次调用设备列表中，驱动接口里面的初始化函数
```

## 电量检测

电量检测核心是 ADC 的测量，这部分及其依赖于硬件，所以 AD 转换获取电 压的函数需要用户提供。根据配置的检测间隔时间，每次测量采样 5 次，去掉最大最小再取平均值得到最 后的结果。

根据阈值更新电池状态，正常或者低电量。

```C
int bBatteryInit(pBatteryGetmV_t f);    //初始化指定获取电压函数
uint8_t bBatGetStatus(void);			//获取电量状态
uint16_t bBatGetVoltageValue(void); 	//获取电压值
```

  



## 错误管理

错误管理功能模块，当系统产生故障后将错误提交到错误管理，参数分为是 

故障码，故障产生的时间，处理相同故障的最小间隔时间，故障等级。 

处理相同故障最小间隔时间，举例说明，当电池电量低时，更换电池之前， 

每次检测电量都会判断为低电量，如果检测电量的周期是 1 分钟，处理相同故障 

最小间隔时间是 1 小时，处理故障的方式是上报服务器。这种情况下，低电量故 

障信息时每小时上报一次而不是每分钟。 

注册故障码至错误管理单元的 API 如下所示： 

*int bErrorRegist(uint8_t err,* 

*uint32_t utc,* 

*uint32_t interval,* 

*uint32_t level);* 

处理故障的方式，在初始化错误管理的时候指定： 

*int bErrorInit(pecb cb);* 

错误分了两个等级，等级 0 和等级 1。其区别说明如下： 

如果处理故障的方式是上报服务器。故障等级为 0 时，那么上报一次后则不 

再处理，直到下一次注册故障。如果故障等级为 1 时，上报服务器后，如果服务 

器没有回复，那么过了最小间隔时间后会再次上传。 

上报故障后服务器回复，则可以调用如下 API： 

*int bErrorAck(uint8_t e_no);* 

更多关于错误管理的 API 可以查看 b_mod_error.h



## 事件管理

防止全局变量满天飞，设计了这个事件管理功能模块。将某个特定事件需要 

执行的函数注册至事件管理，当事件发生后调用触发函数即可。 

首先定义一个事件实例： 

*bEVENT_INSTANCE(name)* 

通过如下函数注册事件，注册主要是为了将实例放入事件链表，注册是携带 

参数实例指针以及事件产生后的处理函数： 

*int bEventInit(bEventInstance_t \*pInstance,* 

*pEventHandler_t handler);* 

事件产生后调用如下函数： 

*int bEventTrigger(bEventInstance_t \*pInstance);*

## MODBUS

目前的 Modbus-rtu 协议 不是完整的，只是完成了 Modbus 主机协议的功能 

码 03 和 16。提供的 API 中，2 个字节的数据都是小端模式，更利于 MCU 的代码 

编写。

使用前先定义一个 Modbus 实例，定义实例是指定发送数据的函数以及回调 

函数，回调函数主要是处理从机设备的回复： 

*bMODBUS_INSTANCE(name, pSendData, pCallback)* 

读取从机寄存器数据，参数需要实例，从机地址，功能码，寄存器地址以及 

寄存器数量，具体 API 如下： 

*int bMB_ReadRegs(bModbusInstance_t \*pModbusInstance,* 

*uint8_t addr,* 

*uint8_t func,* 

*uint16_t reg,* 

*uint16_t num);* 

写从机寄存器，参数需要实例，从机地址，功能码，寄存器地址，寄存器 

数量，要写入寄存器的数据，具体 API 如下： 

*int bMB_WriteRegs(bModbusInstance_t \*pModbusInstance,* 

*uint8_t addr,* 

*uint8_t func,* 

*uint16_t reg,* 

*uint16_t num,* 

*uint16_t \*reg_value);* 

当 MCU 接收到从机回复后将数据提交给功能模块进行解析，当解析成功后 

会将解析后的结果传入回调，提交数据的 API 如下： 

*int bMB_FeedReceivedData(bModbusInstance_t \*pModbusInstance,* 

*uint8_t \*pbuf,* 

*uint16_t len);*

## 私有协议

私有协议格式：

| 头部 | 设备ID             | 长度(指令+参数)  | 指令  | 参数     | 校验  |
| ---- | ------------------ | ---------------- | ----- | -------- | ----- |
| 0XFE | 2Bytes或4Bytes可选 | 1Byte和2Byte可选 | 1Byte | 0~nBytes | 1Byte |

这部分的通用协议可配的部分在 b_config.h 里面进行配置。主要根据每次 

通信能发送的最长数据来选择长度字段的大小，根据一个网络内设备数量选择设 

备 ID 字段的大小。 

将收到的数据给协议模块解析，解析完成后执行分发函数，因此最开始需要 

指定分发函数和设备 ID： 

*int bProtocolRegist(bProtoID_t id, pdispatch f);* 

*int bProtocolParse(int no, uint8_t \*pbuf, bProtoLen_t len);* 

如果有数据需要按照协议发送，当前的协议模块只提供组包的功能，不执行 

发送，因此在调用组包时需要提供一个 buffer 给功能模块使用，最后由用户自 

行发送 buffer 里面的数据。 

*int bProtocolPack(int no,* 

*uint8_t cmd,* 

*uint8_t \*param,* 

*bProtoLen_t param_size,* 

*uint8_t \*pbuf);*

## 数据存取

数据存储功能模块，暂时提供了 2 种场景： 

第一种场景（sda）：依靠时间存储相同大小的数据，例如每小时存储 20 

个字节，存储 1 年。这种情况下会根据时间计算每个时间点存储的地址。 

第二种场景(sdb)：在一块最小擦除单位存放一笔数据。存储时会额外加上 

校验，读取时会判断校验。 

首先定义实例： 

SDA 需要指定存储的间隔时间，总时间，每次存储的数据大小以及起始地址 

和最小擦除单位，设备号。根据上面场景介绍举例，间隔时间是 3600s,总时间 

是（366 * 24 * 60 * 60）s： 

*bSDA_INSTANCE(name,* 

*_time_interval,* 

*_total_time,* 

*_data_size,* 

*_fbase_addr, _fsector_size, _dev_no)* 

SDA 是依赖于时间的，所以提供的 API 都是基于时间： 

*int bSDA_Write(bSDA_Instance_t \*pSDA_Instance,* 

*uint32_t utc,* 

*uint8_t \*pbuf);* 

*int bSDA_Read(bSDA_Instance_t \*pSDA_Instance,* 

*uint32_t utc,* 

*uint8_t \*pbuf);* 

*int bSDA_TimeChanged(bSDA_Instance_t \*pSDA_Instance,* 

*uint32_t o_utc,* 

*uint32_t n_utc);* 

SDB 需要指定存储地址，存储数据大小以及设备号： 

*bSDB_INSTANCE(name, addr, _usize, _dev_no)* 

SDB 提供的是读写 API，当读取的数据校验不正确时返回-1 

*int bSDB_Write(bSDB_Instance_t \*pSDB_Instance, uint8_t \*pbuf);* 

*int bSDB_Read(bSDB_Instance_t \*pSDB_Instance, uint8_t \*pbuf);*

## 异步发送管理

```C
int bAsyntxRegist(pSendBytes f, uint32_t timeout_ms);
int bAsyntxRequest(int no, uint8_t *pbuf, uint16_t size, uint8_t flag);
int bAsyntxCplCallback(int no);
```

## UTC转换

UTC 时间时比较常用的，代码里面提供的 UTC 时间时基于 2000 年 1 月 1 日 0 

点 0 分 0 秒。提供转换用的 API: 

*void bUTC2Struct( bUTC_DateTime_t \*tm, bUTC_t utc );* 

*bUTC_t bStruct2UTC( bUTC_DateTime_t tm);*

# 联系

邮箱：notrynohigh@outlook.com