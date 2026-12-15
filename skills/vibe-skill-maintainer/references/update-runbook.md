# Runbook de Atualização Mensal (Execução Passo a Passo)

Este runbook garante que a atualização mensal seja rápida (~15–20 minutos com o agente), segura e sem regressões.

---

## Passo 1 — Checagem de Idade das Skills
Verifique o campo `last_updated` (e `review_cycle_days: 30`) nas **11 skills** instaladas em `~/.gemini/config/plugins/vibe-coding-elite/skills/`:
- `super-ui-designer/SKILL.md`
- `vibe-architect-guardian/SKILL.md`
- `native-bridge-pro/SKILL.md`
- `qa-autopilot/SKILL.md`
- `vibe-skill-maintainer/SKILL.md`
- `interview-me/SKILL.md`
- `what-could-break/SKILL.md`
- `poka-yoke/SKILL.md`
- `tdd/SKILL.md`
- `database-design/SKILL.md`
- `api-patterns/SKILL.md`

---

## Passo 2 — 4 Perguntas de Auditoria (Pesquisa Focada)
Pesquise na web/GitHub respondendo objetivamente:
1. **Stack & Pacotes:** Algum pacote principal (`motion`, `recharts`, `shadcn`, `capacitor`, `electron`, `tailwindcss`, `dexie`) mudou de nome, import ou lançou breaking change no último mês?
2. **Android / Google Play / Electron:** Houve mudança de API obrigatória (ex: nova versão do Android SDK, política de permissões, mudança de segurança no Electron)?
3. **Design & Registries:** Algum estilo de `archetypes.md` virou clichê saturado? Algum registry novo compatível com shadcn CLI se destacou para apps funcionais?
4. **Agentes & Prompts:** `obra/superpowers`, `pbakaus/impeccable`, `emilkowalski/skills` ou `anthropics/skills` publicaram alguma regra nova de alto impacto?

---

## Passo 3 — Relatório de Aprovação para o Usuário (Leigo-Friendly)
Apresente um resumo curto antes de editar qualquer arquivo:

```markdown
### Revisão Mensal das Skills ([Mês/Ano])
1. **[Skill afetada]**: O que mudou lá fora → O que vou atualizar em `[arquivo]`.
2. **[Skill afetada]**: ...
3. **Sem mudanças necessárias em:** [lista das skills já em dia].

Posso aplicar essas atualizações e renovar o ciclo de 30 dias?
```

---

## Passo 4 — Aplicação e Validação Final
Após aprovação do usuário:
1. Aplique as edições nos arquivos `references/*.md` e, só se necessário, no `SKILL.md`.
2. Confirme que nenhum `SKILL.md` ultrapassou **180 linhas** (para manter consumo mínimo de contexto).
3. Atualize `last_updated: "YYYY-MM-DD"` (data atual) e incremente `version` em todas as skills revisadas.
4. Opcional (se o usuário pedir): rode um teste rápido gerando um mini `/design-playground` fictício para confirmar que as novas regras funcionam sem conflito.
