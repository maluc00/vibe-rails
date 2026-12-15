# Engenharia de App Motion (60fps e Sensação de Software Caro)

Animação dentro de aplicativos não serve para impressionar — serve para **explicar de onde algo veio, para onde foi e confirmar instantaneamente o toque do usuário**.

---

## 1. Stack Oficial de Motion (Pacotes Exatos)

Instale apenas o que o projeto realmente precisa:

```bash
# Kit Essencial de App Motion (recomendado para 95% dos projetos)
npm i motion @formkit/auto-animate @number-flow/react sonner vaul cmdk
```

- **`motion`** *(importar sempre de `"motion/react"`, nunca `framer-motion`)*: Engine principal de molas, `layoutId` e `AnimatePresence`.
- **`@formkit/auto-animate`**: Hook `useAutoAnimate` para listas, filtros, grids e reordenações sem bugs.
- **`@number-flow/react`**: Rolagem suave estilo Apple/Stripe para saldos, KPIs, preços e contadores.
- **`sonner`**: Toasts empilháveis com suporte a `toast.promise()`.
- **`vaul`**: Bottom sheets com física nativa de arrastar (obrigatório em Capacitor Android).
- **`cmdk`**: Paleta de comandos `Cmd+K` / `Ctrl+K` (essencial em Electron Desktop).
- **Especialistas opcionais:** `gsap @gsap/react` (apenas para timelines complexas/SplitText) e `@rive-app/react-canvas` (apenas quando houver arquivo `.riv` pronto).

---

## 2. Constantes Globais de Física (`src/lib/motion.ts`)

Crie este arquivo em todo projeto para impedir que a IA invente durações e curvas aleatórias a cada componente:

```ts
export const MOTION_EASE = {
  // Entrada de elementos (rápido no início, desacelera suave — regra Emil Kowalski)
  out: [0.16, 1, 0.3, 1] as const,
  // Saída de elementos (rápida e limpa)
  in: [0.7, 0, 0.84, 0] as const,
  // Movimento simétrico interno
  inOut: [0.4, 0, 0.2, 1] as const,
};

export const MOTION_SPRING = {
  // Abas, toggles, indicadores compartilhados (zero quique exagerado)
  snappy: { type: "spring" as const, stiffness: 500, damping: 35, mass: 0.8 },
  // Modais, cards expansíveis, drawers
  smooth: { type: "spring" as const, stiffness: 360, damping: 32, mass: 0.9 },
};

export const MOTION_DURATION = {
  micro: 0.12,   // hover, press, tooltips
  fast: 0.18,    // saída de modais, popovers
  normal: 0.24,  // entrada de modais, troca de conteúdo
};
```

Envolva a raiz da aplicação (`src/App.tsx`) com:
```tsx
import { MotionConfig } from "motion/react";

<MotionConfig reducedMotion="user">
  {/* App */}
</MotionConfig>
```

---

## 3. Os 7 Padrões Receita (Copiar e Adaptar)

### Padrão 1 — Indicador de Aba Deslizante (`layoutId`)
```tsx
import { motion } from "motion/react";
import { MOTION_SPRING } from "@/lib/motion";

export function SegmentedTabs({ tabs, active, onChange }: Props) {
  return (
    <div className="inline-flex rounded-lg bg-[var(--surface)] p-1 border border-[var(--border)]">
      {tabs.map((tab) => (
        <button
          key={tab.id}
          onClick={() => onChange(tab.id)}
          className="relative px-3 py-1.5 text-sm font-medium rounded-md transition-colors"
        >
          {active === tab.id && (
            <motion.span
              layoutId="active-tab-pill"
              transition={MOTION_SPRING.snappy}
              className="absolute inset-0 rounded-md bg-[var(--surface-elevated)] shadow-sm border border-[var(--border)]"
            />
          )}
          <span className="relative z-10">{tab.label}</span>
        </button>
      ))}
    </div>
  );
}
```

### Padrão 2 — Feedback Tátil Instantâneo
Todo botão ou card clicável deve usar:
`transition-transform duration-100 active:scale-[0.97]`
(Em itens de lista densa: `active:scale-[0.99]`).

### Padrão 3 — Listas e Filtros Vivos sem Bug (`AutoAnimate`)
```tsx
import { useAutoAnimate } from "@formkit/auto-animate/react";

export function TaskList({ items }: { items: Task[] }) {
  const [listRef] = useAutoAnimate({ duration: 200, easing: "ease-out" });
  return (
    <ul ref={listRef} className="space-y-2">
      {items.map((item) => <TaskRow key={item.id} task={item} />)}
    </ul>
  );
}
```

### Padrão 4 — Números Vivos sem Tremor (`NumberFlow`)
```tsx
import NumberFlow from "@number-flow/react";

<NumberFlow
  value={totalRevenue}
  format={{ style: "currency", currency: "BRL" }}
  className="text-3xl font-semibold tracking-tight tabular-nums"
/>
```

### Padrão 5 — Feedback Assíncrono Otimista (`Sonner`)
```tsx
import { toast } from "sonner";

toast.promise(saveRecord(payload), {
  loading: "Salvando registro...",
  success: "Registro salvo",
  error: (err) => `Falha ao salvar: ${err.message}`,
});
```

### Padrão 6 — Bottom Sheet Nativo para Android (`Vaul`)
Use `Drawer` do `vaul` com `shouldScaleBackground` para criar profundidade real estilo iOS/Android ao abrir ações ou detalhes no Capacitor.

### Padrão 7 — Troca de Tema Suave (View Transitions API)
Use `document.startViewTransition(() => toggleTheme())` com fallback seguro (`if (!document.startViewTransition) return toggleTheme();`) para trocas instantâneas Claro/Escuro em Electron e Chromium moderno.

---

## 4. Proibições de Performance e Bom Gosto
1. **Nunca anime propriedades de layout CSS:** Proibido animar `width`, `height`, `top`, `left`, `margin` ou `padding`. Anime apenas `transform`, `opacity` e `clip-path`.
2. **Nunca use `ease-in` em entradas:** Entradas lentas no começo fazem o app parecer travado/pesado.
3. **Nunca use bounce elástico exagerado** (`damping < 20`) em ferramentas de produtividade.
4. **Interrompibilidade:** Qualquer animação disparada por clique rápido repetido deve ser interrompível sem travar o estado final nem perder o foco de teclado.
5. **Limite de duração:** Nenhuma micro-interação de UI interna deve exceder `300ms`.
