# Vibe Rails

Guardrails práticos para programar apps reais com agentes de IA — sem visual genérico, sem código macarrônico e sem quebrar o que já funcionava ontem.

Feito como plugin para o **Google Antigravity** (com foco em **React, Vite, Tailwind CSS, TypeScript, Electron e Capacitor Android**), juntando **1 regra geral (`rules/AGENTS.md`)** e **11 skills carregadas só quando fazem sentido**.

> **English summary:** **Vibe Rails** is an Antigravity plugin for building real apps with AI agents (`React + Vite + Tailwind + TypeScript + Electron + Capacitor`) without UI clichés or fragile spaghetti code. It pairs a lightweight always-on routing rule (`rules/AGENTS.md`) with 11 on-demand skills covering visual exploration (`#playground` -> frozen `DESIGN.md`), modular architecture (`250`-line file cap, strict TS, Git checkpoints), Electron/Android offline-first (`Dexie` + JSON backup), real verification gates, and a 30-day update check. *Main documentation below is in Portuguese.*

---

## Por que isso existe

Quem cria aplicativos conversando com IA costuma esbarrar sempre nos mesmos 4 problemas:

1. A IA já sai escrevendo código antes de entender o que você realmente quer.
2. As telas saem todas com a mesma cara padrão (e sem estados de vazio, erro ou carregamento).
3. Depois de alguns pedidos, os arquivos ficam enormes e qualquer alteração nova quebra uma tela antiga.
4. O agente diz *"pronto, corrigido!"* sem ter rodado nem o build para conferir.

O **Vibe Rails** coloca trilhos simples para evitar esses problemas — mas sem travar quando você só quer um ajuste rápido de texto, cor ou espaçamento.

---

## Como o agente decide o que usar

O arquivo [`rules/AGENTS.md`](./rules/AGENTS.md) lê o seu pedido e escolhe só o que precisa para aquela tarefa:

```mermaid
flowchart TD
    U["Seu pedido no chat"] --> A{"Ajuste simples? (texto, cor, ícone, 1 arquivo)"}
    A -- "Sim" --> AG["Vai direto ao ponto (sem cerimônia)"]
    AG --> QA["qa-autopilot: confere TypeScript e build"]

    A -- "Não" --> B{"Ideia ainda aberta?"}
    B -- "Sim" --> IM["interview-me: 1 pergunta por vez"]
    B -- "Não" --> C{"Tela nova, redesign ou gráfico?"}
    IM --> C

    C -- "Sim" --> UI["super-ui-designer: Playground -> DESIGN.md"]
    C -- "Não" --> ARQ["vibe-architect-guardian: plano, Git e módulos"]
    UI --> ARQ

    ARQ --> D{"Mexe em código compartilhado ou regra crítica?"}
    D -- "Sim" --> CRIT["what-could-break / poka-yoke / tdd"]
    D -- "Não" --> E{"Electron, Android ou modo offline?"}
    CRIT --> E

    E -- "Sim" --> NAT["native-bridge-pro: native.ts + Dexie + backup"]
    E -- "Não" --> F{"Vai usar banco SQL ou API externa?"}
    NAT --> F

    F -- "Sim" --> BACK["database-design / api-patterns"]
    F -- "Não" --> QA
    BACK --> QA
```

### Quatro combinados que valem o tempo todo

- **Fala clara e sincera:** O agente explica decisões em português simples e avisa quando uma ideia tem risco técnico, de segurança ou de manutenção (sem concordar só para agradar).
- **Agilidade em ajustes pequenos:** Pedidos simples vão direto para o código; `interview-me`, `what-could-break` e `tdd` não disparam à toa.
- **Visual congelado (`DESIGN.md`):** Depois que você aprova o layout no `#playground`, cores, fontes e estrutura ficam travados em `DESIGN.md` e `src/styles/tokens.css`.
- **Sem "pronto" no chute:** Toda entrega passa por verificação real (`npx tsc --noEmit`, `npm run build` e checagem visual quando houver interface).

---

## As 11 Skills

Cada skill só entra no contexto da conversa quando o assunto aparece. Os detalhes longos ficam guardados nas subpastas `references/` e só são abertos se precisarem.

### Base do dia a dia (5 skills)

