# Finanças Pessoais — PWA

Calculadora de renda mensal com controle de despesas. Funciona offline e pode ser instalada como app no celular.

## Arquivos

```
financas.html       → app principal
manifest.json       → configuração do PWA
service-worker.js   → cache offline
icon.svg            → ícone do app
```

---

## Como publicar no GitHub Pages

### 1. Criar repositório público no GitHub

1. Acesse [github.com](https://github.com) e faça login
2. Clique em **New repository**
3. Dê um nome (ex: `financas`)
4. Marque **Public**
5. Clique em **Create repository**

### 2. Subir os arquivos

No terminal, dentro da pasta do projeto:

```bash
git init
git add financas.html manifest.json service-worker.js icon.svg
git commit -m "Primeiro commit"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/financas.git
git push -u origin main
```

> Substitua `SEU_USUARIO` pelo seu nome de usuário do GitHub.

### 3. Ativar o GitHub Pages

1. No repositório, clique em **Settings**
2. No menu lateral, clique em **Pages**
3. Em **Branch**, selecione `main` e a pasta `/ (root)`
4. Clique em **Save**
5. Aguarde ~1 minuto e acesse o link gerado:
   ```
   https://SEU_USUARIO.github.io/financas/financas.html
   ```

---

## Como instalar como app

### Android (Chrome)
1. Abra o link no Chrome
2. Toque nos três pontos (⋮) no canto superior direito
3. Toque em **"Adicionar à tela inicial"**
4. Confirme — o app aparecerá na tela inicial como um ícone nativo

### iPhone / iPad (Safari)
1. Abra o link no **Safari** (não funciona em outros browsers no iOS)
2. Toque no botão de compartilhar (□↑) na barra inferior
3. Role e toque em **"Adicionar à Tela de Início"**
4. Confirme — o app aparecerá na tela inicial

---

## Funcionamento offline

Após a primeira visita, o app funciona **completamente offline** — exceto pela cotação do dólar, que requer conexão. Se não houver internet, um campo manual é liberado para digitar a cotação.
