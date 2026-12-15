# TypeScript Anti-Slop (Regras de Código Confiável)

Inspirado em `dmmulroy/anti-slop` e `cloudflare/oxlint-config`. Agentes de IA frequentemente "enganam" o compilador TypeScript para fazer um erro sumir rapidamente — criando bombas-relógio em produção. Estas regras bloqueiam esses vícios.

---

## 1. Padrões Estritamente Proibidos

| Padrão Slop (PROIBIDO) | Por que quebra seu app | Substituto Correto |
| :--- | :--- | :--- |
| `const x: any = ...` | Desliga toda proteção do TypeScript naquela variável e em tudo que toca nela. | Use `unknown` + validação com **Zod** (`Schema.safeParse(data)`). |
| `input as unknown as User` | Cast duplo fabrica um tipo falso que explode em runtime quando um campo vem `undefined`. | Valide na fronteira (API, IPC, localStorage, JSON) com Zod. |
| `// @ts-ignore` / `@ts-expect-error` | Esconde erro real de contrato entre arquivos. | Corrija a assinatura ou o tipo na origem. |
| `catch (e) {}` (catch vazio) | Engole falhas silenciosamente; o usuário clica e nada acontece. | Registre o erro + exiba feedback claro via `toast.error(...)` ou estado de erro na tela. |
| `items.filter(...).map(...)` encadeado em listas grandes | Percorre o array duas vezes alocando memória extra. | Use `.flatMap(...)` ou loop único quando houver filtragem + transformação. |
| `const map: Record<string, Fn> = { a, b }` | Perde o autocomplete das chaves conhecidas (`"a" \| "b"`). | Use `satisfies Record<string, Fn>` para validar o formato preservando as chaves exatas. |
| `function save(data: object)` | `object` aceita qualquer coisa (array, Date, função). | Defina `interface` ou `type` explícito. |

---

## 2. Validação nas Fronteiras (Border Validation com Zod)

Todo dado que entra no app vindo de fora (API HTTP, `localStorage`, arquivo importado pelo usuário, resposta de IPC do Electron ou plugin Capacitor) **deve** passar por um schema Zod:

```ts
import { z } from "zod";

export const OrderSchema = z.object({
  id: z.string().min(1),
  customerName: z.string().min(2, "Informe o nome do cliente"),
  amountCents: z.number().int().nonnegative(),
  status: z.enum(["pending", "in_progress", "done", "cancelled"]),
  createdAt: z.string().datetime(),
});

export type Order = z.infer<typeof OrderSchema>;

// Ao ler JSON externo ou localStorage:
export function parseOrdersSafely(raw: unknown): Order[] {
  const result = z.array(OrderSchema).safeParse(raw);
  if (!result.success) {
    console.error("Dados inválidos detectados:", result.error.flatten());
    return [];
  }
  return result.data;
}
```

---

## 3. Configuração Recomendada do `tsconfig.json` + Oxlint

Mantenha no `tsconfig.json`:
```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true
  }
}
```
> **Dica de velocidade (2025/2026):** Prefira **Oxlint** (`npx oxlint`) ou **Biome** (`npx biome check`) em vez de configs lentas de ESLint para rodar checagens em milissegundos dentro do loop do agente.
