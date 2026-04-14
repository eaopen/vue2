# Vue 2.7 Security Patch Template

用途：为现有 Vue 2 项目提供可审计、可复用的 `patch-package` 安全整改模板。

适用原则

- 只支持 Vue `2.7.16`
- 非 `2.7.x` 项目先升级到 `2.7.16`
- 默认通过 `patch-package` 交付，便于安全评测

模板内容

- `package-json.*.json`: 按项目类型选择对应片段
- `PATCH-GENERATION.md`: 生成 patch 的标准流程
- `SECURITY-REMEDIATION.md`: 安全整改说明模板
- `SECURITY-CHECKLIST.md`: 提交评测前检查项
- `patches/README.md`: patch 文件命名和提交规范

项目类型选择

- Webpack / Vue CLI 项目：使用 `package-json.webpack.json`
- Vue 2.7 + `@vue/compiler-sfc` 项目：使用 `package-json.sfc.json`
- SSR 项目：使用 `package-json.ssr.json`

最低交付物

- `package.json` 中包含 `postinstall: patch-package`
- `patches/*.patch`
- 一份整改说明
- 一份安全复验记录
