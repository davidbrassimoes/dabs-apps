# sotao

**Dono:** DABS
**Estado:** arquivado, 2026-12-08 (estava publicado, uso pessoal, desde 2026-10-06)
**Destino:** pessoal. Se mudar, ver ADR-001 (5).
**Pasta:** `products/sotao/`

## Onde está

*Sótão — studio cards*: baralho de ideias para o estúdio, SvelteKit em Cloudflare Workers +
D1, instalável e offline. Publicada (gate 3, 2026-10-06) em https://sotao.escarpa-audio.workers.dev,
com o aspeto G (gate 2) implementado. **Arquivada a 2026-12-08** (decisão 10): as cartas vivem agora no
ginásio da página Música da `dabs-toolbox`, que chega ao telemóvel pela Tailscale. O código fica aqui.
O Worker e o D1 continuam no ar até DABS mandar apagá-los.

## Decisões do projeto

1. 2026-10-06, DABS: o Sótão sai da Escarpa Audio (branch `sotao`, nunca integrado) e entra
   aqui, com história. Não encaixa na marca da Escarpa nem no repo da empresa.
2. 2026-10-06, DABS: parte-se da versão do branch (Workers + Turso, nome novo), não do repo
   original `sotao-cards`.
3. 2026-10-06, DABS: nomes reais de material entram no git.
4. 2026-10-06, DABS: o Sótão ganha um aspeto próprio. Até lá fica o sea fog da Escarpa, provisório.
5. 2026-10-06, DABS: fica PWA por agora; portar para outras plataformas não está em cima da mesa.
6. 2026-10-06, DABS: deploy nas mesmas contas Cloudflare e Turso da Escarpa Audio, num Worker próprio.
7. 2026-10-06, DABS, gate 2: aspeto **G · Baralho suave** "por enquanto" (`products/sotao/docs/LOOK.md`).
8. 2026-10-06, DABS: **Cloudflare D1 em vez de Turso** (substitui a parte Turso da decisão 6). Porquê: uma conta só, sem serviço nem token extra, e o D1 tem as chaves estrangeiras sempre ligadas, o que fecha o risco do `PRAGMA foreign_keys` sobre HTTP. Alternativa pesada e posta de lado por agora: VPS com Node + ficheiro SQLite (zero mudanças de código, mas operação contínua). Custo: trocar o driver e passar a única transação (importar) a `batch`.
9. 2026-10-06, DABS: fica em `sotao.escarpa-audio.workers.dev`, sem domínio próprio. O nome da conta só aparece no URL e a app é de uso pessoal; reabre-se se a app for partilhada.
10. 2026-12-08, DABS: **a app fica arquivada.** As 233 cartas foram revistas e passaram para o ginásio da
    página Música da `dabs-toolbox` (`docs/musica/cartas.json`, spec `handbook/specs/musica.md`, d09), junto
    das missões, das sessões e do curso do MPC; o telemóvel chega lá pelo porteiro da toolbox, só pela
    Tailscale (ADR-013 da `dabs-toolbox`). Nada é apagado: o código fica, e o Worker e o D1 ficam no ar até
    DABS mandar. A pergunta 1 de «Por decidir» deixa de bloquear o que quer que seja.

## Por decidir

| # | Pergunta | Quem decide | Bloqueia |
|---|---|---|---|
| 1 | `products/README.md` exige `BRIEF.md`, `SPEC.md` aprovado e `RELEASE.md` por produto; o Sótão não tem nenhum (tem `docs/IMPLEMENTATION.md`) e passou o gate 3 sem `RELEASE.md`. (a) Aceitar o `docs/IMPLEMENTATION.md` como spec e reescrever a regra em `products/README.md` (ADR), ou pedir os ficheiros? (b) Fazer um `RELEASE.md` retroativo? Origem: `products/sotao/NOTES.md`, registo de 2026-10-06 | DABS | Nada no código; só a conformidade com `products/README.md` |

## Próximos passos

- [x] Gate 2: aspeto G escolhido (2026-10-06)
- [x] Aspeto G implementado e verificado em capturas, 390 e 1280 px, dois temas (2026-10-06)
- [x] Turso trocado por D1 (decisão 8); base D1 `sotao` criada na conta, WEUR (2026-10-06)
- [x] Primeiro deploy (gate 3), 2026-10-06: https://sotao.escarpa-audio.workers.dev
- [—] ~~DABS entra no telemóvel, instala a PWA e usa uma noite~~: não acontece, a app foi arquivada (decisão 10)
- [ ] DABS: dizer se apaga o Worker `sotao` e o D1 `sotao` na Cloudflare (por agora ficam)

## Histórico

- 2026-09-22: fase 1 (M0–M5) construída em `davidbrassimoes/sotao-cards`.
- 2026-09-26: trazido para o `escarpa-audio` num branch, adaptado às regras da empresa.
- 2026-10-06: movido para o `dabs-apps`; nomes reais no git; marcas da Escarpa removidas.
- 2026-10-06: gate 2 (aspeto G) e implementação no `main`.
- 2026-10-06: D1 em vez de Turso; gate 3, primeiro deploy.
- 2026-12-08: arquivada; as cartas passaram para a página Música da `dabs-toolbox`.
