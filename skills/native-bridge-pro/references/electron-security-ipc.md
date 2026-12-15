# Electron Desktop Seguro (Vite + TypeScript + IPC Tipado)

Padrão de produção para evitar as 5 falhas mais comuns de apps Electron gerados por IA.

---

## 1. Configuração Obrigatória da `BrowserWindow`

```ts
const mainWindow = new BrowserWindow({
  width: 1280,
  height: 820,
  minWidth: 960,
  minHeight: 640,
  show: false, // Evita flash branco na abertura
  backgroundColor: "#0A0A0C", // Combine com --bg do DESIGN.md
  webPreferences: {
    preload: path.join(__dirname, "preload.mjs"),
    contextIsolation: true,
    nodeIntegration: false,
    sandbox: true,
    webSecurity: true,
  },
});

mainWindow.once("ready-to-show", () => mainWindow.show());
```

---

## 2. Ponte `preload.ts` Tipada (Zero `ipcRenderer` Exposto)

**PROIBIDO:** `contextBridge.exposeInMainWorld("ipc", ipcRenderer)` (abre brecha crítica de execução arbitrária).

**CORRETO:** Exponha apenas canais explicitamente permitidos:
```ts
// electron/preload.ts
import { contextBridge, ipcRenderer } from "electron";

export const electronAPI = {
  getAppVersion: (): Promise<string> => ipcRenderer.invoke("app:get-version"),
  saveBackupFile: (jsonContent: string): Promise<{ saved: boolean; path?: string }> =>
    ipcRenderer.invoke("backup:save-file", jsonContent),
  openExternalUrl: (url: string): Promise<void> =>
    ipcRenderer.invoke("shell:open-external", url),
};

contextBridge.exposeInMainWorld("electronAPI", electronAPI);
export type ElectronAPI = typeof electronAPI;
```

No processo principal (`electron/main.ts`), valide **todo** argumento recebido com Zod e bloqueie protocolos perigosos em `openExternal`:
```ts
ipcMain.handle("shell:open-external", async (_event, rawUrl: unknown) => {
  const url = z.string().url().parse(rawUrl);
  const parsed = new URL(url);
  if (parsed.protocol !== "https:" && parsed.protocol !== "http:") {
    throw new Error("Protocolo não permitido");
  }
  await shell.openExternal(url);
});
```

---

## 3. Qualidade de Vida Desktop
- **Links externos:** Intercepte `mainWindow.webContents.setWindowOpenHandler` para abrir links externos no navegador padrão do sistema e retornar `{ action: "deny" }` (impede popups indesejados dentro do Electron).
- **Persistência de dados:** Salve arquivos/SQLite sempre dentro de `app.getPath("userData")` — nunca em caminhos relativos à pasta de instalação (que perde permissão de escrita no Windows `Program Files`).
- **Janela frameless:** Se ocultar a barra nativa, sempre inclua botões explícitos de Minimizar/Maximizar/Fechar com `WebkitAppRegion: "no-drag"`.
