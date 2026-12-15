# Banco de Arquiteturas de Layout (Desktop Electron & Mobile Capacitor)

Abandone o padrão automático "Sidebar fixa à esquerda + 3 KPI cards no topo + tabela embaixo". Escolha a arquitetura pela **tarefa principal do usuário**, não por hábito.

---

## 1. Command-First Canvas *(Estilo Raycast / Arc)*
**Quando usar:** Utilitários rápidos, launchers, ferramentas de busca/ação frequente, assistentes.
```text
┌─────────────────────────────────────────────┐
│ [App]          [ ⌘K Buscar ou executar... ] │
├─────────────────────────────────────────────┤
│                                             │
│          Área de Trabalho Focada            │
│             (max-w-4xl mx-auto)             │
│                                             │
└─────────────────────────────────────────────┘
```
- **Esqueleto Tailwind:** `h-[100dvh] flex flex-col bg-[var(--bg)]` → header compacto `h-12 border-b` com trigger para `cmdk` + `<main className="flex-1 overflow-y-auto px-6 py-8">`.
- **Mobile (390px):** Barra de comando fixa no rodapé (mais acessível ao polegar) ou botão flutuante central.

---

## 2. Master-Detail Split View *(Estilo Linear / Apple Mail)*
**Quando usar:** Ordens de serviço, CRM, caixa de entrada, gerenciamento de registros com leitura e edição constante.
```text
┌──────────────┬──────────────────────────────┐
│ Lista Densa  │ Detalhe / Editor Ativo       │
│ (300-360px)  │ (flex-1, scroll independente)│
│ • Item A  >  │                              │
│ • Item B     │  [Ações no topo direito]     │
│ • Item C     │                              │
└──────────────┴──────────────────────────────┘
```
- **Pacote recomendado (Desktop):** `npm i react-resizable-panels` para divisória arrastável suave.
- **Esqueleto Tailwind:** `grid h-[100dvh] grid-cols-1 md:grid-cols-[340px_1fr] overflow-hidden` com `overflow-y-auto` independente em cada painel.
- **Mobile (390px):** Apenas a Lista é exibida; tocar em um item abre o Detalhe em tela cheia com botão Voltar ou Bottom Sheet (`vaul`).

---

## 3. Bento Grid Assimétrico *(Estilo Apple / Dashboards Executivos)*
**Quando usar:** Visões gerais de status, finanças pessoais, painéis de controle com 1 destaque dominante e 4–6 módulos secundários.
```text
┌─────────────────────────┬───────────────────┐
│   Módulo Hero (7 cols)  │  Status (5 cols)  │
├───────────┬─────────────┼───────────────────┤
│ KPI (4)   │  KPI (4)    │  Ação Rápida (4)  │
└───────────┴─────────────┴───────────────────┘
```
- **Esqueleto Tailwind:** `grid grid-cols-1 md:grid-cols-12 gap-4` usando `md:col-span-7`, `md:col-span-5`, `md:col-span-4` com alturas proporcionais (`auto-rows-[minmax(140px,auto)]`).
- **Regra de ouro:** Nunca faça todos os cards do mesmo tamanho; um módulo principal deve ancorar o olhar.

---

## 4. Rail Icônico + Inspector Contextual *(Estilo Figma / Notion)*
**Quando usar:** Editores, estúdios criativos, construtores visuais, ferramentas onde o canvas precisa de largura máxima.
```text
┌────┬───────────────────────────┬────────────┐
│ ⌂  │                           │ Inspector  │
│ ◫  │      Canvas Principal     │ (só abre   │
│ ⚙  │        (flex-1)           │  quando    │
│    │                           │  seleciona)│
└────┴───────────────────────────┴────────────┘
```
- **Esqueleto Tailwind:** `flex h-[100dvh] overflow-hidden` → `<aside className="w-14 shrink-0 border-r flex flex-col items-center py-3 gap-2">` + `<main className="flex-1 min-w-0 overflow-auto">` + inspector condicional `w-72 shrink-0 border-l`.
- **Mobile (390px):** Rail vira Bottom Bar; Inspector abre como Bottom Sheet (`vaul`) arrastável.

