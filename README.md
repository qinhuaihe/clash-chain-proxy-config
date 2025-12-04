# 通过修改yaml文件的方式配置Clash的链式代理

之前花了好几天研究clash的链式代理配置，看到很多朋友也在讨论，所以分享出来供大家参考。

大部分朋友应该都是直接用机场翻墙的，这种方式有以下几个缺点：

1. 机场的节点很多人共用，不干净，非常容易触发风控，比如使用google的时候容易出人机检测，让你选自行车、红绿灯（真的很难受）。
2. 使用机场之后ip可能全世界乱跑，一会在香港、一会在美国，这个对于做账号来说还是不太好的，可能会封号或者限流。
3. 你的流量可能会被机场读取，有一定的安全风险，而且机场也会设置一些隐性的规则导致某些网站无法访问。

可以看到我使用的机场风险就比较高。

![机场落地](./images/ping0-airport.png)

使用链式代理之后这些就都不是问题了。当你访问一个国外网站时，流量会从机场出国，再从你自己的节点落地。
对访问的网站来说，它只知道你落地的ip，你就可以伪装成一个本地用户了。
对于机场来说，你传输给它的是加密过的信息，它也不知道你要访问什么网站，这样会更加安全。

今天和大家讲一下怎么编辑yaml文件设置链式代理，Clash的配置文件第一眼看上去很吓人，但是实际上很简单。通过修改yaml文件的方式设置链式代理有以下优点：

1. 非常灵活，可以随时切换是否要走落地节点，走哪个落地节点。
2. 对于机场ip没有要求，可以用性价比高的机场取代高价的机场。
3. 支持聚合多个机场。
4. 无论是手机还是电脑，只要是基于mihomo内核的Clash客户端都可以使用，不需要再额外配置了。

有的朋友可能会说，那我为什么不直接用落地节点翻墙就好了呢？这是因为很多落地节点是不具备翻墙功能的，或者就是非常昂贵，而且可能今天能过墙，明天就被封了。
所以让机场翻墙，让落地节点落地，两者各司其职，是最科学也是最后性价比的方式了。

我假设你已经有一个落地节点了，如果没有的话可以自己搭建，也可以在`Cliproxy`这样的网站上购买,一个月3.8刀就可以拥有一个美国家宽ip，性价比很高。
落地节点一定要非常干净，不确定自己的节点是否干净的可以通过`https://ping0.cc`检测一下。

在给大家讲怎么配置之前，有几个概念要给大家解释一下：

1. ProxyProvider 代理集合
   
    代理集合是一种用于动态管理大量代理节点的机制，它允许我们动态加载、模块化管理节点，通过它我们可以聚合管理多个机场订阅，比如提前筛选出我们想要的节点。

2. ProxyGroup 代理组
    
    代理组的主要作用是将你配置文件中定义或加载的所有代理节点组织起来，并根据你预设的逻辑进行运作。我们在Clash Verge的代理界面看到的就都是代理组啦。

3. Proxy 代理节点
    
    代理节点就是真正代理流量的服务器节点啦，展开代理组里面就都是代理节点了。

Clash目前有两种方式配置链式代理，一种是设置relay类型的代理组，一种是给节点设置dialer-proxy。推荐大家直接使用第二种，因为第一种后面会被废弃。

## 第一种：配置relay类型的代理组

配置的步骤为：

