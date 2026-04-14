# Patch Generation

## 1. 统一版本

确保项目依赖已经统一到 `2.7.16`：

- `vue`
- `vue-template-compiler`
- `@vue/compiler-sfc`
- `vue-server-renderer`

按项目实际使用情况保留需要的包，但版本必须一致。

校验命令：

```bash
npm ls vue vue-template-compiler @vue/compiler-sfc vue-server-renderer
```

## 2. 安装 patch-package

```bash
npm i -D patch-package
```

并在 `package.json` 添加：

```json
{
  "scripts": {
    "postinstall": "patch-package"
  }
}
```

## 3. 使用现成 patch（推荐）

直接把本模板目录下的 patch 文件复制到业务项目 `patches/`：

- `vue-template-compiler+2.7.16.patch`
- `@vue+compiler-sfc+2.7.16.patch`
- `vue-server-renderer+2.7.16.patch`

按项目类型选用：

- Webpack / Vue CLI：`vue-template-compiler+2.7.16.patch`
- Vue 2.7 + SFC：`@vue+compiler-sfc+2.7.16.patch`
- SSR：`vue-server-renderer+2.7.16.patch`

## 4. 重新安装验证 patch 生效

```bash
rm -rf node_modules
npm install
```

## 5. 提交内容

至少提交以下文件：

- `package.json`
- 锁文件：`package-lock.json` / `yarn.lock` / `pnpm-lock.yaml`
- `patches/*.patch`
- 整改说明文档

## 6. 验证

- 删除 `node_modules` 后重新安装依赖，确认 `postinstall` 自动应用 patch
- 执行一次构建
- 执行一次安全扫描复验
