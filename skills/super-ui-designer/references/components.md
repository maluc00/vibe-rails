# Ecossistema de Componentes & Registries "À Prova de Erro para IA"

Prefira sempre o modelo **copy-owned via shadcn CLI** (o código entra em `src/components/` e pertence ao projeto), evitando bibliotecas monolíticas difíceis de estilizar.

---

## 1. Configuração Recomendada do `components.json`

Configure os namespaces confiáveis no `components.json` da raiz do projeto Vite antes de adicionar componentes:

```json
{
  "$schema": "https://ui.shadcn.com/schema.json",
  "style": "new-york",
  "rsc": false,
  "tsx": true,
  "tailwind": {
    "config": "",
    "css": "src/index.css",
    "baseColor": "neutral",
    "cssVariables": true
  },
  "aliases": {
    "components": "@/components",
    "utils": "@/lib/utils",
    "ui": "@/components/ui",
    "lib": "@/lib",
    "hooks": "@/hooks"
  },
  "registries": {
    "@kokonutui": "https://kokonutui.com/r/{name}.json",
    "@motion-primitives": "https://motion-primitives.com/r/{name}.json",
    "@animate-ui": "https://animate-ui.com/r/{name}.json",
    "@cult-ui": "https://cult-ui.com/r/{name}.json",
    "@magicui": "https://magicui.design/r/{name}.json"
  }
}
```
> **Atenção:** `"rsc": false` é obrigatório em projetos Vite / Electron / Capacitor para impedir que a CLI injete diretivas e padrões exclusivos de Next.js App Router. Em projetos legados que ainda usem Tailwind v3, preencha `"config": "tailwind.config.ts"` em vez de `""`.

---

## 2. Matriz de Decisão de Registries (2025/2026)

| Camada | Biblioteca / Registry | Uso Ideal | Risco p/ IA | Comando / Origem |
| :--- | :--- | :--- | :--- | :--- |
| **Base Estrutural** | **shadcn/ui** | Botões, dialogs, selects, tabs, forms, cards, tables. | Muito Baixo | `npx shadcn@latest add button dialog tabs` |
| **Primitivos Avançados** | **coss.com/ui** *(ex-Origin UI, agora Cal.com em Base UI)* | Inputs complexos, máscaras, date pickers, tabelas densas, formulários de app. | Baixo | Copiar de `coss.com/ui` (evite o legado antigo do Origin UI) |
| **Micro-UI & IA** | **Kokonut UI** | Slide-to-confirm, hold button, status island, smooth drawer, componentes de chat/IA. | Baixo | `npx shadcn@latest add @kokonutui/<item>` |
| **Motion Limpo** | **Motion Primitives** | Abas animadas, disclosures, morphing dialogs, efeitos sutis de texto. | Baixo | `npx shadcn@latest add @motion-primitives/<item>` |
| **Drop-in Animado** | **Animate UI** | Substituir primitivos shadcn estáticos por versões animadas sem mudar lógica. | Baixo | `npx shadcn@latest add @animate-ui/<item>` |
| **Blocos Criativos** | **Cult UI** / **Skiper UI** | Componentes diferenciados de produto fora do padrão genérico. | Médio | `@cult-ui/<item>` / `@skiper-ui/<item>` *(checar licença/tier gratuito no Skiper)* |
| **Apenas Onboarding** | **Magic UI** / **React Bits** | Efeitos de entrada, backgrounds sutis e celebração. **Não usar em telas operacionais densas.** | Médio | `@magicui/<item>` / `@react-bits/<item>` |
| **Evitar em Apps** | **Aceternity UI** | Licença não-MIT + efeitos 3D/beams pesados e acoplamento frequente a Next.js. | Alto | Não recomendado para Electron/Capacitor |

---

## 3. Regras de Adaptação Obrigatórias (Vite + Electron + Capacitor)

Sempre que instalar ou copiar um componente de qualquer registry comunitário (`21st.dev`, Kokonut, Cult, etc.), execute esta sanitização imediata:

1. **Remova dependências de Next.js:**
   - Remova `"use client"` no topo (inofensivo no Vite, mas suja o projeto).
   - Substitua `import Image from "next/image"` por `<img loading="lazy" decoding="async" ... />`.
   - Substitua `import Link from "next/link"` por `<Link>` do seu roteador (`react-router` / `@tanstack/react-router`) ou `<a>`.