1. 在`proxy-providers`中配置你的机场订阅
2. 在`proxies`中配置自己的落地节点，不会配置落地节点的见`https://wiki.metacubex.one/config/proxies/socks/`。
3. 在`proxy-groups`中配置一个类型为`relay`的代理组，在`proxies`字段中依次配置多个节点（或节点组），节点的顺序就是流量的访问顺序。我的这配置`[手动选择, SG落地]`就是让流量先从`手动选择`中的节点过墙后，再从`SG落地`节点落地，最后到达目标网址。
4. 在`rules`中配置触发我的代理的规则，完整配置请见[github上传的代码](https://github.com/qinhuaihe/clash-chain-proxy-config)。`MATCH,我的代理`是一条托底的规则，它是说没有命中规则的都从`我的代理`走。

```
proxy-providers:
    机场1:
        type: http
        url: 'http://替换成你的机场订阅地址'
        interval: 86400 # 自动更新时间间隔，单位是秒
        override:
            additional-prefix: '机场1-' # 聚合多个机场时建议设置，防止节点名称冲突
proxies:
    - { name: SG落地, type: vmess, server: '***.***.xyz', port: 443, cipher: auto, uuid: '***uuid***', tls: true, alterId: 0, network: ws, ws-opts: { path: '/ray/clashws', headers: {} } }
proxy-groups:
    - { name: 我的代理, type: select, interval: 300, timeout: 5000, max-failed-times: 5, lazy: true, proxies: [链式代理, 手动选择] }
    - { name: 手动选择, type: select, use: [机场1], proxies: [自动选择] } # 如有多个机场，都配置在use里面：use: [机场1, 机场2, 机场3]
    - { name: 自动选择, type: url-test, use: [机场1], interval: 86400 } # 如有多个机场，都配置在use里面：use: [机场1, 机场2, 机场3]
    - { name: 链式代理, type: relay, interval: 300, timeout: 5000, max-failed-times: 5, lazy: true, proxies: [手动选择, SG落地]} # 类型为relay，流量会依次经过proxies中设置的节点
rules:
    - 'DOMAIN-SUFFIX,services.googleapis.cn,我的代理'
    ...
    - 'DOMAIN-SUFFIX,cn,DIRECT'
    - 'DOMAIN-KEYWORD,-cn,DIRECT'
    - 'GEOIP,CN,DIRECT'
    - 'MATCH,我的代理'

```

完整配置见[config-relay.yaml](./config-relay.yaml)

## 第二种：为节点配置dialer-proxy（推荐）

为节点配置dialer-proxy就是说，请你不要直接访问我，我只认中间人，流量得先经过中间人，才能到我这里。
配置的步骤为：

1. 在`proxy-providers`中配置你的机场订阅
2. 在`proxies`中配置自己的落地节点，不会配置落地节点的见`https://wiki.metacubex.one/config/proxies/socks/`。节点添加好后再给它配置一个`dialer-proxy`字段，有效值可以是代理节点或者代理组的名称。我这里配置的是`dialer-proxy: 手动选择`，就是说流量会先从手动选择的节点中转，再到`SG落地`节点落地，最后到达目标网址。
3. 在`rules`中配置触发我的代理的规则，完整配置请见[github上传的代码](https://github.com/qinhuaihe/clash-chain-proxy-config)。`MATCH,我的代理`是一条托底的规则，它是说没有命中规则的都从`我的代理`走。

```
proxy-providers:
    机场1:
        type: http
        url: 'http://替换成你的机场订阅地址'
        interval: 86400 # 自动更新时间间隔，单位是秒
        override:
            additional-prefix: '机场1-' # 聚合多个机场时建议设置，防止节点名称冲突
proxies:
    # 配置自己的落地节点，不要忘记设置
    - { name: SG落地, type: vmess, server: '***.***.xyz', port: 443, cipher: auto, uuid: '***uuid***', tls: true, alterId: 0, network: ws, ws-opts: { path: '/ray/clashws', headers: {} }, dialer-proxy: 手动选择 } # 配置dialer-proxy，请求会先从“手动选择”的节点中转，再落地到“SG落地”节点
proxy-groups:
    - { name: 我的代理, type: select, proxies: [SG落地, 手动选择] }
    - { name: 手动选择, type: select, use: [机场1], proxies: [自动选择] } # 如有多个机场，都配置在use里面：use: [机场1, 机场2, 机场3]
    - { name: 自动选择, type: url-test, use: [机场1], url: 'http://www.gstatic.com/generate_204', interval: 3600 } # 如有多个机场，都配置在use里面：use: [机场1, 机场2, 机场3]
rules:
    - 'DOMAIN-SUFFIX,services.googleapis.cn,我的代理'
    ...
    - 'DOMAIN-SUFFIX,cn,DIRECT'
    - 'DOMAIN-KEYWORD,-cn,DIRECT'
    - 'GEOIP,CN,DIRECT'
    - 'MATCH,我的代理'

```

完整配置见[config-dialer-proxy.yaml](./config-dialer-proxy.yaml)

编辑好配置文件后，我们将文件保存成yaml文件，以Clash Verge为例，按照以下步骤应用配置就可以了。

1. 选择订阅面板，点击新建。
2. 选择local类型，选择本地配置文件，点击保存。
3. 点击右上角小火苗按钮应用配置。

![操作步骤](./images/apply-config.png)

最后访问一下ping0.cc，可以看到我们的显示的ip已经是落地节点的了，由于我的是甲骨文的机房ip，所以风控制会差一些，大家如果选择家宽isp落地节点，风控值可以做到10以下就很好了。

![sg落地](./images/ping0-sg.png)