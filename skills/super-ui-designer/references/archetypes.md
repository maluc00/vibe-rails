# Banco de Arquétipos Visuais (Anti-Repetição)

Catálogo de **9 identidades visuais radicalmente distintas**. O agente **nunca** deve repetir o mesmo arquétipo em dois projetos consecutivos, nem misturar tokens de arquétipos incompatíveis sem aprovação explícita do usuário.

> **Regra Electron & Capacitor (Offline-First):** Sempre instale as fontes via `@fontsource-variable/*` (ou `@fontsource/*`) e importe-as em `src/main.tsx`. Nunca dependa exclusivamente de `<link href="https://fonts.googleapis.com/...">` em apps desktop ou mobile.

---

## 1. Obsidian Precision *(Linear / Raycast / Dev Tools)*
**Ideal para:** Ferramentas de produtividade, automação, utilitários desktop Electron, painéis técnicos.

```css
[data-theme="obsidian-precision"] {
  --bg: #0A0A0C;
  --surface: #131317;
  --surface-elevated: #1B1B22;
  --text-primary: #F4F4F6;
  --text-muted: #8E8E9A;
  --accent: #5E6AD2;
  --accent-foreground: #FFFFFF;
  --border: rgba(255, 255, 255, 0.08);
  --border-strong: rgba(255, 255, 255, 0.14);
  --success: #34D399;
  --warning: #FBBF24;
  --danger: #F87171;
  --radius-sm: 6px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --shadow-card: inset 0 1px 0 rgba(255, 255, 255, 0.06), 0 8px 24px -12px rgba(0, 0, 0, 0.6);
}
```
- **Fontes:** `npm i @fontsource-variable/geist @fontsource-variable/geist-mono` (`Geist` para UI, `Geist Mono` para dados/atalhos).
- **Acabamento:** Brilho especular superior de `1px` (`inset 0 1px 0`), superfícies discretas, zero gradientes saturados.

---

## 2. Swiss Paper *(Editorial / Produtividade Calma / Finanças)*
**Ideal para:** Apps de leitura, organização pessoal, CRM enxuto, relatórios e gestão documental.

```css
[data-theme="swiss-paper"] {
  --bg: #F7F6F2;
  --surface: #FFFFFF;
  --surface-elevated: #FFFFFF;
  --text-primary: #18181B;
  --text-muted: #64635E;
  --accent: #D94E28;
  --accent-foreground: #FFFFFF;
  --border: #E4E2DC;
  --border-strong: #CECBC2;
  --success: #15803D;
  --warning: #B45309;
  --danger: #B91C1C;
  --radius-sm: 2px;
  --radius-md: 4px;
  --radius-lg: 6px;
  --shadow-card: none;
}
```
- **Fontes:** `npm i @fontsource/instrument-serif @fontsource-variable/plus-jakarta-sans` (`Instrument Serif` apenas em títulos `>= 28px`; `Plus Jakarta Sans` em toda a UI).
- **Acabamento:** Zero sombra difusa; hierarquia construída por divisórias `1px`, contraste tipográfico e generoso espaço em branco.

---

## 3. Warm Bento *(Consumer / Bem-estar / Mobile-First)*
**Ideal para:** Apps Android (Capacitor), hábitos, saúde pessoal, finanças domésticas, educação.

```css
[data-theme="warm-bento"] {
  --bg: #FBF9F5;
  --surface: #F2EDE4;
  --surface-elevated: #FFFFFF;
  --text-primary: #231F20;
  --text-muted: #6E665F;
  --accent: #2A6F5B;
  --accent-foreground: #FFFFFF;
  --border: #E6DFD3;
  --border-strong: #D5CBB9;
  --success: #2A6F5B;
  --warning: #C97A16;
  --danger: #C2413B;
  --radius-sm: 12px;
  --radius-md: 18px;
  --radius-lg: 24px;
  --shadow-card: 0 8px 24px -12px rgba(35, 31, 32, 0.08);
}
```
- **Fontes:** `npm i @fontsource-variable/fraunces @fontsource-variable/dm-sans` (`Fraunces` para cabeçalhos expressivos; `DM Sans` para interface).
- **Acabamento:** Cantos bem arredondados, cartões orgânicos agrupados em Bento Grid, sombras quentes e suaves.

