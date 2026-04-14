# Security Checklist

## 依赖版本

- [ ] `vue` 已升级到 `2.7.16`
- [ ] `vue-template-compiler` 与 `vue` 版本一致
- [ ] `@vue/compiler-sfc` 与 `vue` 版本一致
- [ ] `vue-server-renderer` 与 `vue` 版本一致

## patch-package

- [ ] 已安装 `patch-package`
- [ ] `package.json` 已添加 `postinstall: patch-package`
- [ ] `patches/` 目录已提交到仓库
- [ ] patch 文件名包含准确版本号

## 功能验证

- [ ] 删除 `node_modules` 后重新安装，patch 自动生效
- [ ] 项目构建通过
- [ ] 核心页面或核心流程已回归验证

## 安全评测材料

- [ ] 已整理漏洞编号
- [ ] 已保留 patch 前后 diff
- [ ] 已保留构建或测试记录
- [ ] 已保留安全扫描复验结果
- [ ] 已填写整改说明
