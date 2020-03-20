Welcome to the BabyOS wiki!

# 喂养说明

* 美食：     通用的功能模块
* 零食：     能被BOS消化的驱动代码
* 喂食方式：  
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

```C
int bBatteryGetmV(uint16_t *pval);    //需要自行实现，通过AD转换得到mv值

uint8_t bBatGetStatus(void);          //获取当前状态，电量正常或者低电量
uint16_t bBatGetVoltageValue (void);  //获取电压值mv 
```

## 错误管理

```C
int bErrorInit(pecb cb);   //初始化，注册一个回调函数用于错误发生后进行处理
int bErrorRegist(uint8_t err, uint32_t utc, uint32_t interval, uint32_t level);
//向管理单元注册一个错误，参数分别是：错误码（大于0），当前时间，最小间隔时间，错误等级
int bErrorClear (uint8_t e_no);  //清除一个错误
```

## 事件管理

```C
int bEventIsIdle(void); //判断是否管理是否空闲
int bEventTrigger(uint8_t number); //触发某个事件
int bEventRegist(uint8_t number, pEventHandler_t phandler);
//注册事件，序号及处理函数
```

## MODBUS

```C
int bMB_Regist(uint8_t dev_no);//指定按照MODBUS协议发送的设备
int bMB_WriteCmd(uint8_t no, uint8_t addr, uint8_t func, uint16_t reg, uint16_t num);
//发送数据至从设备，参数：实例ID号，从机地址，功能码，寄存器地址，寄存器数量
int bMB_CheckRTUS_ACK(uint8_t *psrc, uint16_t len);//收到从设备消息进行解析
```

## 私有协议

私有协议格式：

| 头部 | 设备ID             | 长度(指令+参数)  | 指令  | 参数     | 校验  |
| ---- | ------------------ | ---------------- | ----- | -------- | ----- |
| 0XFE | 2Bytes或4Bytes可选 | 1Byte和2Byte可选 | 1Byte | 0~nBytes | 1Byte |


```C
int bProtocolRegist(bProtoID_t id, pdispatch f);
//注册实例，          设备ID          分发函数
int bProtocolSetID(int no, bProtoID_t id);
//修改设备ID
int bProtocolParse(int no, uint8_t *pbuf, bProtoLen_t len);
//解析数据
int bProtocolPack(int no, uint8_t cmd, uint8_t *param, bProtoLen_t param_size, uint8_t *pbuf);
//打包数据        实例ID      指令          参数                参数长度       存放打包后数据的buf
//返回值为放入buf数据的长度，发生错误时为-1
```

## 数据存取

### A策略

A策略是提供给定时存储的场景，1分钟存储一次，1小时存储一次等等。前提是每次存储的数据大小是相同的。

```C
//例如每小时存储1次，总共存储1年的数据
typedef struct
{
    uint8_t min_unit;    //最小单位，小时
    uint8_t min_number;  // 1 表示1小时
    uint32_t min_size;   //每次存储的数据大小
    uint8_t total_unit;  //最大的单位，年
    uint8_t total_number; //1 表示1年
    
    uint32_t fbase_address; //起始地址
    uint32_t fsize;         //分配的存储大小
    uint32_t ferase_size;   //最小擦除单位的大小
}bSDA_Struct_t;

int bSDA_Regist(bSDA_Struct_t , uint8_t dev_no);
//注册实例，参数：相关信息，存储设备
int bSDA_Write(int, uint32_t utc, uint8_t *pbuf);
int bSDA_Read(int, uint32_t utc, uint8_t *pbuf);
int bSDA_TimeChanged(int, uint32_t o_utc, uint32_t n_utc);
//更新时间，参数：旧时间，新时间
```

### B策略

B策略是单次存储，在存储数据的基础上加上了校验。

```C
int bSDB_Regist(uint32_t address, uint32_t usize, uint8_t dev_no);
//注册实例，参数：地址，大小，存储设备
int bSDB_Write(int no, uint8_t *pbuf);
int bSDB_Read(int no, uint8_t *pbuf);
```

### C策略

C策略是连续存储

```C
typedef struct
{
    uint32_t address;   //起始地址
    uint32_t size;      //分配的存储空间
    uint32_t esize;     //最小擦除单位的大小
    uint32_t usize;     //每次存储的数据大小
}bSDC_Struct_t;

int bSDC_Regist(bSDC_Struct_t, uint8_t dev_no);
int bSDC_Write(int no, uint8_t *pbuf);
int bSDC_Read(int no, uint32_t index, uint8_t *pbuf);
```

## 异步发送管理

```C
int bAsyntxRegist(pSendBytes f, uint32_t timeout_ms);
int bAsyntxRequest(int no, uint8_t *pbuf, uint16_t size, uint8_t flag);
int bAsyntxCplCallback(int no);
```

## UTC转换

```C
void bUTC2Struct( bUTC_DateTime_t *tm, bUTC_t utc );
bUTC_t bStruct2UTC( bUTC_DateTime_t tm);
```

# 联系

邮箱：notrynohigh@outlook.com