# Dados Offline-First, Migrações Seguras e Backup JSON

Apps desktop (Electron) e mobile (Capacitor) precisam funcionar perfeitamente offline e **jamais** podem apagar os dados do usuário quando o app é atualizado.

---

## 1. Escolha da Engine Local

| Cenário | Engine Recomendada | Por quê |
| :--- | :--- | :--- |
| **90% dos apps** (até dezenas de milhares de registros) | **Dexie.js** (`npm i dexie dexie-react-hooks`) | Roda de forma idêntica no navegador, Electron e Capacitor Android sobre IndexedDB — **zero erro de compilação nativa C++/Gradle** e queries reativas instantâneas com `useLiveQuery`. |
| **Preferências leves** (tema, último filtro, flags) | `localStorage` ou `@capacitor/preferences` | Simples e síncrono/nativo; sempre valide a leitura com Zod. |
| **Volume massivo / SQL complexo / Arquivos locais** | `better-sqlite3` (via Electron IPC) ou SQLite Capacitor | Apenas quando Dexie não atender; exige manutenção de binários nativos. |

---

## 2. Padrão Dexie com Migração Segura (Zero Perda de Dados)

**Regra de ouro:** Nunca modifique uma versão antiga já publicada (`this.version(1)`). Sempre crie uma nova versão incremental (`this.version(2)`) com `.upgrade(...)` se precisar transformar registros antigos:

```ts
// src/lib/db.ts
import Dexie, { type EntityTable } from "dexie";

export interface RecordItem {
  id: string;
  title: string;
  status: "open" | "done";
  updatedAt: string;
}

class AppDatabase extends Dexie {
  records!: EntityTable<RecordItem, "id">;

  constructor() {
    super("AppLocalDB");
    this.version(1).stores({
      records: "id, status, updatedAt",
    });
    // Exemplo de evolução segura sem apagar dados antigos:
    // this.version(2).stores({ records: "id, status, updatedAt, category" })
    //   .upgrade(tx => tx.table("records").toCollection().modify(r => { r.category ??= "geral"; }));
  }
}

export const db = new AppDatabase();
```

---

## 3. Protocolo Obrigatório de Backup e Restauração

Todo aplicativo offline-first deve incluir nas Configurações:
1. **Exportar Backup (`.json`)**: Gera JSON versionado (`{ schemaVersion: 1, exportedAt: ISOString, data: { ... } }`) e dispara download (Web/Electron) ou compartilhamento nativo (`@capacitor/filesystem` + `@capacitor/share` no Android).
2. **Restaurar Backup**:
   - Valida o arquivo inteiro com **Zod** antes de tocar no banco.
   - Executa a restauração dentro de uma transação atômica (`db.transaction("rw", ...)`): se qualquer item falhar, nada é corrompido.
   - Pede confirmação explícita ao usuário informando quantos registros serão restaurados.
