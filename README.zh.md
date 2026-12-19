# NEAMURI — 亲属关系引擎：从家谱中的路径得出正确的亲属称谓，支持多种语言；构建在 GEDCOM 解析器之上。

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **中文**

版本：0.1.0-alpha.1 · 最后更新：2026-11-22

🌐 https://neamuri.chiuta.ro

## 状态

早期骨架（pre-alpha）：工作区（workspace）可以构建，测试在 CI 中通过。每一项计划中的功能都是 `docs/issues/` 中的一个开放任务。

## 计划范围

- 具有规范形式的路径语法（同父异母或同母异父的兄弟姐妹、继亲属、收养、再婚），以及适用于任意亲等和辈分差的堂表亲称谓。
- 罗马尼亚语、英语、法语、意大利语、西班牙语、葡萄牙语、德语和匈牙利语的称谓表，以数据文件（`data/<lang>.toml`）形式存储，并配有校验器。
- 针对年龄或亲属所属一方有区别的语言（匈牙利语的 báty/öcs，汉语的父系/母系）的设计说明。
- 与 `ged_io` 集成：根据 GEDCOM 文件中两个个人 ID 得出二者之间的关系。
- 一个 CLI（`neamuri relate FILE.ged ID1 ID2 --lang ro`）和面向 Arbore 应用的 WebAssembly 演示页面。

以上内容目前都尚未实现：每一项都是 `docs/issues/` 中的一个开放任务。

## 构建与测试

```bash
cargo test --workspace
cargo run -p neamuri-cli -- term ro female parent sibling
```

## 参与贡献

请阅读 `CONTRIBUTING.md`，从 `docs/issues/` 中选择一个带有 `good first issue` 标签的任务，然后提交 pull request。再小的贡献也不嫌小：表格中的一行、一个测试或一份翻译都算数。

## 独立实现

依据公开规范和教科书编写；未复制任何第三方源代码（参见 `CLEANROOM.md`）。

<!-- fff:quality:start -->
## 质量与安全

**Lighthouse**（2026-12-18；v12.8.2；移动设备模拟，未启用压缩的本地服务器）：性能 97 · 无障碍 100 · 最佳实践 100 · SEO 92。

评分是在未启用压缩的本地服务器上测得的；在其他主机上结果可能不同。

**实时质量页面：** 在页面地址后添加 `?calitate`（或在其后添加 `#calitate`），即可查看评分圆环、在你自己的浏览器中测得的性能检查，以及安全检查（HTTPS、Content-Security-Policy、Cookie、第三方主机等）。

- **Content-Security-Policy：** 页面针对脚本声明了严格的政策，既不允许 `unsafe-inline`，也不允许 `unsafe-eval`。
- **未声明任何外部连接：** 页面未声明任何对外主机（egress: none）。
- **漏洞报告：** 请参阅 `SECURITY.md`。
- **依赖项更新：** 已启用 Dependabot（`.github/dependabot.yml`）。

最新检查（格式化、代码检查、测试、依赖项审计）的详细信息请见主 README。
<!-- fff:quality:end -->

## 许可证

Apache-2.0 — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## 支持

Trade-free：无追踪，无广告。如果它对您有用，可以支持作者： https://buymeacoffee.com/echo.of.the.strings
