# Padrões Visuais para Gráficos e Dashboards Limpos (Anti-Planilha)

Gráficos dentro de aplicativos devem parecer **instrumentos de precisão** (estilo Stripe, Linear, Apple Health), nunca gráficos padrão de Excel/Google Sheets dos anos 2000.

---

## 1. Matriz de Escolha de Biblioteca

| Cenário | Biblioteca | Instalação |
| :--- | :--- | :--- |
| **90% dos dashboards e apps** (linha, área, barra, pizza/donut, radar) | **shadcn/ui Charts (Recharts)** | `npm i recharts` + `npx shadcn@latest add chart` |
| **Dashboards executivos rápidos** com KPIs e sparklines | **Tremor Raw** | Copiar blocos de `tremor.so` (Tailwind + Recharts) |
| **Grandes volumes de dados** (> 2.000 pontos ou tempo real) | **Apache ECharts** *(Canvas)* | `npm i echarts` |
| **Visualizações especiais** (heatmap de calendário, treemap, chord, sunburst) | **Nivo** | `npm i @nivo/core @nivo/calendar` *(ou pacote específico)* |
| **Gráficos sob medida de design system** | **visx** *(apenas se estritamente necessário)* | `npm i @visx/group @visx/shape @visx/scale` |

---

## 2. Regras de Ouro Anti-Planilha

1. **Limpeza de Grade e Eixos:**
   - `CartesianGrid`: apenas linhas horizontais (`vertical={false}`), tracejadas (`strokeDasharray="3 3"`), com opacidade máxima de `12%–15%`.
   - `XAxis` e `YAxis`: sempre `axisLine={false}` e `tickLine={false}`.
2. **Hierarquia Cromática Contida:**
   - Use **no máximo 1 cor forte** (`var(--accent)`) para a série principal; séries secundárias/comparativas usam tons neutros ou opacidade reduzida (`40%`).
   - Em gráficos de área, aplique gradiente linear vertical (`stopOpacity={0.22}` no topo → `stopOpacity={0}` na base).
3. **Tipografia de Dados:**
   - Ticks em `11px` ou `12px`, cor `var(--text-muted)`, fonte mono ou `tabular-nums`.
   - Sempre abrevie números nos eixos (`R$ 12k`, `1.5M`, `Jan`, `Fev`) — nunca deixe textos inclinados a 45° para caber.
4. **Tooltips de Produto:**
   - Nunca use o tooltip padrão branco com borda cinza do Recharts.
   - Use card flutuante com `backdrop-blur-md`, `border-[var(--border)]`, indicador circular de `6px`, rótulo à esquerda e valor alinhado à direita em `tabular-nums`.
5. **Limite de Densidade:**
   - Máximo de 4 séries simultâneas no mesmo gráfico. Se houver mais, ofereça filtro interativo (pills/tabs) ou divida em mini-múltiplos (sparklines).

---

## 3. Receita Pronta: Gráfico de Área Limpo (Recharts + Tokens)

```tsx
import {
  Area,
  AreaChart,
  CartesianGrid,
  ResponsiveContainer,
  Tooltip,
  XAxis,
  YAxis,
} from "recharts";

interface DataPoint {
  label: string;
  value: number;
}

function formatCompact(val: number) {
  return new Intl.NumberFormat("pt-BR", {
    notation: "compact",
    maximumFractionDigits: 1,
  }).format(val);
}

export function CleanAreaChart({ data }: { data: DataPoint[] }) {
  if (!data.length) {
    return (
      <div className="h-64 flex items-center justify-center rounded-lg border border-dashed border-[var(--border)] text-sm text-[var(--text-muted)]">
        Sem dados no período selecionado
      </div>
    );
  }

  return (
    <div className="h-64 w-full">
      <ResponsiveContainer width="100%" height="100%">
        <AreaChart data={data} margin={{ top: 8, right: 8, left: -16, bottom: 0 }}>
          <defs>
            <linearGradient id="accentAreaGrad" x1="0" y1="0" x2="0" y2="1">
              <stop offset="0%" stopColor="var(--accent)" stopOpacity={0.22} />
              <stop offset="100%" stopColor="var(--accent)" stopOpacity={0} />
            </linearGradient>
          </defs>

          <CartesianGrid
            vertical={false}
            stroke="var(--border)"
            strokeDasharray="3 3"
          />

          <XAxis
            dataKey="label"
            axisLine={false}
            tickLine={false}
            tickMargin={10}
            tick={{ fill: "var(--text-muted)", fontSize: 12 }}
          />

          <YAxis
            axisLine={false}
            tickLine={false}
            tickFormatter={formatCompact}
            tick={{ fill: "var(--text-muted)", fontSize: 11 }}
          />

          <Tooltip
            cursor={{ stroke: "var(--border-strong)", strokeWidth: 1 }}
            content={({ active, payload, label }) => {
              if (!active || !payload?.length) return null;
              return (
                <div className="rounded-lg border border-[var(--border)] bg-[var(--surface-elevated)]/95 backdrop-blur-md px-3 py-2 shadow-lg text-xs">
                  <div className="text-[var(--text-muted)] mb-1">{label}</div>
                  <div className="flex items-center justify-between gap-4 font-medium tabular-nums">
                    <span className="flex items-center gap-1.5">
                      <span className="h-1.5 w-1.5 rounded-full bg-[var(--accent)]" />
                      Total
                    </span>
                    <span>{Number(payload[0].value).toLocaleString("pt-BR")}</span>
                  </div>
                </div>
              );
            }}
          />

          <Area
            type="monotone"
            dataKey="value"
            stroke="var(--accent)"
            strokeWidth={2}
            fill="url(#accentAreaGrad)"
            activeDot={{ r: 4, strokeWidth: 2, stroke: "var(--surface)" }}
          />
        </AreaChart>
      </ResponsiveContainer>
    </div>
  );
}
```

---

## 4. Regras de Responsividade em Telas Mobile (390px)
- Reduza o número de ticks do eixo X (`interval="preserveStartEnd"` ou `minTickGap={28}`).
- Oculte o `YAxis` em sparklines pequenos (`< 120px` de altura) e exiba o valor exato no cabeçalho do card com `<NumberFlow />`.
- Evite gráficos de pizza com mais de 4 fatias; acima disso, prefira **barras horizontais ordenadas** com rótulo e percentual alinhados à direita.
