# 设备定义

```
device: {
	"about": {"name": "xxx"},
	"type": "bulb",               // bulb、media、sensor etc
	"devid": "xxxx-xxx-xxxx",     // generate by gateway
	"connector": "ddp",           // ddp、alljoyn etc
	"status": "on",               // the device is serving(on) or not(off) 
	"startTime": "doom",      	  // if device is off the value if doom else start time
	"statusColor": "#00ba00",     
	"icon": "lighting-bulb.svg",
	"controller": "jubo@bulbControl", // the device's exclusive control template  
}
```

在设备接入的时候，需要上报about、type、connector和controller信息给Juot。



