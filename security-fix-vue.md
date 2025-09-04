## solution

安全事件来源及参考解决方案

https://www.cve.org/

https://www.cve.org/CVERecord/SearchResults?query=vue

https://security.snyk.io/package/npm/vue

https://www.herodevs.com/support/nes-vue

https://www.herodevs.com/vulnerability-directory?4496ac32_Technology_equal=%5B%22Vue+2%22%5D

## security issue list

### Low CVE-2024-9506(ReDoS 漏洞)

https://www.cve.org/CVERecord?id=CVE-2024-9506

https://www.herodevs.com/vulnerability-directory/cve-2024-9506?nes-for-vue-2

https://security.snyk.io/vuln/SNYK-JS-VUE-8219889

漏洞概述
CVE-2024-9506是Vue 2中的一个正则表达式拒绝服务(ReDoS)漏洞，影响Vue 2编译器。该漏洞在处理特定模板字符串时，可能导致应用程序性能显著下降。
 影响范围

- 受影响的版本：>= 2.0.0 < 3.0.0
- 受影响的组件：compiler-sfc, server-renderer, template-compiler, vue-template-compiler, vue-server-renderer 4 漏洞详情
  该漏洞存在于Vue的parseHTML()函数中，当模板字符串包含 `<script>` 、 `<style>` 或 `<textarea>` 标签但没有匹配的闭合标签时，会触发有缺陷的正则表达式处理，导致模板解析过程中出现显著延迟。

### Medium CVE-2024-6783(XSS 漏洞)

https://www.cve.org/CVERecord?id=CVE-2024-6783

https://www.herodevs.com/vulnerability-directory/cve-2024-6783?nes-for-vue-2

漏洞概述
CVE-2024-6783是Vue 2中的一个跨站脚本(XSS)漏洞，影响Vue 2模板编译器的"完整构建"版本。这是自2018年以来Vue 2发现的第一个CVE漏洞。 6
 影响范围

- 受影响的版本：>= 2.0.0 < 3.0.0
- 受影响的组件：vue-template-compiler 8 漏洞详情
  该漏洞存在于Vue 2的浏览器内模板编译器中，该编译器负责创建代码字符串以执行，使组件模板如 `<div>`{{ variables }}`</div>` 能被解析并转换为渲染函数。这些渲染函数随后在字符串化的eval语句中被Vue执行，从而允许第三方脚本运行任意代码。

只有某些属性在扩展Object.prototype时容易受到客户端XSS漏洞的影响。其中一个属性是staticClass，当模板字符串使用具有非动态类的class属性时，在AST构建阶段会检索该属性。

仅影响2.6特定版本，升级到2.7新版本即可。
