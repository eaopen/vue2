# Patches Directory

此目录用于存放 `patch-package` 生成的补丁文件。

常见文件名：

- `vue-template-compiler+2.7.16.patch`
- `@vue+compiler-sfc+2.7.16.patch`
- `vue-server-renderer+2.7.16.patch`

提交规范

- patch 文件必须与当前锁定版本一致
- patch 文件必须提交到业务项目仓库
- patch 变更说明中应标记漏洞编号

建议提交信息示例：

```text
fix(security): patch vue 2.7 compiler chain for CVE-2024-9506
```
