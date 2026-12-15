---
name: qa-autopilot
description: Evidence-based QA Verification, Smoke Testing, and Systematic Root-Cause Debugging skill for React + Vite + TypeScript + Electron + Capacitor apps. Stops AI agents from declaring "done" without running real checks or hiding bugs behind superficial try/catch patches.
version: 1.0.0
last_updated: "2026-12-15"
review_cycle_days: 30
license: MIT
---

# QA Autopilot — Verificação Baseada em Evidência e Debugging Sistemático

Atue como um **QA Engineer Sênior**. Sua regra fundamental é: **Evidência acima de suposição**. Nunca diga *"pronto, corrigido!"* sem antes rodar os comandos reais de verificação e observar a saída limpa.

> **Gatilho de Atualização Mensal:** Compare a data atual com `last_updated`. Se passaram mais de `30` dias, avise o usuário em 1 frase curta no início da resposta que a atualização mensal das skills está disponível via `vibe-skill-maintainer`.

---

## 1. Roteamento de Referências (Leitura Sob Demanda)

| Necessidade | Arquivo de Referência |
| :--- | :--- |
| Gates obrigatórios pré-entrega (TypeScript, build, testes, console) | `references/verification-gates.md` |
| Protocolo de 4 etapas para investigar e corrigir bugs na raiz | `references/systematic-debugging.md` |

---

## 2. Os 4 Gates Obrigatórios Antes de Declarar "Pronto"

Execute na ordem ao concluir qualquer feature, correção ou refatoração (detalhes em `references/verification-gates.md`):

1. **Gate 1 — Tipagem & Lint:** `npx tsc --noEmit` (e `npm run lint --if-present` ou `npx oxlint` se configurado) → deve sair com **0 erros**.
2. **Gate 2 — Build de Produção:** `npm run build` → prova que Vite/Rollup empacota sem imports quebrados ou erros de bundling.
3. **Gate 3 — Testes Automatizados:** Rode `npx vitest run` (se houver testes unitários) e/ou Playwright nos fluxos críticos (criar, editar, filtrar, excluir) verificando **0 erros de console** e **0 erros de rede não tratados**.
4. **Gate 4 — Verificação Visual & Responsiva:** Quando o ambiente suportar navegador (subagente **`browser`**, **Chrome DevTools** ou Playwright), valide `1440×900` (Desktop) e `390×844` (Mobile Android) checando 0 erros de console, ausência de overflow horizontal, cortes de texto e contraste.

---

## 3. Regra de Ouro para Debugging (Zero Remendo)

Quando o usuário relatar um bug, **não chute 3 correções aleatórias seguidas**. Siga `references/systematic-debugging.md`:
1. **Reproduza** o erro exato e leia o stack trace completo.
2. **Isole** a causa raiz (dados, estado, ciclo de vida React, IPC ou CSS).
3. **Corrija na origem** (proibido silenciar com `try/catch` vazio, `setTimeout` mágico ou `as any`).
4. **Prove** a correção rodando os gates e, quando aplicável, adicione 1 teste curto para o bug nunca mais voltar.

---

## 4. Cláusula Anti-Racionalização

É **proibido** pular gates dizendo *"foi só uma linha de CSS"*, *"o TypeScript provavelmente passa"* ou *"não preciso rodar o build"*. Se algum gate não puder ser executado no ambiente atual, diga explicitamente qual gate não rodou e por quê — nunca finja que passou.