---

## 4. Neo-Brutalist Lab *(Ferramentas Criativas / Utilidades Diretas)*
**Ideal para:** Ferramentas de criação, geradores, apps de estudo gamificados, utilitários com personalidade forte.

```css
[data-theme="neo-brutalist-lab"] {
  --bg: #F4F1EA;
  --surface: #FFFFFF;
  --surface-elevated: #FFFDF7;
  --text-primary: #111111;
  --text-muted: #4B4B4B;
  --accent: #FFDE00;
  --accent-foreground: #111111;
  --border: #111111;
  --border-strong: #111111;
  --success: #00A86B;
  --warning: #FF8A00;
  --danger: #E53935;
  --radius-sm: 0px;
  --radius-md: 2px;
  --radius-lg: 4px;
  --shadow-card: 4px 4px 0px #111111;
}
```
- **Fontes:** `npm i @fontsource-variable/space-grotesk @fontsource/ibm-plex-mono` (`Space Grotesk` + `IBM Plex Mono`).
- **Acabamento:** Borda sólida `2px solid #111111`, sombra dura sem blur; ao pressionar botão, desloque `translate(2px, 2px)` e reduza a sombra para `2px 2px 0 #111111`.

---

## 5. Clinical Daylight *(Saúde / Jurídico / Finanças Corporativas)*
**Ideal para:** Sistemas de gestão, prontuários, controle financeiro rigoroso, tabelas extensas.

```css
[data-theme="clinical-daylight"] {
  --bg: #F8FAFC;
  --surface: #FFFFFF;
  --surface-elevated: #FFFFFF;
  --text-primary: #0F172A;
  --text-muted: #475569;
  --accent: #0284C7;
  --accent-foreground: #FFFFFF;
  --border: #E2E8F0;
  --border-strong: #CBD5E1;
  --success: #059669;
  --warning: #D97706;
  --danger: #DC2626;
  --radius-sm: 6px;
  --radius-md: 10px;
  --radius-lg: 14px;
  --shadow-card: 0 1px 2px rgba(15, 23, 42, 0.04), 0 4px 12px -4px rgba(15, 23, 42, 0.06);
}
```
- **Fontes:** `npm i @fontsource-variable/manrope @fontsource-variable/jetbrains-mono` (`Manrope` + `JetBrains Mono`).
- **Acabamento:** Elevação limpa em 3 níveis, foco máximo em legibilidade de formulários e contraste WCAG AAA.

---

## 6. Industrial Hardware *(Oficina / Áudio / Engenharia / Controle Técnico)*
**Ideal para:** Controle de ordens de serviço, ferramentas de precisão, áudio, dashboards operacionais, monitoramento.

```css
[data-theme="industrial-hardware"] {
  --bg: #18191B;
  --surface: #222428;
  --surface-elevated: #2A2D32;
  --text-primary: #E8EAED;
  --text-muted: #9AA0A6;
  --accent: #FF5C00;
  --accent-foreground: #FFFFFF;
  --border: #34373D;
  --border-strong: #4A4E57;
  --success: #22C55E;
  --warning: #F59E0B;
  --danger: #EF4444;
  --radius-sm: 4px;
  --radius-md: 6px;
  --radius-lg: 8px;
  --shadow-card: inset 0 1px 0 rgba(255, 255, 255, 0.05), 0 2px 6px rgba(0, 0, 0, 0.35);
}
```
- **Fontes:** `npm i @fontsource/chakra-petch @fontsource/ibm-plex-sans` (`Chakra Petch` para numerais/títulos técnicos; `IBM Plex Sans` para corpo).
- **Acabamento:** Inspirado em equipamentos Teenage Engineering / Leica — indicadores de status tipo LED (`w-2 h-2 rounded-full`), controles táteis, laranja técnico como único foco de calor.

---

## 7. Botanical Ink *(Escrita / Diário / Gestão de Conhecimento)*
**Ideal para:** Apps de notas, segundos cérebros, leitura noturna confortável, ferramentas criativas calmas.

