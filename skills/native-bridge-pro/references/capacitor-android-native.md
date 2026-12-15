# Capacitor 7/8 no Android (Android 14, 15 e 16)

Regras práticas para evitar telas cortadas pela barra de status, fechamentos acidentais no botão voltar e travamentos em dispositivos Android reais.

---

## 1. Edge-to-Edge e Safe Areas (Obrigatório no Android 15/16)

A partir do Android 15, o sistema força exibição **edge-to-edge** (conteúdo sob a barra de status e a barra de gestos inferior). Sem este ajuste, cabeçalhos e bottom bars ficam ilegíveis ou inacessíveis:

1. No `index.html`:
   ```html
   <meta
     name="viewport"
     content="width=device-width, initial-scale=1.0, viewport-fit=cover"
   />
   ```
2. No CSS global (`src/index.css`):
   ```css
   :root {
     --safe-top: env(safe-area-inset-top, 0px);
     --safe-bottom: env(safe-area-inset-bottom, 0px);
   }

   html, body, #root {
     min-height: 100dvh;
     overscroll-behavior-y: contain;
     -webkit-tap-highlight-color: transparent;
   }
   ```
3. Aplique `pt-[var(--safe-top)]` no cabeçalho fixo e `pb-[max(12px,var(--safe-bottom))]` na Bottom Bar e em Bottom Sheets (`vaul`).

---

## 2. Tratamento Obrigatório do Botão "Voltar" Físico / Gesto

Sem este hook, pressionar Voltar no Android fecha o app imediatamente em vez de fechar um modal ou voltar à tela anterior:

```ts
// src/hooks/useAndroidBackButton.ts
import { useEffect } from "react";
import { Capacitor } from "@capacitor/core";
import { App } from "@capacitor/app";

export function useAndroidBackButton(onBack: () => boolean) {
  useEffect(() => {
    if (!Capacitor.isNativePlatform()) return;

    const listenerPromise = App.addListener("backButton", ({ canGoBack }) => {
      // Se onBack() tratou (ex: fechou modal/drawer), não sai do app
      const handled = onBack();
      if (handled) return;

      if (canGoBack) {
        window.history.back();
      } else {
        App.exitApp();
      }
    });

    return () => {
      listenerPromise.then((handle) => handle.remove());
    };
  }, [onBack]);
}
```

---

## 3. Teclado Virtual, Haptics e Build Limpo
- **Teclado (`@capacitor/keyboard`):** Garanta que inputs dentro de formulários ou Bottom Sheets tenham `scroll-pb-24` para não ficarem escondidos atrás do teclado Android.
- **Feedback Tátil (`@capacitor/haptics`):** Dispare `Haptics.impact({ style: ImpactStyle.Light })` em ações de confirmação importantes (com `try/catch` silencioso apenas no Web onde Haptics não existe).
- **Fluxo de sync obrigatório (Windows PowerShell):** Após qualquer alteração no frontend ou em plugins, rode `npm run build` e em seguida `npx cap sync android` (ou `npm run build; if ($?) { npx cap sync android }`) antes de gerar o APK/AAB.
