# Gera Ata — Atas de Reunião com IA

Aplicação web que transcreve a reunião pelo navegador, gera a ata estruturada com IA (Google Gemini) e exporta o resultado em Word (.docx).


## O problema

Depois de uma reunião, alguém precisa transformar anotações soltas em uma ata organizada — participantes, pautas, decisões e responsáveis. É um trabalho manual, demorado e fácil de adiar, e a ata acaba saindo dias depois (ou nunca).

## A solução

A aplicação grava e transcreve a fala da reunião usando o reconhecimento de voz do navegador, envia a transcrição para o modelo Gemini gerar a ata formatada e permite baixar o documento em `.docx` para revisão e distribuição.

## Funcionalidades

- **Transcrição de voz** no navegador (iniciar/parar gravação, texto em tempo real)
- **Geração da ata com IA** a partir da transcrição, via rota de API no servidor
- **Visualização e edição** do resultado antes de exportar
- **Exportação em Word (.docx)** com título e parágrafos formatados

## Stack

| Camada | Tecnologias |
| --- | --- |
| Web | Next.js 15 (App Router, Turbopack), React 19, TypeScript |
| Estilo | Tailwind CSS 4 |
| IA | Google Gemini (`gemini-2.0-flash`) via API REST, chamado do servidor |
| Exportação | docx + file-saver |

## Arquitetura

```mermaid
flowchart LR
    A[Navegador<br/>transcrição de voz] --> B[Rota de API<br/>Next.js /api/gerarAta]
    B -->|chave no servidor| C[Google Gemini]
    C --> B
    B --> D[Ata gerada]
    D --> E[Download .docx]
```

A chave da API do Google fica apenas no servidor (variável de ambiente lida na rota de API) e nunca é exposta ao navegador.

## Como rodar

Pré-requisitos: Node.js 20+ e uma chave da API do Google AI (Gemini).

```bash
git clone https://github.com/VictorGrano/gera-ata.git
cd gera-ata
npm install
```

Crie um arquivo `.env.local` na raiz com a sua chave (valor de exemplo):

```env
GOOGLE_API_KEY=sua_chave_aqui
```

```bash
npm run dev
```

Abra [http://localhost:3000](http://localhost:3000). Para build de produção: `npm run build` e depois `npm start`. Lint: `npm run lint`.

> A transcrição usa a Web Speech API, com melhor suporte no Google Chrome.

## Estrutura do repositório

```text
gera-ata/
└── src/app/
    ├── page.tsx              # Tela principal: transcrição, geração e exportação
    ├── components/           # Transcricao e VisualizadorAta
    └── api/gerarAta/route.ts # Rota de servidor que chama o Gemini
```

## Status e limitações

- Projeto funcional de ponta a ponta: transcreve, gera e exporta a ata.
- A exportação hoje é apenas em `.docx` (sem PDF por enquanto).
- A qualidade da transcrição depende do navegador, do microfone e do ambiente; atas geradas devem ser revisadas antes do envio.
- Sem testes automatizados por enquanto.

## O que aprendi

- Integrar um modelo de IA generativa em um produto real, com a chave protegida no servidor.
- Trabalhar com Next.js App Router e rotas de API em TypeScript.
- Gerar documentos Word programaticamente a partir de texto estruturado.
