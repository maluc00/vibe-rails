# Especificação do Motor de Exploração Visual (`#playground`) e Lock Protocol

Este documento define como construir o **Playground Visual** na Fase 2 e como congelar a escolha aprovada na Fase 3 (`DESIGN.md`).

---

## 1. Requisitos do `src/playground/DesignPlayground.tsx`

Crie o playground como uma visualização isolada ativada quando `window.location.hash === "#playground"` (funciona igualmente em Vite Web, Electron e Capacitor sem conflitar com o roteador principal).

### O que a barra flutuante do Playground DEVE conter:
1. **Seletor de 4 a 6 Variações Clicáveis**, onde cada variação combina um **Arquétipo diferente** (`references/archetypes.md`) com uma **Arquitetura de Layout diferente** (`references/layouts.md`):
   - Ex. `V1 · Obsidian Precision + Master-Detail`
   - Ex. `V2 · Swiss Paper + Bento Assimétrico`
   - Ex. `V3 · Industrial Hardware + Rail Icônico`
   - Ex. `V4 · Warm Bento + Top Island / Mobile Sheet`
2. **Alternador de Viewport:** `Desktop (100%)` | `Mobile (390px)` — no modo Mobile, centralize o preview dentro de uma moldura de `390px × 844px` com `overflow-hidden rounded-[32px] border` para o usuário validar a experiência Android no navegador.
3. **Botão "Copiar Especificação"**: Copia um resumo estruturado da variação ativa (Arquétipo + Layout + Paleta + Fontes) para a área de transferência, facilitando o feedback do usuário no chat.

### Esqueleto de Referência do Container do Playground

```tsx
import { useState } from "react";

interface VariantSpec {
  id: string;
  label: string;
  archetype: string;
  layout: string;
  fonts: string;
  render: () => React.ReactNode;
}

export function DesignPlayground({ variants }: { variants: VariantSpec[] }) {
  const [activeId, setActiveId] = useState(variants[0].id);
  const [viewport, setViewport] = useState<"desktop" | "mobile">("desktop");
  const [copied, setCopied] = useState(false);

  const current = variants.find((v) => v.id === activeId) ?? variants[0];

  const handleCopy = async () => {
    const spec = `Variação aprovada: ${current.label}\nArquétipo: ${current.archetype}\nLayout: ${current.layout}\nFontes: ${current.fonts}`;
    await navigator.clipboard.writeText(spec);
    setCopied(true);
    setTimeout(() => setCopied(false), 1800);
  };

  return (
    <div className="min-h-[100dvh] bg-neutral-950 text-neutral-100 flex flex-col">
      {/* Barra de Controle Isolada (não herda o tema das variações) */}
      <header className="sticky top-0 z-50 flex flex-wrap items-center justify-between gap-3 border-b border-white/10 bg-neutral-900/95 backdrop-blur px-4 py-2.5 text-xs">
        <div className="flex flex-wrap items-center gap-1.5">
          {variants.map((v) => (
            <button
              key={v.id}
              onClick={() => setActiveId(v.id)}
              className={`px-3 py-1.5 rounded-md font-medium transition ${
                v.id === activeId
                  ? "bg-white text-black"
                  : "bg-white/5 text-neutral-300 hover:bg-white/10"
              }`}
            >
              {v.label}
            </button>
          ))}
        </div>

        <div className="flex items-center gap-2">
          <div className="inline-flex rounded-md bg-white/5 p-0.5">
            {(["desktop", "mobile"] as const).map((mode) => (
              <button
                key={mode}
                onClick={() => setViewport(mode)}
                className={`px-2.5 py-1 rounded capitalize ${
                  viewport === mode ? "bg-white/15 text-white" : "text-neutral-400"
                }`}
              >
                {mode}
              </button>
            ))}
          </div>

          <button
            onClick={handleCopy}
            className="px-3 py-1.5 rounded-md bg-emerald-500 text-black font-semibold hover:bg-emerald-400 active:scale-[0.97] transition"
          >
            {copied ? "Copiado!" : "Aprovar esta direção"}
          </button>
        </div>
      </header>

      {/* Palco Isolado com data-theme da variação ativa */}
      <main className="flex-1 flex items-center justify-center p-0 md:p-4 overflow-auto">
        <div
          data-theme={current.archetype}
          className={
            viewport === "mobile"
              ? "w-[390px] h-[844px] rounded-[32px] border border-white/15 overflow-hidden shadow-2xl bg-[var(--bg)] text-[var(--text-primary)]"
              : "w-full min-h-[calc(100dvh-56px)] rounded-none md:rounded-xl border border-white/10 overflow-hidden bg-[var(--bg)] text-[var(--text-primary)]"
          }
        >
          {current.render()}
        </div>
      </main>
    </div>
  );
}
```

---

## 2. Template Obrigatório do `DESIGN.md` (Fase 3 — Lock Protocol)

Assim que o usuário aprovar a variação final, escreva exatamente este arquivo na raiz do projeto:

```markdown
# DESIGN.md — Contrato Visual Congelado

> **REGRA PARA AGENTES DE IA:** Este arquivo é a fonte única de verdade visual deste projeto. Não altere paleta, fontes, raios ou arquitetura de layout ao implementar funcionalidades, salvo pedido explícito de redesign.

- **Projeto:** [Nome do App]
- **Plataforma:** [Electron Desktop / Capacitor Android / Web]
- **Modo de Superfície Principal:** [Operate / Read / Persuade / Experience]
- **Arquétipo Aprovado:** [Nome do Arquétipo]
- **Arquitetura de Layout:** [Nome do Layout]

## Tokens Congelados (`src/styles/tokens.css`)
- Fundo (`--bg`): `#......`
- Superfície (`--surface`): `#......`
- Texto Primário (`--text-primary`): `#......`
- Texto Secundário (`--text-muted`): `#......`
- Acento (`--accent`): `#......`
- Borda (`--border`): `...`
- Raios (`--radius-sm/md/lg`): `...`

## Tipografia (Fontsource Local)
- Display / Títulos: `...`
- Interface / Corpo: `...`
- Dados / Mono: `...` (`tabular-nums` obrigatório em números)

## Motion & Componentes
- Engine: `motion` (`motion/react`) + `@formkit/auto-animate` + `sonner` [+ `vaul` / `cmdk`]
- Registries autorizados: `shadcn/ui`, `coss.com/ui`, `@kokonutui`, `@motion-primitives`
- Regra de separação: UI pura em `*View.tsx`, lógica/IPC/dados em `use*.ts`.
```

---

## 3. Checklist de Limpeza Pós-Congelamento
Antes de iniciar a Fase 4 (lógica real):
- [ ] `DESIGN.md` criado na raiz do projeto.
- [ ] `src/styles/tokens.css` criado e importado em `src/main.tsx` antes do CSS do Tailwind.
- [ ] Apenas as fontes da variação escolhida mantidas no `package.json` (remova pacotes `@fontsource` não utilizados das outras variações).
- [ ] Pasta `src/playground/` removida e verificação `#playground` retirada do `src/main.tsx`.
