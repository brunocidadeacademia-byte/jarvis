# Jarvis — versão em português para o Mac

Assistente de voz com interface holográfica que roda no seu Mac. Você diz
**"Ei Jarvis"**, ele acorda, escuta, responde em voz alta e faz coisas de verdade:
abre o CRM, o WhatsApp Web e outros sites no seu Chrome, pesquisa na web,
escreve roteiros de Reels e lê sua agenda e seus e-mails.

O "cérebro" é o Claude Code, usando a sua assinatura. Não precisa de chave de
API. O rosto é uma página no Chrome.

Esta versão é uma adaptação do projeto aberto
[adewaskar/jarvis](https://github.com/adewaskar/jarvis) (licença MIT), com:

- escuta, voz e personalidade em **português do Brasil**;
- palavra de ativação **"Ei Jarvis"** (também "Oi Jarvis", "Fala Jarvis" ou só "Jarvis");
- visual com o **anel de fogo** laranja, rosa e azul;
- atalhos para o **CRM da empresa**, o **WhatsApp Web** e roteiros de **Reels**.

---

## Do que você precisa

1. **Um Mac** com o **Google Chrome**.
2. **Node.js 20 ou mais novo**: baixe o instalador "LTS" em <https://nodejs.org> e instale.
3. **Claude Code instalado e logado** na sua conta do Claude.
4. **A extensão do Claude no Chrome** (Claude in Chrome), logada na mesma conta.
   É ela que deixa o Jarvis abrir e ler sites no seu Chrome, onde você já está
   logado no CRM e no WhatsApp.
5. **Opcional:** uma chave da **ElevenLabs**, para uma voz mais natural e uma
   escuta melhor. Sem ela, ele usa a voz e a escuta do próprio Mac e do Chrome.

---

## Instalação, passo a passo

Abra o app **Terminal** (Cmd + Espaço, digite "Terminal").

**1. Instale o Claude Code e faça login** (pule se já tiver):

```bash
npm install -g @anthropic-ai/claude-code
```

```bash
claude
```

Siga o login no navegador. Depois feche com `/exit`.

**2. Baixe este projeto.** O jeito mais simples: na página deste repositório no
GitHub, clique em **Code → Download ZIP**, descompacte e mova a pasta para a sua
pasta pessoal com o nome `jarvis`. Depois, no Terminal:

```bash
cd ~/jarvis
```

**3. Instale as dependências e confira se está tudo certo:**

```bash
npm install
```

```bash
npm run setup
```

O `setup` diz, em linguagem simples, se falta alguma coisa.

**4. Deixe a voz em português bonita (recomendado, grátis).** No Mac:
Ajustes do Sistema → Acessibilidade → Conteúdo Falado → Voz do Sistema →
Gerenciar Vozes → **Português (Brasil)** → baixe a voz **Felipe (Melhorada)**
ou **Premium**. O Jarvis escolhe ela sozinho.

**5. Configure o que é só seu.** Na pasta do Jarvis, crie um arquivo chamado
`.env.local` (com o ponto no começo) com este conteúdo, trocando pelos seus dados:

```
JARVIS_NOME=Seu nome
JARVIS_SOBRE=Uma frase sobre você e o seu trabalho, por exemplo: produz Reels contando histórias de lutadores.
JARVIS_CRM_URL=https://endereço-do-seu-crm/...
```

Esse arquivo fica só no seu Mac: o Git ignora ele, então nada disso vai para o
GitHub. Tudo é opcional; sem o arquivo, o Jarvis funciona, só não sabe seu nome
nem onde fica o seu CRM.

---

## Como ligar

No Terminal, dentro da pasta do Jarvis:

```bash
npm start
```

Abra **http://localhost:5173** no **Chrome** (uma janela normal, não uma
prévia dentro de outro app), clique em **INICIAR**, permita o microfone e diga
**"Ei Jarvis"**.

### Os três modos de ligar

| Comando | O que ele pode fazer |
|---|---|
| `npm start` | Conversar, pesquisar, **abrir e ler** sites (CRM, WhatsApp). Não clica nem digita nada. É o mais seguro. |
| `npm start -- --writes` | Tudo acima **e também** clicar e digitar no Chrome: mover negócio no CRM, escrever mensagem no WhatsApp. Ele sempre fala o que vai fazer e espera você confirmar. |
| `JARVIS_ACCOUNT_CONNECTORS=1 npm start` | Liga os conectores da sua conta do claude.ai (Gmail, Google Agenda, Drive). Pode juntar com `-- --writes`. |

Para desligar: volte ao Terminal e aperte **Ctrl + C**.

---

## O que falar para ele

- "Ei Jarvis, abre o funil de vendas do CRM."
- "Ei Jarvis, quais negociações estão paradas em proposta?"
- "Ei Jarvis, abre o WhatsApp."
- "Ei Jarvis, prepara uma mensagem pro João dizendo que a reunião mudou para as três."
- "Ei Jarvis, me dá três ideias de Reels de MMA."
- "Ei Jarvis, escreve um roteiro sobre a história do Poatan."
- "Ei Jarvis, o que tenho na agenda amanhã?" (com os conectores ligados)

Você pode **interromper** a qualquer momento: é só falar por cima, ou dizer
"pare", "chega" ou "espera".

### Teclas

| Tecla | Faz |
|---|---|
| **Espaço** | Falar sem dizer "Ei Jarvis" |
| **Esc** | Mandar ele parar e voltar a esperar |
| **V** | Trocar a voz |
| **D** | Painel de diagnóstico (ver se ele está ouvindo e falando) |
| **T** | Teste rápido de áudio |

---

## Problemas comuns

- **Ele não me ouve.** Use o **Chrome**, numa janela normal, e permita o
  microfone. Aperte **D** para ver o diagnóstico.
- **Ele não fala.** Aperte **T** para o teste de áudio. Confira o volume do Mac.
- **"A ponte não responde".** O Terminal com o `npm start` precisa continuar
  aberto. Se fechou, rode `npm start` de novo.
- **Ele não abre sites.** Confira se a extensão do Claude está instalada e
  logada no Chrome, e se o Chrome está aberto.
- **Ele entendeu errado o nome.** O reconhecimento às vezes escreve "Travis" ou
  "Jarbas"; ele aceita essas variações. Falar "Ei Jarvis" com uma pequena pausa
  antes do pedido ajuda.

---

## Personalizar

- **Seus dados pessoais** (veja "Configure o que é só seu", acima) ficam no
  arquivo `.env.local`, que nunca vai para o GitHub.
- **Personalidade e instruções:** ficam em `bridge/server.mjs`, nos blocos
  `PROMPT_CORE` (jeito de falar) e `PROMPT_PESSOAL` (CRM, WhatsApp, roteiros).
- **Cores:** `src/store.ts` (`phaseColor`) e `src/scene/Core.tsx` (o anel).

---

## Segurança

- Ele só escuta na sua própria máquina (`localhost`), ninguém de fora acessa.
- No modo normal (`npm start`) ele **não clica, não digita e não envia nada**.
- Mesmo com `--writes`, a instrução dele é sempre dizer o que vai fazer e esperar
  você confirmar antes de enviar mensagem ou mexer no CRM.
- Arquivos sensíveis do Mac (como `~/.ssh` e `~/.claude`) ficam bloqueados.

A documentação técnica completa, em inglês, está no [README.md](README.md).
