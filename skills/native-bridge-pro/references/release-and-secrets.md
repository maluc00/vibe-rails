# Segurança, Segredos e Checklist de Publicação (Release)

Regras finais para garantir que seu app não vaze chaves, não seja rejeitado pela Google Play e não gere alertas falsos desnecessários.

---

## 1. Regra Absoluta de Segredos no Vite
- Qualquer variável começando com `VITE_` é embutida em texto claro no JavaScript final. **Nunca** coloque chaves de API pagas, segredos de banco de dados ou senhas em `VITE_*`.
- Se o app chamar uma API externa paga (ex: IA, pagamento), use uma destas duas arquiteturas seguras:
  1. **BYOK (Bring Your Own Key):** O próprio usuário digita sua chave nas Configurações e ela fica salva apenas localmente no dispositivo dele (Electron `safeStorage` ou armazenamento local do aparelho).
  2. **Proxy Backend leve:** Um endpoint serverless (Cloudflare Workers / Supabase Edge Function) guarda a chave secreta no servidor e aplica rate-limit.

---

## 2. Content Security Policy (CSP)
Em projetos Electron, defina uma meta tag CSP restritiva no `index.html` de produção bloqueando scripts inline arbitrários (`script-src 'self'`) e permitindo apenas as origens externas realmente necessárias em `connect-src`.

---

## 3. Checklist Pré-Publicação (Google Play & Desktop)

### Capacitor Android (`.apk` / `.aab`)
- [ ] `appId` único definido em `capacitor.config.ts` (ex: `com.seunome.meuapp`), sem `com.example.*`.
- [ ] `versionCode` (inteiro crescente) e `versionName` atualizados em `android/app/build.gradle`.
- [ ] Ícone adaptativo (foreground + background) e Splash Screen gerados (`@capacitor/assets`).
- [ ] Apenas permissões realmente usadas declaradas em `AndroidManifest.xml` (permissões extras causam rejeição na Play Store).
- [ ] Testado em modo avião (offline) e com tela rotacionada/redimensionada.
- [ ] Arquivo `.keystore` / `.jks` guardado em backup seguro **fora** do repositório Git.

### Electron Desktop (Windows / macOS / Linux)
- [ ] `npm run build` + build do `electron-builder` passam sem erros de caminhos relativos (`base: "./"` no `vite.config.ts`).
- [ ] Fontes carregam 100% offline (`@fontsource-variable/*`).
- [ ] Nenhuma janela DevTools abre automaticamente em build de produção (`!app.isPackaged`).
- [ ] Ícones de app (`.ico` Windows / `.icns` macOS / `.png` Linux) configurados.
