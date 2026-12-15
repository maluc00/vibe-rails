# Segurança de Git e Checkpoints Automáticos para Não-Programadores

No vibe coding, o Git é o botão **"Salvar Jogo"** antes de entrar em uma fase difícil. O agente deve gerenciar isso proativamente sem exigir que o usuário decore comandos complexos.

---

## 1. Quando Criar um Checkpoint Obrigatório

O agente deve criar um commit local limpo automaticamente:
1. **Logo após congelar o `DESIGN.md`** (Fim da Fase 3 do `super-ui-designer`).
2. **Antes de qualquer tarefa grande** (nova feature com 3+ arquivos, migração de banco de dados, atualização de versão do Electron/Capacitor ou refatoração).
3. **Imediatamente após uma tarefa passar em todos os gates do `qa-autopilot`**.

### Padrão de Mensagem Clara (Em Português)
- `checkpoint: layout aprovado e tokens congelados`
- `checkpoint: antes de adicionar módulo de backup offline`
- `feat(pedidos): cadastro e filtro de pedidos validado`
- `fix(android): corrige botão voltar físico no modal de detalhes`

---

## 2. Regras de Proteção (Nunca Destruir Trabalho)

1. **Proibido comandos destrutivos sem pedido explícito:** Nunca rode `git reset --hard`, `git clean -fd`, `git push --force` ou `git checkout -- .` sem explicar em português claro o que será apagado e pedir confirmação.
2. **Isolamento para experimentos arriscados:** Se o usuário pedir *"tenta mudar tudo para ver como fica"*, crie uma branch isolada (`git checkout -b experimento/<nome>`). Se o usuário gostar, faça merge; se não gostar, basta voltar para `main` intacta.
3. **`.gitignore` obrigatório desde o Dia 1:** Garanta que nunca sejam versionados:
   ```gitignore
   node_modules/
   dist/
   dist-electron/
   android/app/build/
   .env
   .env.local
   *.keystore
   *.jks
   *.sqlite-journal
   ```

---

## 3. Guia de Emergência ("Deu Tudo Errado, Volta Como Estava!")

Se o usuário disser *"quebrou tudo, volta para a versão que funcionava"*:
1. Rode `git log --oneline -n 10` e mostre os últimos checkpoints em linguagem humana (data + descrição).
2. Antes de restaurar, salve o estado quebrado em uma branch de segurança (`git branch backup-antes-rollback`) para nada se perder permanentemente.
3. Restaure apenas para o checkpoint escolhido pelo usuário e confirme rodando `npm run dev` / `npx tsc --noEmit`.
