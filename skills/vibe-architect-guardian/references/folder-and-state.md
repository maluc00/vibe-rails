# Arquitetura por Features, Estado e Limites de Complexidade

Esta estrutura impede que o projeto vire um emaranhado impossível de manter após 10 prompts.

---

## 1. Estrutura de Pastas Padrão (Vite + React + TypeScript)

```text
src/
├── main.tsx                 # Bootstrap: Fontsource + tokens.css + App
├── App.tsx                  # Roteador principal + Providers (MotionConfig, Toaster, QueryClient)
├── styles/
│   └── tokens.css           # Tokens visuais congelados (IMUTÁVEL na fase de lógica)
├── components/
│   └── ui/                  # Primitivos reutilizáveis (shadcn/ui, coss, kokonut)
├── lib/
│   ├── motion.ts            # Constantes globais de animação
│   ├── db.ts                # Cliente Dexie / ponte de dados local
│   ├── native.ts            # Camada de abstração segura para Electron IPC / Capacitor
│   └── utils.ts             # Helpers puros (cn, formatadores de moeda/data)
└── features/
    └── <modulo>/            # Ex: orders, clients, dashboard, settings
        ├── <Modulo>View.tsx # UI pura: recebe props e callbacks, ZERO fetch/IPC/SQLite direto
        ├── use<Modulo>.ts   # Hook controlador: estado, chamadas a db/native, tratamento de erro
        ├── schema.ts        # Schemas Zod + tipos inferidos (`z.infer<typeof ...>`)
        └── components/      # Subcomponentes exclusivos desta feature
```

---

## 2. Regras de Gerenciamento de Estado (Simples e Previsível)

1. **Estado local de UI** *(modal aberto, aba ativa, texto de busca)*: `useState` dentro do componente ou hook da feature.
2. **Estado global leve da aplicação** *(usuário atual, preferências, sidebar, carrinho, filtros compartilhados)*: **Zustand** (`npm i zustand`) em `src/stores/`. Nunca crie 8 React Contexts aninhados que causam re-render no app inteiro.
3. **Dados assíncronos / APIs externas**: **TanStack Query** (`npm i @tanstack/react-query`) para cache, loading, retry e invalidação automática.
4. **Dados locais reativos (Offline-First)**: `useLiveQuery` de `dexie-react-hooks` — atualiza a tela automaticamente quando qualquer registro muda no banco local.
5. **Formulários**: `react-hook-form` + `@hookform/resolvers` + `zod` para validação limpa, mensagens em português e bloqueio automático de clique duplo (`formState.isSubmitting`).

---

## 3. Regra de Ouro contra Arquivos Monolíticos

- **Limite rígido:** Máximo de **250 linhas por arquivo**.
- **Sinais de alerta para dividir imediatamente:**
  - Um componente tem mais de 3 `useEffect` (sinal clássico de código frágil — prefira derivar valores durante o render ou usar event handlers).
  - Uma função tem mais de 40 linhas ou 3 níveis de `if` aninhado (use *early returns*).
  - Um arquivo importa mais de 15 módulos diferentes.

---

## 4. Contrato de Alteração Segura (Zero Regressão)
- Ao editar uma feature existente, leia primeiro `schema.ts` e `use<Modulo>.ts` para entender os contratos de dados antes de modificar qualquer campo.
- Se precisar renomear um campo ou tipo compartilhado, atualize todas as referências e valide imediatamente com `npx tsc --noEmit`.
