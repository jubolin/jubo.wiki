## 属性
```
property: {
  "devid": "xxxx-xxx-xxxx",
  'pid': 'xxx-xxx-xxxx',
  "service": "lighting",
  "property": "lightState",
  "value": "on",
  
  "label": "开关",
  'role': 'founder' // founder,citizen
}

```
## 字段描述
* devid(device id) 属性所属的设备ID
* pid(property id) 属性唯一的ID，用于记录属性间的关系
* service 属性所属的服务，一个服务可以有多个属性
* property 属性名
* value    属性值
* label    属性标签，在控制页面上显示的属性名
* role     属性角色，在自我学习时使用

当属性值改变，上报给Juot时只需要填充devid、service、property和value等字段。
字段pid和label在属性创建时添加，role在学习过程中由Juot修改。

## 属性间关系
在某个前提下，一个属性的变化导致了另一个属性的变化，我们就认为这两个属性产生了关系。
属性间关系是Juot自我学习的核心，属性间关系可以联成链，可以组成网。
这一条条链，一张张网就是用户行为的体现和抽象。
Juot的学习能力就是构建一张张属性间的、稳定的关系网络，
在用户做出某个动作或行为的时候，能够做出令用户满意的后续服务。

当一个关系重复发生的时候，我们就认为这两个属性有了交流。

```
relationship: {
  "me": "pid",
  "friend": "pid",
  "friendship": "1",
  "tie": 'friend.value'  
}
```

* me       
* friend
* friendship 友好度，双方交流一次友好度增加1
* tie 维系双方关系的纽带，即满足什么条件下双方才能成功交流。 



