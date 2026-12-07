
# Keyra

Gerenciador de senhas para a família, para **Windows 10 e 11**. O cofre é criptografado no próprio computador antes de ser salvo ou enviado para a nuvem, e abre em qualquer PC da casa com o seu e-mail e a sua senha mestra.

Criei o Keyra como projeto pessoal para aprender, na prática, como funcionam criptografia, derivação de chaves e autenticação, e ao mesmo tempo resolver um problema real: guardar as senhas da casa em um lugar só, de forma segura.

> **Projeto de estudo.** O código não passou por auditoria de segurança. Use por sua conta e risco e não guarde nada crítico sem entender como ele funciona.

**Baixar:** [Keyra-Setup.exe](https://github.com/0Beato/Keyra/releases/latest/download/Keyra-Setup.exe) · **Site:** https://keyras.netlify.app/

---

## O que eu aprendi fazendo

- A diferença entre **guardar um hash** e **derivar uma chave**, e por que um gerenciador de senhas não precisa (nem deve) guardar a senha mestra.
- Por que um KDF lento e que gasta memória, como o **Argon2id**, deixa tentativas de adivinhar a senha caras de verdade.
- Por que o **IV nunca pode se repetir** no AES-GCM, e como o modo autenticado protege contra alteração dos dados.
- Como separar **autenticação** (quem pode acessar o servidor) de **criptografia** (quem consegue ler o conteúdo), derivando duas chaves diferentes da mesma senha.
- Como sincronizar entre computadores sem que o servidor consiga ler nada.

## Funcionalidades

- **Senha mestra** que protege todo o cofre. Ela nunca é salva nem enviada para lugar nenhum.
- **Mais de 20 tipos de itens:** senhas, cartões, documentos, Wi-Fi, contas bancárias, notas seguras e outros.
- **Conta e sincronização:** entre com e-mail e senha mestra em outro PC e o cofre aparece. Sem internet, ele abre a cópia local e envia as alterações quando a conexão volta.
- **Cada pessoa da família tem a própria conta** e o próprio cofre.
- **Gerador de senhas** fortes, com indicador de força.
- **Torre de vigia:** mostra senhas fracas, repetidas ou antigas e dá uma nota para o cofre.
- **Códigos 2FA** de 6 dígitos para a verificação em duas etapas.
- **Importação** do Chrome, Edge, Brave, Firefox, 1Password, Bitwarden e LastPass.
- **Bloqueio automático** por inatividade e quando o Windows é bloqueado ou suspenso.
- **Área de transferência limpa sozinha** depois de copiar uma senha.
- **Backup** do cofre (continua criptografado) e restauração em um PC novo.
- **Tema claro e escuro.**

## Como a segurança funciona

```
senha mestra ──► Argon2id (64 MiB, 3 passadas)
                    │
                    ▼
              chave de 256 bits (só na memória)
                    │
       cofre ──────►│ AES-256-GCM (IV aleatório de 12 bytes a cada gravação)
                    ▼
              texto cifrado ──► disco do PC e nuvem
```

1. A senha mestra passa pelo **Argon2id** e vira uma chave de 256 bits. A senha mestra **nunca** é armazenada, nem em forma de hash.
2. O cofre inteiro é cifrado com **AES-256-GCM** e um **IV novo** a cada gravação. O GCM também garante integridade: se o arquivo for alterado, a decifragem falha.
3. Na conta, a senha mestra gera **duas chaves** diferentes (via HKDF): uma só para entrar no servidor e outra que cifra o cofre e nunca sai do PC. O servidor recebe apenas dados ilegíveis.
4. A chave existe **só na memória** do processo principal enquanto o cofre está aberto, e é descartada ao bloquear.

O cofre local fica em `%APPDATA%\Keyra\vault.keyra`.

## Tecnologias

- **Electron** e **React**, com **Vite**
- **Node.js crypto** (AES-256-GCM, HKDF) e **Argon2id** via `hash-wasm`
- **Supabase** para as contas e a sincronização (com Row Level Security)
- **electron-builder** para gerar o instalador

> ⚠️ A senha mestra **não pode ser recuperada**. Se for esquecida, os dados ficam inacessíveis. É assim que tem que ser.

## Autor

Gabriel Beato · https://keyras.netlify.app/
