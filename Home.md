# Puppet Service Provider Release Process

## Alpha Release
- 写一篇博客介绍这个新的puppet
- 写一个 getting started 告诉开发者如何将这个 puppet 跑起来。

## Alpha Test
1. puppet service provider 的 token 要通过 api.chatie.io 发布，以最大化提升开发者社区体验。
1. token 设置规范为：puppet_name_XXX
1. 基础测试： 详情见 [Puppet List](https://github.com/wechaty/puppet-service-providers/wiki/%E5%9F%BA%E7%A1%80%E6%B5%8B%E8%AF%95%E6%B8%85%E5%8D%95)

## Beta Test
1. 压力测试： 详情见 [压力测试内容](https://github.com/wechaty/puppet-service-providers/wiki/%E5%8E%8B%E5%8A%9B%E6%B5%8B%E8%AF%95%E6%B8%85%E5%8D%95)
1. 产品测试： 
    1. 通过句子秒回的在线测试，详见[测试内容](https://github.com/wechaty/puppet-service-providers/wiki/%E4%BA%A7%E5%93%81%E6%B5%8B%E8%AF%95%E6%B8%85%E5%8D%95)
    1. Friday Bot 连续正常工作一周 https://github.com/wechaty/friday

必过内容须达到 100%，选过内容要通过90%

## Beta Release
- 社区Release 公告

## 致谢 puppet provider 为社区的贡献：
1. 为每个wechaty contributor提供2个免费token
2. 未申请开源激励计划的开发者，提供15天的免费测试token
