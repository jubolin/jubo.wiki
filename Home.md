
## JuBo
> 巨柏(JuBo)又名雅鲁藏布江柏木,分布于雅鲁藏布江沿江地段的中国特有珍稀树种。

JuBo是一个极简的物联网应用开发平台，开发者可以使用JavaScript + HTML + CSS快速的开发和发布物联网应用。

JuBo基于Meteor开发，具有很好的移植性和扩展性，你可以在笔记本电脑、路由器或者开发板(如Raspberry Pi)上部署JuBo。

>Meteor是一个基于JavaScript的全栈式手机和WEB应用开发平台。

## The Architecture
![](images/jubo.jpg)
[Juot](https://github.com/jubolin/juot/wiki/juot)是JuBo的中枢，负责连接所有的家庭设备,组成一张进化的家庭网络。

[Juot](https://github.com/jubolin/juot/wiki/juot)是JuBo的中枢，负责联结家里所有的[设备(Device)](https://github.com/jubolin/juot/wiki/device),组成一张可以进化的家庭网络。
在这个家庭网络内，设备负责提供服务(Service)，Juot使网络更智能，因此即使设备失去与Juot的联系，也可以正常提供服务。
每个设备可以提供一种或多种服务，每种服务具有一个或多个[属性(Property)](https://github.com/jubolin/juot/wiki/property)。

## Installation and Getting Started

## Developers
在JuBo平台上[开发者](https://github.com/jubolin/juot/wiki/developers)有三种角色:

* 平台开发者，为JuBo提供新的物联网协议支持和添加新特性。
* 应用开发者，为设备开发控制APP或者通过数据分析为用户提供增值服务APP。
* 设备开发者，使用[DDP](https://github.com/jubolin/juot/wiki/ddp)协议开发与JuBo互联的设备。


