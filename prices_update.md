# 价格更新

目前定价管理是通过管理员账户下的`运营 --> 模型价格 --> 更新价格`进行配置的。

项目官方提供一张价格表：https://raw.githubusercontent.com/MartialBE/one-api/prices/prices.json

另外社区维护的价格表项目如下：

- [Oaklight/onehub_prices](https://github.com/Oaklight/onehub_prices)

需要明确的是，除了项目官方默认提供的供应商列表（`运营 --> 模型归属`）外，即 `id > 1000`的供应商，需要和项目价格表的供应商 id 能够匹配的上才可以正确显示价格。所以你需要同时关注：

- ownedby 列表，通过网页`运营 --> 模型归属`维护。
- prices 列表，通过`运营 --> 模型价格`手动维护，或 json 连接更新。
