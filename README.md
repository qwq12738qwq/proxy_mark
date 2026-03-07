# 使用教程
## device_proxy_routing
将此热拔插响应脚本放入``/etc/hotplug.d/iface/``中
如需要修改设备,在脚本内修改,已经做好对应注释
## proxy_routing
将此打标脚本放在``/etc/init.d/``中,其中对应的mark标注和设备可按照实际修改
脚本内已做好对应注释

## 赋予权限
````
chmod +x /etc/hotplug.d/iface/device_proxy_routing
chmod +x /etc/init.d/proxy_routing
````

## 脚本自启动
````
/etc/init.d/proxy_routing enable
````

## 创建热拔插脚本链接
````
ln -sf /etc/init.d/proxy_routing /etc/hotplug.d/iface/device_proxy_routing
````
## Yaml配置添加
在节点下方追加以下内容
````
interface-name: apclix0  
routing-mark: 1145
````
``interface-name``为网口设备名称  
``routing-mark``为打标内容,脚本内为``1145``,如果修改此项,脚本也要对应修改打标内容,否则无法分流

## 使用nftables防火墙
下载``nftables_proxy_routing``脚本,将含有``proxy_routing``命令全部更改为``nftables_proxy_routing``
## 脚本默认值
策略路由打标值: ``1145``  
默认设备: ``apclix0``  
在.yaml中配置对应的mark,设备名称  
如需修改,打开Shell脚本查看注释进行修改  

## 脚本特性
自动获取网关IP  
设备重启规则自动刷新   
