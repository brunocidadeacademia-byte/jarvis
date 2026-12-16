# Próximos passos

O que já está pronto e o que ficou para depois.

## Pronto

- **Jarvis do Mac (este repositório):** voz e escuta em português, ativação por
  "Ei Jarvis", visual de anel de fogo, atalhos para CRM, WhatsApp Web e roteiros.
  Compila e passa nos testes. Ainda não foi testado com voz num Mac de verdade.
- **Jarvis no claude.ai:** versão que roda no navegador e no celular, com voz,
  memória, Gmail, Agenda e Drive. Fica salvo na conta do Claude.

## Para fazer depois

1. **Instalar no Mac**, seguindo o [LEIA-ME.md](LEIA-ME.md):
   - [x] baixar o instalador do Node.js
   - [ ] instalar o Node.js e conferir com `node -v`
   - [ ] instalar o Claude Code e fazer login
   - [ ] instalar a extensão do Claude no Chrome
   - [ ] baixar este repositório, `npm install`, criar o `.env.local`, `npm start`
   - [ ] baixar a voz Felipe (Melhorada) em português no Mac
2. **Testar de verdade:** "Ei Jarvis", abrir o CRM, abrir o WhatsApp, pedir um roteiro.
3. **CRM com leitura e escrita por voz:** criar um conector que dê acesso às
   funções do CRM (listar negociações, mudar etapa, criar negócio). Precisa do
   código do CRM ou de um usuário de teste.
4. **WhatsApp completo** (ler e enviar sozinho): também via conector. Hoje ele
   abre o WhatsApp Web e prepara a mensagem para você enviar.