| Skill | O que faz | Quando entra |
| :--- | :--- | :--- |
| **[`super-ui-designer`](./skills/super-ui-designer/SKILL.md)** | Monta um `#playground` com 4–6 direções visuais para você escolher antes da lógica, congela o estilo em `DESIGN.md` e garante os 11 estados reais de tela (vazio, busca sem resultado, carregando, parcial, erro com retry, offline, desfazer, etc.). | App novo, tela nova, redesign, gráficos ou animações. |
| **[`vibe-architect-guardian`](./skills/vibe-architect-guardian/SKILL.md)** | Alinha um plano curto antes de codar, organiza o código por pastas de funcionalidade (`features/`), limita arquivos a 250 linhas, barra `any` / `@ts-ignore` e cria commits de checkpoint no Git antes de mudanças grandes. | Nova funcionalidade, planejamento ou reorganização de código. |
| **[`native-bridge-pro`](./skills/native-bridge-pro/SKILL.md)** | Isola chamadas nativas em `src/lib/native.ts`, configura IPC seguro no Electron, trata `safe-area` e botão Voltar no Android (Capacitor 7/8), usa Dexie offline-first com exportação/restauração JSON e impede segredos em `VITE_*`. | Recursos de desktop/Android, banco offline ou empacotamento de release. |
| **[`qa-autopilot`](./skills/qa-autopilot/SKILL.md)** | Roda `tsc`, lint, `build`, testes e validação visual em desktop (`1440×900`) e celular (`390×844`). Em bugs, exige achar a causa raiz e para para repensar após 2 tentativas falhas. | Fim de qualquer tarefa ou investigação de erro. |
| **[`vibe-skill-maintainer`](./skills/vibe-skill-maintainer/SKILL.md)** | Revisa mudanças nos pacotes da stack (`React`, `Vite`, `Tailwind`, `Electron`, `Capacitor`, `Motion`, `shadcn`) e propõe atualizações pequenas para manter as 11 skills em dia. | Quando você pede *"atualize minhas skills"* ou após 30 dias da última revisão. |

### Sob demanda (6 skills)

| Skill | O que faz | Quando entra |
| :--- | :--- | :--- |
| **[`interview-me`](./skills/interview-me/SKILL.md)** | Faz uma pergunta por vez (já trazendo um palpite para você concordar ou corrigir) até a ideia ficar clara. | Ideia nova ainda vaga ou com decisões abertas. |
| **[`what-could-break`](./skills/what-could-break/SKILL.md)** | Verifica o que uma mudança pode quebrar fora do arquivo editado (dados antigos, outros módulos, formatos JSON) antes de mexer. | Alterações em código compartilhado ou estruturas já salvas. |
| **[`poka-yoke`](./skills/poka-yoke/SKILL.md)** | Usa tipos e estados para tornar erros graves impossíveis de compilar, em vez de depender de comentário avisando "não faça isso". | Dinheiro, login/permissões, exclusões e migrações. |
| **[`tdd`](./skills/tdd/SKILL.md)** | Escreve o teste antes do código para travar o comportamento esperado. | Regras de negócio complexas, cálculos e bugs recorrentes. |
| **[`database-design`](./skills/database-design/SKILL.md)** | Ajuda a escolher banco e ORM e modelar tabelas, índices e migrações limpas. | Quando o projeto cresce além do armazenamento local para SQL/nuvem. |
| **[`api-patterns`](./skills/api-patterns/SKILL.md)** | Orienta estilo de API (REST/tRPC/GraphQL), paginação, versionamento, rate-limit e formato de erros. | Quando o app ganha backend próprio ou integrações maiores. |

---

## Como os projetos ficam organizados

```text
meu-app/
├── DESIGN.md                  # Visual aprovado (não é alterado ao implementar lógica)
└── src/
    ├── styles/tokens.css      # Cores, fontes e espaçamentos do tema escolhido
    ├── lib/
    │   ├── db.ts              # Banco local (Dexie) com migrações versionadas
    │   ├── native.ts          # Ponte única para Electron e Capacitor
    │   └── motion.ts          # Transições padrão
    └── features/<modulo>/
        ├── <Modulo>View.tsx   # Só interface (recebe dados e eventos por props)
        ├── use<Modulo>.ts     # Estado, regras e chamadas de dados
        └── schema.ts          # Validação com Zod
```

---

## Exemplos do que pedir no chat

- **Começar algo do zero:**
  > *"Quero fazer um app [Desktop Electron / Android] para [sua ideia]. Se faltar alguma coisa importante, me pergunta antes; depois monta um plano curto e gera o Playground Visual com 4 opções antes da lógica."*
- **Criar uma função nova:**
  > *"Adiciona [função X] seguindo o DESIGN.md. Salva um checkpoint no Git antes, confere se não quebra nada compartilhado e roda a verificação no final."*
- **Ajuste rápido:**
  > *"Troca o texto desse botão para [Y] e dá um pouco mais de espaço entre os cards."*
- **Corrigir bug:**
  > *"Usa o qa-autopilot para descobrir a causa raiz desse erro e me mostra o teste/build passando."*
- **Atualizar as skills:**
  > *"Atualize minhas skills"*

---

## Como instalar

No Windows (PowerShell), clone direto na pasta de plugins do Antigravity:

```powershell
git clone https://github.com/maluc00/vibe-rails.git "$env:USERPROFILE\.gemini\config\plugins\vibe-rails"
```

Depois abra o Antigravity (ou atualize a aba **Customizations / Plugins**). O plugin já vem ligado e o `rules/AGENTS.md` passa a valer automaticamente.

Para enviar edições locais se você fizer seu próprio fork:

```powershell
git -C "$env:USERPROFILE\.gemini\config\plugins\vibe-rails" add .
git -C "$env:USERPROFILE\.gemini\config\plugins\vibe-rails" commit -m "chore: atualiza skills"
git -C "$env:USERPROFILE\.gemini\config\plugins\vibe-rails" push
```
