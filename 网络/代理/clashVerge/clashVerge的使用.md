# 指定域名走其它订阅
我在 Oracle 服务器上部署 VPN，在 clash verge 上订阅后，发现 imgur.com 这个域名的图片打不开，但是用其它订阅却可以。结果是我的 Oracle 服务器分配的 IP 被 imgur 拉黑了。
所以我需要正常流量走自己的 Oracle 订阅，imgur.com 走其它订阅。那么可以这样操作：

1. 在 Oracle 订阅上右键，点“扩展脚本”
2. 在弹出的文本框中编写如下代码：
    ```js
    /**
    * Clash Verge Rev 订阅扩展脚本
    *
    * 功能：
    * 1. 保留当前订阅的所有节点、策略组和分流规则。
    * 2. 动态引用其他订阅的本地节点。
    * 3. 指定域名使用备用订阅。
    * 4. 支持在代理页面手动切换备用节点。
    */
    function main(config, profileName) {
    // ==================================================
    // 一、备用订阅配置
    // 更换订阅时修改此处的文件名
    // ==================================================

    // 八戒：RUzhRu5MWqIo.yaml
    // EdNovasCloud：LeRAReP27enQ.yaml
    const subscriptionFile = "./profiles/LeRAReP27enQ.yaml";

    // 备用代理集合名称
    const providerName = "备用订阅";

    // 在 Clash Verge 代理页面显示的策略组名称
    const groupName = "指定域名";

    // ==================================================
    // 二、需要使用备用订阅的域名
    // 日常使用主要修改这里
    // ==================================================

    // 匹配主域名及其所有子域名
    const domainSuffixList = [
        "imgur.com",
        // "example.com",
        // "example.org",
    ];

    // 仅精确匹配指定域名
    const domainList = [
        // "images.example.com",
        // "api.example.org",
    ];

    // 匹配域名中包含的关键词
    const domainKeywordList = [
        // "example",
    ];

    // ==================================================
    // 三、加载备用订阅节点
    // ==================================================

    // 保留原有代理集合
    config["proxy-providers"] = config["proxy-providers"] || {};

    // 从 Clash Verge 本地订阅文件读取节点
    config["proxy-providers"][providerName] = {
        type: "file",
        path: subscriptionFile,
    };

    // ==================================================
    // 四、创建独立的代理策略组
    // ==================================================

    // 保留原有策略组，避免重复添加同名策略组
    config["proxy-groups"] = (config["proxy-groups"] || [])
        .filter(group => group.name !== groupName);

    // 添加备用订阅策略组，支持手动选择节点
    config["proxy-groups"].push({
        name: groupName,
        type: "select",
        use: [providerName],
    });

    // ==================================================
    // 五、生成自定义分流规则
    // ==================================================

    // 根据域名列表生成对应的 Mihomo 规则
    const customRules = [
        ...domainList.map(
        domain => `DOMAIN,${domain},${groupName}`
        ),

        ...domainSuffixList.map(
        domain => `DOMAIN-SUFFIX,${domain},${groupName}`
        ),

        ...domainKeywordList.map(
        keyword => `DOMAIN-KEYWORD,${keyword},${groupName}`
        ),
    ];

    // ==================================================
    // 六、合并分流规则
    // ==================================================

    // 保留原有规则，并移除完全相同的自定义规则
    const originalRules = (config.rules || [])
        .filter(rule => !customRules.includes(rule));

    // 将自定义规则放在最前面，确保优先匹配
    config.rules = [
        ...customRules,
        ...originalRules,
    ];

    // 输出加载信息，方便排查问题
    console.log("当前订阅：" + profileName);
    console.log("备用订阅：" + subscriptionFile);
    console.log("自定义规则数量：" + customRules.length);
    console.log("指定域名分流配置加载完成");

    // 返回最终配置
    return config;
    }
    ```

其中这里配置为另一个订阅的 yaml 文件，可以在另一个订阅上右键-打开文件，就能看到这个订阅的 yaml 文件名了。
```js
// 八戒：RUzhRu5MWqIo.yaml
// EdNovasCloud：LeRAReP27enQ.yaml
const subscriptionFile = "./profiles/LeRAReP27enQ.yaml";
```

要添加使用子代理的域名就在这里添加即可：
```js
// 匹配主域名及其所有子域名
const domainSuffixList = [
    "imgur.com",
    // "example.com",
    // "example.org",
];
```

保存扩展脚本后，重新使用一下订阅，在代理界面就会多出一个“指定域名”的模块，这里面就是扩展脚本里配置的另一个订阅的节点，选择其中一个节点，那么指定的域名就会走此节点代理。