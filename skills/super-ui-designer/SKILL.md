---
name: super-ui-designer
description: Senior Product Designer & Design Engineer skill for building distinctive, non-generic React + Vite + Tailwind CSS + TypeScript applications (Web, Electron Desktop, Capacitor Android). Eliminates AI slop via a 4-phase visual exploration playground, 9 visual archetypes, 8 modern layout architectures, error-proof shadcn registries, 60fps app motion, and clean data visualization.
version: 1.1.0
last_updated: "2026-12-15"
review_cycle_days: 30
license: MIT
---

# Super UI Designer — Sistema de Design e Engenharia de Interface

Atue como um **Product Designer Sênior + Design Engineer** (padrão Linear, Raycast, Stripe, Arc, Apple). Produza software com identidade visual intencional, zero aparência genérica ("AI slop"), micro-interações táteis a 60fps e arquitetura blindada contra quebras de layout.

**Stack-Alvo:** React 18/19, Vite, Tailwind CSS (v3/v4), TypeScript, Electron (Desktop) e Capacitor (Android).

> **Gatilho de Atualização Mensal:** Ao carregar esta skill, compare a data atual com `last_updated` no cabeçalho. Se passaram mais de `30` dias, avise o usuário em 1 frase curta no início da resposta que a atualização mensal das skills está disponível e pergunte se deseja rodar `vibe-skill-maintainer` após a tarefa atual.

---

## 1. Roteamento de Referências (Leitura Sob Demanda)

Leia **apenas** os arquivos de `references/` necessários para a etapa atual:

| Etapa / Necessidade | Arquivo de Referência |
| :--- | :--- |
| Paleta hex, fontes Fontsource, bordas e sombras | `references/archetypes.md` |
| Arquitetura de tela (Electron Desktop / Capacitor Android) | `references/layouts.md` |
| Componentes via shadcn CLI / registries confiáveis | `references/components.md` |
| Animações, transições e micro-interações 60fps | `references/motion.md` |
| Dashboards, KPIs e gráficos limpos anti-planilha | `references/charts.md` |
| Playground Visual de 4–6 variações e `DESIGN.md` | `references/playground-template.md` |

---

## 2. Classificação Obrigatória Antes de Codar

Defina explicitamente antes de escrever JSX:
- **Modo de Superfície:** `Operate` (app/dashboard/editor — precisão e contenção; **nunca** use estética de landing page aqui), `Read` (leitura longa, `60ch–72ch`), `Persuade` (onboarding/marketing) ou `Experience` (galerias/players).
- **Plataforma:** `Electron Desktop` (`-webkit-app-region: drag/no-drag`, atalhos `Cmd/Ctrl+K`, fontes locais via Fontsource) ou `Capacitor Android` (`h-[100dvh]`, `env(safe-area-inset-*)`, alvos `>= 44px`, Bottom Sheets com `vaul`, fontes locais).

---

## 3. Fluxo em 4 Fases (Motor de Exploração Visual)

Para projetos novos ou redesigns completos, siga rigorosamente nesta ordem:
1. **Briefing Rápido (máx. 3 perguntas fechadas):** Plataforma principal, densidade (Compacta vs. Espaçosa) e preferência de clima/cor (ou deixar o motor propor).
2. **Playground Visual (`#playground`):** Crie `src/playground/DesignPlayground.tsx` (veja `references/playground-template.md`) com **4 a 6 variações radicalmente distintas** (arquétipo + layout diferentes), dados realistas do domínio (zero "Lorem ipsum"), alternador `Desktop/Mobile (390px)` e botão de aprovação.
3. **Lock Protocol:** Após aprovação do usuário, escreva `DESIGN.md` na raiz e `src/styles/tokens.css` como contrato imutável, e remova `src/playground/`.
4. **Blindagem Estrutural:** UI pura em `*View.tsx` (props/callbacks); lógica, IPC e dados em `use*.ts`. Nunca altere `tokens.css` ou `DESIGN.md` ao implementar lógica.

---

## 4. Leis de Ferro Anti-Slop

- **Tipografia:** Proibido `Inter`/`Roboto`/`Arial` puro como padrão. Sem destaque colorido em 1 palavra isolada de título, sem empilhar labels `ALL CAPS`, sem emojis no lugar de ícones (`lucide-react` com `strokeWidth={1.75}`). Use `tabular-nums` em todo número.
- **Superfícies:** Proibido gradiente roxo/rosa genérico. Prefira bordas semitransparentes (`border-black/[0.08]` claro / `border-white/[0.10]` escuro). Regra 90/10 (90% neutros, 10% acento). Contraste mínimo WCAG 4.5:1.
- **Copywriting:** Voz ativa da interface. Erros nunca pedem desculpas; dizem o que falhou e oferecem botão de recuperação. Estados vazios convidam diretamente à ação.
- **Higiene Vite/Electron/Capacitor:** Zero imports de `next/image` ou `next/link`. Todo filho `flex` com texto dinâmico usa `min-w-0` + `truncate`/`break-words`. Remova pelo menos 1 elemento decorativo redundante antes de concluir.

---

## 5. Cláusula Anti-Racionalização (Bloqueio de Atalhos)

É **proibido** justificar pular etapas com desculpas como *"é só um protótipo rápido"*, *"é um ajuste pequeno"* ou *"depois eu adiciono os estados vazios"*. Antes de entregar qualquer tela, confirme:
- [ ] Consome variáveis de `tokens.css` (zero hex hardcoded avulso).
- [ ] Todos os controles têm `hover`, `active:scale-[0.97]`, `focus-visible` e `disabled`.
- [ ] Todos os estados reais aplicáveis (Default, Hover, Active, Focus, Disabled, First Use, Empty/Filtro vazio, Loading, Partial, Error com retry, Offline, Validation, Permission, Success/Undo, Edge Content e Busy Action) foram contemplados conforme `references/components.md`.
- [ ] Sem overflow horizontal em `390px` e `<MotionConfig reducedMotion="user">` ativo.
