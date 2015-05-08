# 设备定义

```
device: {
	"about": {"name": "xxx"},
	"type": "bulb",               // bulb、media、sensor etc
	"devid": "xxxx-xxx-xxxx",     // generate by gateway
	"connector": "ddp",           // ddp、alljoyn etc
	"status": "on",               // the device is serving(on) or not(off) 
	"startTime": "doom",      	  // if device is off the value if doom else start time
	"icon": "lighting-bulb.svg",
	"controller": "jubo@bulbControl", // the device's exclusive control template  
}
```

* about 设备描述信息
* type  设备类型
* devid 设备ID，在设备接入时由Juot动态生成
* connector 连接器，设备使用的物联网协议类型
* status 设备状态，能够提供服务时为on，否则为off
* startTime 设备开始提供服务的时间
* icon  设备图标，指示设备图标路径
* controller 设备专属控制APP的显示模板

在设备接入的时候，需要上报字段about、type、connector和controller等信息给Juot。



