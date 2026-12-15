# Vibe Coding Elite — Plugin Global para Antigravity

> **Construa aplicativos reais em React, Vite, Tailwind CSS, TypeScript, Electron (Desktop) e Capacitor 7/8 (Android) sem código macarrônico, sem visual genérico de IA e sem remendos que quebram o app amanhã.**

![Stack](https://img.shields.io/badge/Stack-React%20%7C%20Vite%20%7C%20Tailwind%20%7C%20TS-0F172A?style=flat-square)
![Targets](https://img.shields.io/badge/Plataformas-Web%20%7C%20Electron%20%7C%20Android%20(Capacitor)-0284C7?style=flat-square)
![Skills](https://img.shields.io/badge/Skills-11%20Modulares%20%2B%20Maestro-10B981?style=flat-square)
![Ciclo](https://img.shields.io/badge/Manutenção-Ciclo%2030%20dias-6366F1?style=flat-square)

Este repositório é um **plugin nativo do Antigravity** pensado para criadores não-programadores (*vibe coders*). Ele substitui centenas de regras genéricas conflitantes por **1 maestro sempre ativo (`rules/AGENTS.md`)** e **11 skills cirúrgicas** carregadas apenas quando necessário — mantendo o contexto da IA leve, rápido e previsível.

---

## Como o Maestro Decide Cada Passo

O arquivo [`rules/AGENTS.md`](./rules/AGENTS.md) funciona como o maestro do projeto: ele lê seu pedido, evita burocracia em ajustes pequenos e aciona a skill certa apenas na hora certa.

```mermaid
flowchart TD
    U["Seu pedido no chat"] --> A{"Ajuste simples? (texto, cor, ícone, 1 arquivo)"}
    A -- "Sim" --> AG["Modo Ágil: vai direto ao ponto"]
    AG --> QA["qa-autopilot: tsc + build + prova"]

    A -- "Não (novo app, feature ou bug)" --> B{"Ideia ainda aberta ou ambígua?"}
    B -- "Sim" --> IM["interview-me: 1 pergunta por vez com palpite"]
    B -- "Não" --> C{"Novo app, tela, redesign ou gráfico?"}
    IM --> C

    C -- "Sim" --> UI["super-ui-designer: Playground 4-6 variações e DESIGN.md"]
    C -- "Não" --> ARQ["vibe-architect-guardian: plano curto, checkpoint Git e teto 250 linhas"]
    UI --> ARQ

    ARQ --> D{"Mexe em código compartilhado, dados ou regra crítica?"}
    D -- "Sim" --> CRIT["what-could-break / poka-yoke / tdd"]
    D -- "Não" --> E{"Electron, Android ou banco offline?"}
    CRIT --> E

    E -- "Sim" --> NAT["native-bridge-pro: src/lib/native.ts, Dexie e Backup JSON"]
    E -- "Não" --> F{"Escala para SQL, nuvem ou API?"}
    NAT --> F

    F -- "Sim" --> BACK["database-design / api-patterns"]
    F -- "Não" --> QA
    BACK --> QA
```

---

## Os 4 Pilares do Maestro

1. **Comunicação Direta + Anti-Bajulação:** Explica decisões importantes em português simples (1–2 frases) e nunca concorda só para agradar — se uma ideia gerar risco de segurança, custo ou manutenção, a IA avisa antes e propõe o caminho seguro.
2. **Regra de Agilidade:** Em ajustes pequenos (trocar texto, cor, espaçamento ou consertar 1 arquivo isolado), a IA **não** dispara entrevistas longas nem cerimônias pesadas (`interview-me`, `what-could-break` e `tdd` ficam desligados).
3. **Contrato Visual Imutável (`DESIGN.md`):** Depois que você escolhe o visual no `#playground`, paleta, fontes e layout são congelados em `DESIGN.md` e `src/styles/tokens.css` — implementar lógica nunca desfigura o design aprovado.
4. **Evidência Acima de Suposição:** A IA é proibida de dizer *"pronto!"* sem rodar `npx tsc --noEmit`, `npm run build` e validar visualmente (Desktop `1440×900` e Mobile `390×844`) quando aplicável.

---

## Mapa das 11 Skills

> **Custo zero de ruído:** Todas as skills usam carregamento progressivo — apenas título e descrição ficam no índice; o conteúdo completo e os manuais em `references/` só são lidos quando a tarefa pede.

### 1. Skills Núcleo (Usadas na maioria dos projetos)

| Skill | O que faz na prática | Quando entra em ação | Proteção / Diferencial |
| :--- | :--- | :--- | :--- |
| **[`super-ui-designer`](./skills/super-ui-designer/SKILL.md)** | Cria interfaces com identidade própria, 9 arquétipos visuais, 8 arquiteturas de layout, Motion 60fps e gráficos limpos. | Novo app, nova tela, redesign, gráficos ou animações. | Gera o **Playground Visual (`#playground`)** com 4–6 variações antes da lógica e cobre **11 estados reais de UI** (vazio, filtro vazio, loading, parcial, erro recuperável, offline, undo, etc.). |
| **[`vibe-architect-guardian`](./skills/vibe-architect-guardian/SKILL.md)** | Planeja antes de codar, organiza por módulos (`features/`) e cria checkpoints de segurança no Git ("salvar jogo"). | Nova feature, planejamento, estado global ou refatoração. | Impõe teto de **250 linhas por arquivo**, separa UI pura (`*View.tsx`) de lógica (`use*.ts`) e bloqueia `any`, `@ts-ignore` e *over-engineering*. |
| **[`native-bridge-pro`](./skills/native-bridge-pro/SKILL.md)** | Faz o mesmo app rodar com segurança no Electron (Windows/macOS/Linux) e Capacitor 7/8 (Android 14–16), mesmo sem internet. | Recursos nativos, banco local offline ou build `.exe`/`.apk`/`.aab`. | Centraliza tudo em `src/lib/native.ts`, usa **Dexie** + **Backup/Restore JSON com Zod**, respeita `safe-area` e botão Voltar no Android e proíbe segredos em `VITE_*`. |
| **[`qa-autopilot`](./skills/qa-autopilot/SKILL.md)** | Roda a esteira real de verificação pré-entrega (adaptada para Windows PowerShell) e investiga bugs na causa raiz. | Ao concluir qualquer tarefa ou investigar um bug. | Aplica a **Regra dos 3 Strikes** (se 2 tentativas falharem, para e reanalisa a arquitetura) e proíbe `try/catch` vazio ou "chutes". |
| **[`vibe-skill-maintainer`](./skills/vibe-skill-maintainer/SKILL.md)** | Audita mudanças reais em React, Vite, Tailwind, Electron, Capacitor, Motion e registries de UI, propondo atualizações cirúrgicas. | Aviso automático após **30 dias** (`last_updated`) ou quando você pedir *"atualize minhas skills"*. | Monitora todas as **11 skills**, respeita a regra *1-entra, 1-sai* para nunca inchar e só aplica alterações após seu "ok". |

### 2. Skills Complementares (Ativadas apenas sob demanda)

| Skill | O que faz na prática | Quando entra em ação | Quando fica quieta |
| :--- | :--- | :--- | :--- |
| **[`interview-me`](./skills/interview-me/SKILL.md)** | Faz **1 pergunta por vez com um palpite** para descobrir o que você realmente precisa antes de planejar ou desenhar. | Ideia nova ainda aberta, vaga ou com decisões de produto em aberto. | Nunca roda em ajustes simples ou pedidos já específicos. |
| **[`what-could-break`](./skills/what-could-break/SKILL.md)** | Mapeia o "raio de explosão" fora do arquivo editado (dados salvos, contratos JSON, outros módulos) e prova a segurança rodando código real. | Antes de mexer em código compartilhado, schemas salvos ou múltiplos arquivos interligados. | Nunca roda em edições isoladas ou ajustes cosméticos. |
| **[`poka-yoke`](./skills/poka-yoke/SKILL.md)** | Blinda áreas críticas usando o sistema de tipos e máquinas de estado para tornar erros impossíveis de compilar. | Fluxos sensíveis: dinheiro, autenticação, permissões, deleção e migrações. | Não complica telas simples de leitura ou UI comum. |
| **[`tdd`](./skills/tdd/SKILL.md)** | Escreve o teste antes da implementação (*red-green-refactor*) para garantir lógica matemática e regras de negócio blindadas. | Regras de negócio complexas, cálculos financeiros ou correção de bugs críticos. | Nunca roda em ajustes simples ou mudanças visuais. |
| **[`database-design`](./skills/database-design/SKILL.md)** | Ajuda a escolher banco e ORM (PostgreSQL, Neon, Turso, SQLite, Drizzle, Prisma) e modelar índices e migrações limpas. | Quando o projeto escala além do offline-first (Dexie) para banco SQL ou nuvem. | Fica inativa enquanto o app for puramente local. |
| **[`api-patterns`](./skills/api-patterns/SKILL.md)** | Define contratos limpos de API (REST/tRPC/GraphQL), paginação, versionamento, rate-limit e formato padrão de erros. | Quando o app passa a ter backend próprio ou integrações externas estruturadas. | Fica inativa em apps sem camada de API customizada. |

---

## Como um App Nasce e Escala Neste Padrão

```text
1. DESCOBERTA (se aberto)      -> interview-me esclarece objetivo e restrições
2. EXPLORAÇÃO VISUAL (#playground) -> 4–6 variações (Desktop + Mobile 390px) para você escolher
3. CONGELAMENTO (Lock Protocol) -> DESIGN.md + src/styles/tokens.css + checkpoint inicial no Git
4. CONSTRUÇÃO MODULAR          -> src/features/<modulo>/ (*View.tsx + use*.ts + schema.ts)
5. BLINDAGEM & PROVA           -> checkpoint Git -> edits -> tsc + build + browser/DevTools
```

Estrutura padrão que o agente mantém nos seus projetos para nada virar bagunça:

```text
meu-app/
├── DESIGN.md                  # Contrato visual congelado (não muda ao codar lógica)
└── src/
    ├── styles/tokens.css      # Cores, fontes e raios do arquétipo aprovado
    ├── lib/
    │   ├── db.ts              # Dexie offline-first + migrações versionadas
    │   ├── native.ts          # Ponte única para Electron IPC / Capacitor Android
    │   └── motion.ts          # Curvas e molas padrão a 60fps
    └── features/<modulo>/
        ├── <Modulo>View.tsx   # UI pura (sem fetch, IPC ou banco misturado)
        ├── use<Modulo>.ts     # Lógica, estado e tratamento de erro
        └── schema.ts          # Validação Zod na fronteira dos dados
```

---

## Prompts Prontos para o Dia a Dia

Copie e adapte no chat do Antigravity:

- **Começar um aplicativo do zero:**
  > *"Quero criar um app [Desktop Electron / Android Capacitor] para [descreva sua ideia]. Se faltar alguma decisão importante, me entreviste antes; depois planeje a arquitetura e gere o Playground Visual com 4 variações antes de codar a lógica."*
- **Adicionar uma funcionalidade sem quebrar o que já existe:**
  > *"Adicione a função [X] seguindo o DESIGN.md congelado. Crie um checkpoint no Git antes, verifique o impacto no código compartilhado e rode os gates completos ao final."*
- **Fazer um ajuste rápido de visual ou texto:**
  > *"Mude o texto do botão [X] para [Y] e aumente o espaçamento desse card. Ajuste direto, sem cerimônia."*
- **Investigar e corrigir um bug de verdade:**
  > *"Use o qa-autopilot para encontrar a causa raiz desse erro e prove que foi corrigido sem esconder o problema."*
- **Revisar e atualizar as skills (todo mês):**
  > *"Atualize minhas skills"* *(ou *"Rode o vibe-skill-maintainer"*)*

---

## Instalação e Backup

### Instalar em outro computador (Windows PowerShell)

```powershell
git clone https://github.com/maluc00/vibe-coding-elite.git "$env:USERPROFILE\.gemini\config\plugins\vibe-coding-elite"
```

Depois, abra o Antigravity (ou atualize a lista de Plugins em **Customizations / Plugins**). O plugin já nasce ativado e o Maestro passa a valer automaticamente.

### Backup das skills anteriores

Neste ambiente, as 584 skills anteriores foram preservadas fora da pasta de carregamento automático em:
`~/.gemini/skills_archive_2026-12-15/`

### Enviar atualizações futuras para o GitHub

```powershell
git -C "$env:USERPROFILE\.gemini\config\plugins\vibe-coding-elite" add .
git -C "$env:USERPROFILE\.gemini\config\plugins\vibe-coding-elite" commit -m "chore: atualiza skills"
git -C "$env:USERPROFILE\.gemini\config\plugins\vibe-coding-elite" push
```
