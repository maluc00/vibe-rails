# Vibe Coding Elite — Plugin Global para Antigravity

Pacote unificado com as regras **Maestro** (`rules/AGENTS.md`) e **11 skills modulares** para criar aplicativos reais em **React + Vite + Tailwind CSS + TypeScript + Electron (Desktop) + Capacitor (Android)** sem aparência genérica de IA, sem remendos frágeis e com verificação real antes de cada entrega.

## Estrutura do Plugin

- `rules/AGENTS.md` — Regras globais **Maestro** (ativas automaticamente enquanto o plugin estiver ligado), com roteamento sob demanda e proteção de agilidade para ajustes simples.
- `skills/` — 11 skills carregadas sob demanda:
  - **5 Skills Núcleo:**
    1. `super-ui-designer` — Design sênior, Playground Visual (`#playground`), `DESIGN.md`, Motion 60fps, gráficos limpos e contrato completo dos 11 estados reais de UI.
    2. `vibe-architect-guardian` — Planejamento curto antes do código, estrutura por `features/`, teto de 250 linhas por arquivo, TypeScript anti-slop e checkpoints Git.
    3. `native-bridge-pro` — Electron IPC seguro, Capacitor 7/8 Android edge-to-edge, banco offline-first (Dexie) + backup JSON e proteção de segredos.
    4. `qa-autopilot` — Gates reais de verificação no Windows PowerShell (`tsc`, `lint`, `build`, testes, validação visual) e debugging sistemático (Regra dos 3 Strikes).
    5. `vibe-skill-maintainer` — Revisão mensal automática (ciclo de 30 dias) monitorando todas as 11 skills.
  - **6 Skills Complementares:**
    6. `interview-me` — Entrevista 1 pergunta por vez com palpite quando uma ideia nova ainda está aberta.
    7. `what-could-break` — Mapeamento de raio de explosão antes de mexer em código compartilhado ou dados salvos.
    8. `poka-yoke` — Blindagem por tipos/estados para tornar erros críticos (dinheiro, auth, deleção, migrações) impossíveis.
    9. `tdd` — Desenvolvimento guiado por testes para regras de negócio e cálculos complexos.
    10. `database-design` — Modelagem e escolha de banco/ORM quando o projeto escalar para SQL/nuvem.
    11. `api-patterns` — Contratos, versionamento, paginação e segurança de APIs externas/backend.

## Backup das Skills Anteriores

Todas as 584 skills anteriores foram preservadas em:
`~/.gemini/skills_archive_2026-12-15/`

## Manutenção Mensal

Todas as 11 skills possuem `last_updated` e `review_cycle_days: 30`. Após 30 dias, o agente avisará automaticamente ou você pode pedir diretamente no chat:
> *"Atualize minhas skills"* ou *"Rode o vibe-skill-maintainer"*.
