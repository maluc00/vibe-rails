# Gates de Verificação Pré-Entrega (Evidência Real)

Nenhum trabalho está pronto apenas porque o código "parece certo". Passe a alteração por esta esteira curta antes de entregar ao usuário.

---

## 1. Comandos de Gate Padrão (Windows PowerShell 5.1)

```powershell
# Gate 1: TypeScript estrito (obrigatório em toda tarefa)
npx tsc --noEmit

# Gate 1b: Lint (rode o que estiver configurado no package.json; use `npx oxlint` se instalado)
npm run lint --if-present

# Gate 2: Build real de produção (captura imports quebrados e erros de Vite)
npm run build

# Gate 3: Testes unitários / smoke (se Vitest estiver instalado)
npx vitest run --passWithNoTests
```

---

## 2. Validação Visual e Smoke Test (Subagente `browser` / Chrome DevTools / Playwright)

Para telas novas ou alteradas, valide visualmente em **`1440×900`** (Desktop) e **`390×844`** (Mobile Android) usando o subagente **`browser`** do Antigravity ou **Chrome DevTools** (verificando 0 erros no console e ausência de overflow horizontal).

Quando o projeto também tiver Playwright instalado (`npm i -D @playwright/test`), mantenha um teste de fumaça curto (`tests/smoke.spec.ts`) que detecta automaticamente **erros silenciosos de console** e **quebras de layout mobile**:

```ts
import { test, expect } from "@playwright/test";

test("carrega app sem erros de console e sem overflow mobile", async ({ page }) => {
  const consoleErrors: string[] = [];
  page.on("pageerror", (err) => consoleErrors.push(err.message));
  page.on("console", (msg) => {
    if (msg.type() === "error") consoleErrors.push(msg.text());
  });

  // Validação Mobile Android (390px)
  await page.setViewportSize({ width: 390, height: 844 });
  await page.goto("http://localhost:5173");
  await page.waitForLoadState("networkidle");

  const hasHorizontalOverflow = await page.evaluate(
    () => document.documentElement.scrollWidth > window.innerWidth
  );

  expect(hasHorizontalOverflow).toBe(false);
  expect(consoleErrors).toEqual([]);
});
```

---

## 3. Formato de Relatório de Verificação para o Usuário (Em Português Simples)

Ao concluir uma tarefa, informe em 1–3 linhas objetivas o que foi realmente testado (sem jargão excessivo):
- Exemplo: *"Verificado: tipagem TypeScript limpa, build de produção compilado sem erros e fluxo de criação/exclusão validado sem alertas no console."*
- Se houver falha pendente: reporte o erro exato e corrija antes de encerrar.
