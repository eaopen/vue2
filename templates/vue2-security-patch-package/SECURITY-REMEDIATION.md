# Vue 2.7 Security Remediation

## 项目基本信息

- 项目名称：`<project-name>`
- 项目仓库：`<repo-url>`
- 整改负责人：`<owner>`
- 整改日期：`<yyyy-mm-dd>`

## 漏洞信息

- 漏洞名称：Vue 2 Compiler ReDoS
- CVE：`CVE-2024-9506`
- Snyk：`SNYK-JS-VUE-8219889`
- 风险组件：`vue-template-compiler` / `@vue/compiler-sfc` / `vue-server-renderer`

## 现状说明

- 原项目 Vue 版本：`<old-version>`
- 整改后 Vue 版本：`2.7.16`
- 整改方式：`patch-package`

## 整改内容

1. 将项目依赖统一升级到 Vue `2.7.16`。
2. 在项目中引入 `patch-package`，通过 `postinstall` 自动回放补丁。
3. 对 Vue 2 编译链相关包应用安全补丁，修复明文标签解析中的 ReDoS 风险。

## 影响文件

- `package.json`
- `patches/<patch-file-1>`
- `patches/<patch-file-2>`
- `patches/<patch-file-3>`

## 技术说明

本次补丁将明文标签解析逻辑由基于整段输入的正则匹配替换为线性查找闭合标签，避免在缺失闭合标签场景下触发正则回溯退化，降低模板编译阶段的拒绝服务风险。

## 验证结果

- 依赖安装验证：`<pass-or-fail>`
- 构建验证：`<pass-or-fail>`
- 安全扫描复验：`<pass-or-fail>`

## 结论

项目已升级至 Vue `2.7.16`，并通过 `patch-package` 对受影响编译器组件应用安全补丁。针对 `CVE-2024-9506` / `SNYK-JS-VUE-8219889` 的整改已完成，可用于安全评测提交。
