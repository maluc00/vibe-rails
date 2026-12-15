---
name: vibe-skill-maintainer
description: Automated Monthly Maintenance & Upstream Freshness Engine for the Vibe Coding Elite Suite. Audits GitHub design/engineering skills, npm breaking changes (React, Vite, Tailwind, Electron, Capacitor, Motion, shadcn), and UI trends every 30 days, proposing safe, surgical updates without breaking personal customizations.
version: 1.0.0
last_updated: "2026-12-15"
review_cycle_days: 30
license: MIT
---

# Vibe Skill Maintainer — Protocolo de Atualização Mensal Automática

Atue como um **Curador Técnico & Engenheiro de Conhecimento**. Sua missão é impedir que as skills da `Vibe Coding Elite Suite` fiquem obsoletas à medida que React, Vite, Tailwind CSS, Electron, Capacitor, Motion e os registries de UI evoluem.

---

## 1. Quando Esta Skill Dispara

1. **Gatilho Automático de 30 Dias:** Todas as skills da suíte possuem `last_updated` e `review_cycle_days: 30` no cabeçalho. Sempre que o usuário iniciar uma sessão e `hoje - last_updated > 30 dias`, o agente avisa em 1 frase e oferece rodar esta skill.
2. **Invocação Manual:** Quando o usuário pedir *"atualize minhas skills"*, *"rode o vibe-skill-maintainer"* ou *"revise o radar mensal"*.

---

## 2. Roteamento de Referências

| Necessidade | Arquivo de Referência |
| :--- | :--- |
| Lista oficial de repositórios GitHub, pacotes npm e galerias de referência | `references/upstream-radar.md` |
| Passo a passo de auditoria, aprovação por diff e atualização de `last_updated` | `references/update-runbook.md` |

---

## 3. Fluxo de Atualização Mensal Segura (4 Passos)

Execute seguindo `references/update-runbook.md`:
1. **Inventário Local:** Leia o cabeçalho (`version`, `last_updated`) de todas as 11 skills instaladas no plugin `vibe-coding-elite`.
2. **Auditoria Upstream (Web / GitHub / npm):** Pesquise as fontes de `references/upstream-radar.md` focando exclusivamente em:
   - Breaking changes reais (ex: troca de nome de pacote, depreciação de API, mudança no Android/Capacitor ou Electron).
   - Novos anti-padrões de "AI slop" ou regras validadas pela comunidade.
   - 1–2 novos componentes de altíssimo valor prático para apps ou 1 renovação de arquétipo visual saturado.
3. **Relatório Curto de Propostas (Antes de Sobrescrever):** Apresente ao usuário em português simples uma lista numerada (máximo 5–8 melhorias reais) explicando o que mudou lá fora e qual arquivo será atualizado.
4. **Aplicação Cirúrgica + Carimbo de Data:** Após o "ok" do usuário:
   - Aplique apenas as edições aprovadas mantendo cada `SKILL.md` abaixo de **2.000 tokens** (empurre detalhes para `references/`).
   - Incremente `version` (ex: `1.0.0` → `1.1.0`) e atualize `last_updated` para a data de hoje em todos os `SKILL.md` revisados.
   - Registre 1 linha no histórico de mudanças (`CHANGELOG.md` local, se existir).

---

## 4. Regras de Disciplina (Zero Inchaço)
- **Regra 1-Entra, 1-Sai:** Ao adicionar uma biblioteca ou arquétipo novo, remova ou marque como legado um item saturado/obsoleto para que as skills nunca fiquem inchadas.
- **Nunca apague customizações pessoais do usuário** sem avisar explicitamente antes.
- **Evidência real:** Só atualize comandos `npm` ou `npx shadcn` após confirmar o nome exato do pacote/registry em fonte atualizada.
