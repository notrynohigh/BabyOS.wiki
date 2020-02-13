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

驱动主要是实现一组接口，其结构如下所示。

```c
typedef struct
{
    int (*init)(void);
    int (*open)(void);
    int (*close)(void);
    int (*ctl)(uint8_t cmd, void *param);
    int (*write)(uint32_t addr, uint8_t *pbuf, uint16_t len);
    int (*read)(uint32_t addr, uint8_t *pbuf, uint16_t len);
}bDriverInterface_t; 
```

```c
typedef bDriverInterface_t bW25X_Driver_t;  //定义驱动接口结构
extern bW25X_Driver_t bW25X_Driver;  //完成接口后结构体变量在h文件中extern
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
int bBatteryCore(void);	              //循环调用此函数实现AD转换及阈值比较,由bExec()调用
uint8_t bBatGetStatus(void);          //获取当前状态，电量正常或者低电量
```

## 错误管理

```C
int bErrorInit(pecb cb);   //初始化，注册一个回调函数用于错误发生后进行处理
int bErrorRegist(uint8_t err, uint32_t utc, uint32_t interval, uint32_t level);
//向管理单元注册一个错误，参数分别是：错误码（大于0），当前时间，最小间隔时间，错误等级
int bErrorCore(void);   //循环调用，调用周期为1s,由bExec()调用
int bErrorClear(bErrorInfo_t *perr);
//用于高等级错误，需要手动从管理单元剔除错误
```

## 事件管理

```C
int bEventIsIdle(void); //判断是否管理是否空闲
int bEventCore(void);   //循环调用检测是否有事件触发,由bExec()调用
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

| 头码          | 设备ID | 长度  | 指令  | 数据   | 校验   |
| ------------- | ------ | ----- | ----- | ------ | ------ |
| 1Byte (0xFE ) | 4Bytes | 1Byte | 1Byte | nBytes | 1Bytes |

```C
int bProtocolRegist(uint32_t id, uint8_t tx_no, pdispatch f);
//注册实例，参数：设备ID，发送实例ID，指令分发函数
int bProtocolSetID(uint8_t no, uint32_t id);//设置或更改设备ID
int bProtocolParseCmd(uint8_t no, uint8_t *pbuf, uint8_t len);
//解析数据，参数：协议实例ID，数据buffer,buffer长度
int bProtocolPack(uint8_t no, uint8_t cmd, uint8_t *psrc, uint8_t *pdes, uint8_t size);
//根据私有协议格式组包
int bProtocolUnpack(uint8_t *pbuf, uint8_t len, uint8_t **pdata, uint8_t size);
//解析出指定指令的数据部分
```

## OTA升级

```C
int bOTA_Init(uint8_t dev_no, uint8_t pro_no); 
//初始化，参数：存储设备，协议实例ID
int bOTA_Parse(uint8_t *pbuf, uint16_t len);  //解析接收的数据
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

## 发送管理

```C
int bTX_Core(void);  //循环调用，有数据需要发送后会发送数据
int bTX_CplCallback(int no); 
//发送完成后调用适用于异步模式（执行发送函数后需要等待发送完成信号而不是立即完成）
int bTX_Regist(uint8_t *pbuf, uint32_t size, uint8_t td_mode, uint8_t dev_no); 
//注册实例，参数：缓存buffer，buffer大小，发送模式（同步或异步），发送设备
int bTX_Request(int no, uint8_t *pbuf, uint16_t size, uint8_t flag);
//请求发送数据
```

## UTC转换

```C
void bUTC2Struct( bUTC_DateTime_t *tm, bUTC_t utc );
bUTC_t bStruct2UTC( bUTC_DateTime_t tm);
```

# 联系

邮箱：notrynohigh@outlook.com