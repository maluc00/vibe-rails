# Protocolo de Debugging Sistemático (Causa Raiz em 4 Passos)

Quando um bug aparece no vibe coding, o pior hábito de agentes de IA é entrar em "loop de chute" (mudar 5 arquivos aleatoriamente e criar 3 bugs novos). Este protocolo elimina chutes.

---

## Passo 1 — Reproduzir e Coletar Evidência Exata
Antes de editar qualquer linha de código:
1. Leia a mensagem de erro **inteira** (não só a primeira linha) e identifique o arquivo + linha exata de origem.
2. Verifique em qual camada o erro nasce:
   - **Render / React:** hook condicional, loop infinito em `useEffect`, propriedade `undefined` em array/objeto.
   - **Estado / Dados:** formato inesperado vindo de API, `localStorage` ou banco Dexie/SQLite.
   - **Nativo (Electron/Capacitor):** canal IPC não registrado, permissão ausente, path inválido em produção.
   - **CSS / Layout:** falta de `min-w-0` em flex child, `z-index` preso em stacking context, `100vh` em vez de `100dvh`.

---

## Passo 2 — Formular 1 Hipótese Testável
Declare mentalmente (ou em 1 frase curta):
> *"O erro acontece porque `X` chega como `undefined` quando a lista está vazia, e `Y` chama `.map()` sem valor padrão."*

Se a hipótese não explicar 100% dos sintomas, inspecione o fluxo de dados antes de editar.

---

## Passo 3 — Correção Cirúrgica na Causa Raiz
**Anti-Padrões Estritamente Proibidos:**
- Envolver o bloco quebrado em `try { ... } catch {}` vazio para esconder o erro.
- Usar `setTimeout(..., 500)` para "esperar o estado atualizar" (race condition garantida).
- Desabilitar `React.StrictMode` para esconder um bug de cleanup em `useEffect`.
- Trocar tipos para `any` para calar o TypeScript.

---

## Passo 4 — Prova e Regra dos 3 Strikes
1. Rode `npx tsc --noEmit` e `npm run build` + reproduza o cenário exato que falhava.
2. **Regra dos 3 Strikes:** Se 2 tentativas de correção falharem, **pare imediatamente**, reverta as alterações experimentais, releia a arquitetura do módulo desde o início e explique ao usuário o que foi descoberto antes da 3ª tentativa.