```css
[data-theme="botanical-ink"] {
  --bg: #121714;
  --surface: #1A221D;
  --surface-elevated: #222C26;
  --text-primary: #E6ECE8;
  --text-muted: #93A398;
  --accent: #7FB069;
  --accent-foreground: #0E1410;
  --border: #2A362F;
  --border-strong: #3A4B41;
  --success: #7FB069;
  --warning: #E0A458;
  --danger: #D96B6B;
  --radius-sm: 8px;
  --radius-md: 12px;
  --radius-lg: 16px;
  --shadow-card: 0 8px 28px -14px rgba(0, 0, 0, 0.55);
}
```
- **Fontes:** `npm i @fontsource-variable/newsreader @fontsource-variable/outfit` (`Newsreader` para títulos/leitura; `Outfit` para controles).
- **Acabamento:** Modo escuro orgânico quente (zero azul frio), baixa fadiga ocular, espaçamento amplo.

---

## 8. Monochrome Swiss Dark *(OLED Mobile / Analytics / Crypto / Trading)*
**Ideal para:** Apps Android com tela AMOLED, painéis de métricas densas, terminais modernos.

```css
[data-theme="monochrome-swiss-dark"] {
  --bg: #000000;
  --surface: #0C0C0C;
  --surface-elevated: #161616;
  --text-primary: #FAFAFA;
  --text-muted: #888888;
  --accent: #FFFFFF;
  --accent-foreground: #000000;
  --border: #222222;
  --border-strong: #333333;
  --success: #10B981;
  --warning: #F59E0B;
  --danger: #F43F5E;
  --radius-sm: 4px;
  --radius-md: 6px;
  --radius-lg: 10px;
  --shadow-card: none;
}
```
- **Fontes:** `npm i @fontsource-variable/archivo @fontsource-variable/fira-code` (`Archivo` + `Fira Code`).
- **Acabamento:** Preto absoluto `#000000` (economia real de bateria OLED), botões primários por inversão total (branco puro com texto preto), cor semântica apenas em variações positivas/negativas.

---

## 9. Soft Glass / Spatial *(Apple-Inspired / Utilitários Premium)*
**Ideal para:** Aplicativos desktop elegantes, dashboards pessoais, reprodutores de mídia, ferramentas visuais.

```css
[data-theme="soft-glass"] {
  --bg: #EEF1F6;
  --surface: rgba(255, 255, 255, 0.72);
  --surface-elevated: rgba(255, 255, 255, 0.88);
  --text-primary: #1D1D1F;
  --text-muted: #6E6E73;
  --accent: #0071E3;
  --accent-foreground: #FFFFFF;
  --border: rgba(255, 255, 255, 0.65);
  --border-strong: rgba(0, 0, 0, 0.08);
  --success: #28CD41;
  --warning: #FF9F0A;
  --danger: #FF3B30;
  --radius-sm: 10px;
  --radius-md: 16px;
  --radius-lg: 22px;
  --shadow-card: 0 12px 32px -12px rgba(0, 0, 0, 0.08), inset 0 1px 0 rgba(255, 255, 255, 0.9);
}
```
- **Fontes:** `npm i @fontsource-variable/bricolage-grotesque @fontsource-variable/onest` (`Bricolage Grotesque` + `Onest`).
- **Acabamento:** Combine `--surface` com `backdrop-blur-xl` sobre um fundo sutil com gradiente radial quase imperceptível (`#EEF1F6` → `#E5ECF4`).

---

## Regra de Mistura e Customização
- Ao gerar o Playground Visual (`references/playground-template.md`), selecione **4 a 6 arquétipos de famílias opostas** (ex: 1 escuro técnico + 1 claro editorial + 1 quente orgânico + 1 minimalista OLED ou hardware).
- Nunca aplique estilos diretamente via classes Tailwind hardcoded (`bg-slate-900`, `text-gray-500`) quando existir token semântico (`bg-[var(--bg)]`, `text-[var(--text-muted)]` ou aliases mapeados no `@theme` do Tailwind v4).
