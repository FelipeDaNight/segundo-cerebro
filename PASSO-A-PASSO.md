# Passo a passo: abrir o Segundo Cérebro no seu PC (Windows / PowerShell)

## O que tem aqui
- `CLAUDE.md`: as instruções do agente. O Claude Code lê esse arquivo sozinho sempre que você abre a pasta.
- `leads/`: fichas dos negócios e a lista de bloqueio.
- `demos/`: uma pasta por demo.
- `relatorios/`: um relatório por dia.

## 1. Instalar o que falta (só na primeira vez)
Confira se o Git e o Node estão instalados:

```powershell
git --version
```

```powershell
node --version
```

Se algum der erro, instale:
- Git: https://git-scm.com/download/win
- Node.js (versão LTS): https://nodejs.org

Depois instale o Claude Code:

```powershell
npm install -g @anthropic-ai/claude-code
```

## 2. Baixar o projeto
Escolha uma pasta (por exemplo, Documentos) e clone:

```powershell
cd $HOME\Documents
```

```powershell
git clone https://github.com/felipedanight/segundo-cerebro.git
```

```powershell
cd segundo-cerebro
```

Os arquivos estão na branch `claude/admiring-faraday-55f1j7`. Mude para ela:

```powershell
git checkout claude/admiring-faraday-55f1j7
```

> Já tinha clonado antes? Entre na pasta e rode `git fetch origin`, depois o `git checkout` acima. Um `git pull` sozinho não funciona aqui, porque o repositório estava vazio quando você clonou.

## 3. Preencher o que está em branco
Abra o `CLAUDE.md` (Bloco de Notas ou VS Code) e troque:
- os `R$ [_]` e `[__] dias` da tabela de preços;
- `[Mercado Pago / Asaas / Pix da conta PJ do Felipe]` pelo gateway que você usa.

Sem preços, o agente não pode negociar: a regra dele é nunca inventar preço.

Salve as mudanças no Git:

```powershell
git add .
```

```powershell
git commit -m "Preenche tabela de precos e gateway"
```

```powershell
git push
```

## 4. Abrir o agente
Dentro da pasta `segundo-cerebro`:

```powershell
claude
```

Na primeira vez ele pede login (use sua conta do Claude). Depois é só pedir, por exemplo:

- `Faça a Etapa 1: encontre 5 leads em Morrinhos e salve as fichas em leads/`
- `Monte a demo do lead X em demos/`
- `Faça o relatório de hoje em relatorios/`

## O que ele ainda não faz sozinho
- **Mandar WhatsApp, Instagram ou e-mail** e **gerar cobrança** no Mercado Pago/Asaas: o Claude Code não tem acesso a essas contas de fábrica. Até você conectar essas integrações, ele escreve a mensagem e você envia.
- **Publicar a demo num link**: precisa de uma hospedagem (Netlify, Vercel ou GitHub Pages). Ele pode te guiar para configurar.