2. **Padronize imports de animação:**
   - Se o componente importou `from "framer-motion"`, converta para `from "motion/react"` (usando o pacote moderno `motion`) para evitar duplicar duas engines de animação no bundle.
3. **Remova cores hardcoded:**
   - Substitua classes fixas como `bg-zinc-900` ou `text-blue-600` pelos tokens semânticos do `DESIGN.md` (`bg-[var(--surface)]`, `text-[var(--accent)]`).
4. **Validação TypeScript obrigatória:**
   - Após instalar qualquer componente de registry, rode `npx tsc --noEmit` antes de prosseguir.

---

## 4. Contrato Completo de Estados de UI (Real UI, Zero Happy-Path Only)

Nenhum componente interativo ou tela pode ser entregue apenas no "caminho feliz". Antes de codar qualquer tela que lista, busca, carrega ou envia dados, liste os estados aplicáveis e implemente todos usando os mesmos tokens e componentes do projeto:

### A. Estados de Controle Interativo
1. **Default:** Aparência de repouso limpa e equilibrada.
2. **Hover (Desktop):** Mudança sutil de fundo ou borda (`transition-colors duration-150`) — sem saltos bruscos de layout.
3. **Active / Pressed:** Feedback tátil `active:scale-[0.97]` (ou `active:scale-[0.99]` em linhas densas).
4. **Focus-Visible (Teclado):** Anel acessível obrigatório (`focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[var(--accent)] focus-visible:ring-offset-2`).
5. **Disabled:** `disabled:opacity-45 disabled:pointer-events-none`.
6. **Busy Action (Anti-Clique Duplo):** Ao disparar ação assíncrona, desabilite o botão, preserve sua largura e exiba indicador discreto + rótulo ativo (*"Salvando..."*) para impedir envios duplicados.

### B. Os 11 Estados Reais de Tela e Fluxo
1. **First Use (Primeiro Uso):** Explique brevemente para que serve aquele espaço e dê o próximo passo em um botão claro (*"Adicionar primeiro cliente"*), nunca apenas `"Sem dados"`.
2. **Empty vs. Empty por Filtro/Busca:** Se a lista está vazia porque há um filtro ou busca ativa, diga explicitamente *"Nenhum resultado para este filtro"* e ofereça botão direto para **Limpar filtros**.
3. **Loading (Sem Salto de Layout):** Use Skeletons na geometria exata para listas/cards, spinner inline apenas em áreas pequenas e barra de progresso com texto claro em tarefas longas — nunca bloqueie a tela inteira sem necessidade.
4. **Partial Loading:** Se uma parte dos dados carregou e outra falhou ou ainda carrega, mostre o que já está pronto e isole o indicador/retry apenas no bloco pendente.
5. **Error (Recuperável e Humano):** Explique o que falhou em português simples (zero stack trace ou código técnico cru), **preserve o que o usuário já digitou** e ofereça ação clara (*"Tentar novamente"*, *"Editar"*).
6. **Offline:** Avise claramente que está sem conexão, mantenha visíveis os dados locais/em cache já carregados e permita nova tentativa segura quando voltar.
7. **Validation:** Valide no momento certo (`onBlur` ao sair do campo ou no `submit`, nunca gritando erro a cada tecla no primeiro preenchimento), posicione a mensagem ao lado do campo e diga como corrigir.
8. **Permission / Plan Missing:** Explique o que falta e como liberar o acesso mantendo o restante da tela navegável e utilizável.
9. **Success:** Confirme de forma breve e no contexto certo (toast `sonner` ou item surgindo na lista); em ações destrutivas (excluir/arquivar), ofereça **Desfazer (Undo)** sempre que possível.
10. **Edge Content (Conteúdo Extremo):** Textos muito longos usam `min-w-0` + `truncate`/`break-words` com valor completo acessível (tooltip/detalhe); imagens têm fallback limpo; números grandes usam `tabular-nums` e formatação compacta; listas muito longas usam paginação ou virtualização.
11. **Verificação Real dos Estados:** Valide os estados críticos (vazio, carregando, erro simulado, offline e texto longo) visualmente em **`1440×900` (Desktop)** e **`390×844` (Mobile)** usando o subagente **`browser`** ou **Chrome DevTools**, corrigindo quebras antes de entregar.