---

## 5. Top Island Flutuante + Full-Bleed Workspace
**Quando usar:** Apps modernos com 3 a 5 seções principais que querem sensação leve e contemporânea.
```text
┌─────────────────────────────────────────────┐
│        ╭──────────────────────────╮         │
│        │ Início | Pedidos | Caixa │         │
│        ╰──────────────────────────╯         │
│                                             │
│       Workspace em Largura Total            │
└─────────────────────────────────────────────┘
```
- **Esqueleto Tailwind:** Container de navegação `fixed top-4 left-1/2 -translate-x-1/2 z-40 rounded-full border bg-[var(--surface)]/85 backdrop-blur-md px-2 py-1.5 shadow-lg` com indicador deslizante `layoutId` do Motion.
- **Mobile (390px):** A cápsula flutuante migra para `bottom-4` (acima de `env(safe-area-inset-bottom)`).

---

## 6. Multi-Pane / Miller Columns *(Estilo Finder / Navegação Profunda)*
**Quando usar:** Catálogos, árvores de categorias, arquivos, peças técnicas com 3+ níveis hierárquicos.
- **Esqueleto Tailwind:** `flex h-[100dvh] overflow-x-auto divide-x` onde cada coluna tem `w-72 shrink-0 overflow-y-auto`.
- **Mobile (390px):** Navegação em pilha (drill-down) com breadcrumb clicável no topo.

---

## 7. Timeline / Feed Operacional + Barra de Ação Fixa
**Quando usar:** Registro diário, chat/assistente, histórico de atendimento, log de atividades.
- **Esqueleto Tailwind:** `flex flex-col h-[100dvh]` → `<main className="flex-1 overflow-y-auto"><div className="max-w-3xl mx-auto px-4 py-6 space-y-4">...</div></main>` → `<footer className="shrink-0 border-t bg-[var(--surface)] p-3">...</footer>`.

---

## 8. Sheet-Driven Mobile Architecture *(Padrão Ouro para Capacitor Android)*
**Quando usar:** Qualquer aplicativo Android focado em uso com uma mão.
```text
┌─────────────────────────┐
│ Cabeçalho Limpo + Ação  │
├─────────────────────────┤
│                         │
│   Conteúdo Principal    │
│   (cards / listas)      │
│                         │
├─────────────────────────┤
│  ⌂     ◫     [+]    ⚙   │  ← Bottom Bar + Safe Area
└─────────────────────────┘
```
- **Regra de fluxos:** Criar, editar, filtrar e ver detalhes abrem via **Bottom Sheet (`vaul`)** com alça superior (`w-10 h-1 rounded-full bg-current/20 mx-auto mb-3`), evitando transições secas de página.

---

## Regras Obrigatórias por Plataforma

### Electron (Desktop)
1. **Janela frameless / Titlebar customizada:** Aplique `style={{ WebkitAppRegion: 'drag' } as React.CSSProperties}` na barra superior e `WebkitAppRegion: 'no-drag'` em todos os botões, inputs e links dentro dela.
2. **Seleção de texto:** Aplique `select-none` em menus, barras laterais e cabeçalhos; mantenha `select-text` em dados copiáveis (CPF, códigos, valores, logs).
3. **Scrollbars nativas discretas:** Estilize scrollbars finas (`6px`) com track transparente para não poluir temas escuros.

### Capacitor (Android)
1. **Viewport real:** Sempre use `h-[100dvh]` ou `min-h-[100dvh]` (nunca `h-screen` puro, que quebra com a barra do navegador/sistema).
2. **Safe Areas obrigatórias:**
   ```css
   .safe-top { padding-top: max(12px, env(safe-area-inset-top)); }
   .safe-bottom { padding-bottom: max(12px, env(safe-area-inset-bottom)); }
   ```
3. **Ergonomia tátil:** Alvo de toque mínimo `min-h-[44px] min-w-[44px]`, `touch-action: manipulation` (remove atraso de clique) e `overscroll-behavior-y: contain` no container principal.
