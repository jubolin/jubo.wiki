
Juot是JuBo系统中的中枢，负责收集和分析所有设备的信息，学习用户的行为，并与客户端和云端进行通信。

## 通信机制
Juot对外通信可以分为与设备通信、客户端通信和云端通信三种。
每一种使用的协议和实现的功能都有所不同。

### 与设备通信
与设备的通信协议可以分为两类，一类是数目众多的各个设备平台厂商定义的通信协议，另一个就是JuBo自定义的通信协议。

* 目前物联网处于群雄混战的局面，还没有形成一个统一的通信协议标准，几乎每个设备厂商都有自己的物联网协议。JuBo目前还只支持[Alljoyn](https://allseenalliance.org/)协议，如果需要支持其他物联网协议，那么需要添加对应协议的[Connector](https://github.com/jubolin/juot/wiki/connector)。

* JuBo自定义的物联网协议使用[DDP](https://www.meteor.com/ddp#!)协议，DDP(Distributed Data Protocol)是一个客户端和服务端之间的协议，支持两种操作:
	- 客户端向服务端发起远程过程调用
	- 客户端订阅数据，当数据变化时，服务器向客户端发起通知。

### 与客户端通信
由于JuBo是Web APP平台，因此客户端就是浏览器，通信协议就是HTTP协议。

### 与云端通信
目前只支持DDP协议，后续会支持REST, XMPP, MQTT和TR-069等协议。
在云端使用Meteor框架和DDP协议的前提下，JuBo支持用户数据加密后存储在云端，更好的保护用户数据安全和隐私。

## 运行机制
Juot在启动运行时会加载Miner、Evolver、Connector和DCAPP。

* [Evolver](https://github.com/jubolin/juot/wiki/evolver)负责学习用户行为，适应用户习惯。
* [Connector](https://github.com/jubolin/juot/wiki/connector)负责设备的发现和接入，每个Connector对应一种物联网协议。
* [Miner](https://github.com/jubolin/juot/wiki/miner)负责对用户数据进行挖掘，提供数据分析结果和接口。
* [DCAPP](https://github.com/jubolin/juot/wiki/dcapp)(Device Control APP)，接入设备的控制APP，负责控制具体的设备。

在Juot启动时会加载所有支持的Connector，当某个设备使用某种物联网协议接入时，对应的Connector会响应并获取设备信息。

根据获取到的设备信息，Juot会把设备和设备属性加入到数据库中，并载入设备对应的DCAPP，若设备没有提供对应的DCAPP则使用默认DCAPP。

当设备接入完成之后，用户就可以通过手机、平板来查看设备信息和控制设备了。


