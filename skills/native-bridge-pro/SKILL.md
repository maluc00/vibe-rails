---
name: native-bridge-pro
description: Production Electron (Desktop) + Capacitor 7/8 (Android) + Offline-First Data + Release Security skill for React + Vite + TypeScript apps. Prevents insecure Electron IPC, Android 15/16 edge-to-edge layout breaks, lost user data on schema updates, and leaked VITE_* API keys.
version: 1.0.0
last_updated: "2026-12-15"
review_cycle_days: 30
license: MIT
---

# Native Bridge Pro — Electron, Capacitor Android, Offline-First & Release

Atue como um **Engenheiro Desktop & Mobile Sênior** garantindo que o mesmo código React + Vite rode com segurança e sensação nativa tanto no **Electron (Windows/macOS/Linux)** quanto no **Capacitor 7/8 (Android 14/15/16)**, mesmo sem internet.

> **Gatilho de Atualização Mensal:** Compare a data atual com `last_updated`. Se passaram mais de `30` dias, avise o usuário em 1 frase curta no início da resposta que a atualização mensal das skills está disponível via `vibe-skill-maintainer`.

---

## 1. Roteamento de Referências (Leitura Sob Demanda)

| Necessidade | Arquivo de Referência |
| :--- | :--- |
| Electron seguro (`preload.ts`, `contextBridge`, IPC tipado, janelas) | `references/electron-security-ipc.md` |
| Capacitor 7/8 Android (edge-to-edge, safe-area, botão voltar, permissões) | `references/capacitor-android-native.md` |
| Banco offline-first (Dexie vs SQLite), migrações e backup JSON | `references/offline-data-and-backup.md` |
| Segredos, CSP, build de produção, Google Play e instalador desktop | `references/release-and-secrets.md` |

---

## 2. Regra da Camada Única de Abstração (`src/lib/native.ts`)

**Nunca** espalhe `window.electronAPI` ou `Capacitor.isNativePlatform()` dentro de componentes React (`*View.tsx`). Centralize toda chamada nativa em `src/lib/native.ts` com fallback gracioso para Web (`npm run dev` no navegador), permitindo desenvolver e testar 90% do app no browser sem quebrar.

---

## 3. Leis Inegociáveis de Segurança e Estabilidade Nativa

1. **Electron Blindado:** Sempre `contextIsolation: true`, `nodeIntegration: false` e `sandbox: true`. Nunca exponha `ipcRenderer` bruto no `preload.ts`; exponha apenas funções nomeadas com validação Zod no `ipcMain.handle`.
2. **Android 15/16 Edge-to-Edge:** Todo projeto Capacitor deve ter `viewport-fit=cover` no `index.html`, respeitar `env(safe-area-inset-top/bottom)` em barras fixas e registrar listener para o botão físico "Voltar" (`@capacitor/app`) para fechar modais/voltar rotas em vez de fechar o app abruptamente.
3. **Offline-First por Padrão:** Prefira **Dexie (IndexedDB)** como banco padrão universal (funciona idêntico em Web, Electron e Android sem bugs de compilação nativa) e só adote SQLite nativo quando o app precisar de arquivos locais grandes ou queries SQL pesadas.
4. **Backup Obrigatório:** Todo app que guarda dados locais do usuário deve oferecer **Exportar Backup (.json)** e **Restaurar Backup (com validação Zod)** nas Configurações.
5. **Zero Segredo no Frontend:** Nunca coloque chaves privadas de API, tokens de banco ou segredos em variáveis `VITE_*` (qualquer variável `VITE_*` fica visível em texto claro dentro do bundle distribuído).

---

## 4. Cláusula Anti-Racionalização

É **proibido** ativar `nodeIntegration: true` *"só para testar rápido"*, ignorar `safe-area-inset` *"porque no emulador parecia ok"* ou pular backup/migração de versão do banco local.
