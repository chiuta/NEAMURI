# NEAMURI — Motor de parentesco: de um caminho na árvore genealógica ao termo de parentesco correto, em muitas línguas; funciona sobre analisadores GEDCOM.

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · **Português** · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [中文](README.zh.md)

Versão: 0.1.0-alpha.1 · Última atualização: 2026-11-22

🌐 https://neamuri.chiuta.ro

## Estado

Esqueleto inicial (pré-alfa): o workspace compila e os testes passam no CI. Cada funcionalidade prevista é uma tarefa aberta em `docs/issues/`.

## Âmbito previsto

- Uma gramática de caminhos com forma canónica (meio-irmão, parentes por afinidade, adoção, segundas núpcias) e termos de parentesco para primos de qualquer grau e remoção.
- Tabelas de termos para romeno, inglês, francês, italiano, espanhol, português, alemão e húngaro, guardadas como ficheiros de dados (`data/<lang>.toml`) com validador.
- Uma nota de conceção para as línguas em que a idade ou o lado conta (húngaro báty/öcs, chinês paterno/materno).
- Integração com `ged_io`: a relação entre dois identificadores de indivíduos de um ficheiro GEDCOM.
- Uma CLI (`neamuri relate FILE.ged ID1 ID2 --lang ro`) e uma página de demonstração WebAssembly para a aplicação Arbore.

Nada disto está ainda implementado: cada ponto é uma tarefa aberta em `docs/issues/`.

## Compilar e testar

```bash
cargo test --workspace
cargo run -p neamuri-cli -- term ro female parent sibling
```

## Contribuir

Leia `CONTRIBUTING.md`, escolha uma tarefa com a etiqueta `good first issue` em `docs/issues/` e abra um pull request. Nenhuma contribuição é demasiado pequena: uma linha de tabela, um teste ou uma tradução contam.

## Implementação independente

Escrita a partir de especificações públicas e manuais; não foi copiado código-fonte de terceiros (ver `CLEANROOM.md`).

<!-- fff:quality:start -->
## Qualidade e segurança

**Lighthouse** (2026-12-18; v12.8.2; emulação móvel, servidor local sem compressão): desempenho 97 · acessibilidade 100 · boas práticas 100 · SEO 92.

As pontuações foram medidas num servidor local sem compressão; noutros servidores os resultados podem diferir.

**Página de qualidade em direto:** acrescente `?calitate` ao endereço da página (ou `#calitate` a seguir) para ver os círculos de pontuação, as verificações de desempenho medidas no seu próprio navegador e as verificações de segurança (HTTPS, Content-Security-Policy, cookies, servidores de terceiros e mais).

- **Content-Security-Policy:** a página declara uma política estrita para scripts, que não permite nem `unsafe-inline` nem `unsafe-eval`.
- **Nenhuma ligação externa declarada:** a página não declara nenhum servidor de saída (egress: none).
- **Comunicação de vulnerabilidades:** consulte `SECURITY.md`.
- **Atualizações de dependências:** o Dependabot está ativado (`.github/dependabot.yml`).

Os detalhes das últimas verificações (formatação, linting, testes, auditoria de dependências) estão no README principal.
<!-- fff:quality:end -->

## Licença

Apache-2.0 — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## Apoio

Trade-free: sem rastreamento nem publicidade. Se lhe for útil, pode apoiar o autor: https://buymeacoffee.com/echo.of.the.strings
