# SuperDocs

**SuperDocs** é um kit inicial de documentação de código aberto construído com **Next.js (App Router)**, **React**, **TypeScript** e **Tailwind CSS**. Ele foi projetado para simplificar a criação de documentações de produtos, manuais técnicos e bases de conhecimento modernas usando **MDX**, com suporte nativo a diagramas, fórmulas matemáticas, busca rápida e temas claro/escuro.

## Índice

- [Stack Tecnológica](#stack-tecnológica)
- [Funcionalidades](#funcionalidades)
- [Pré-requisitos](#pré-requisitos)
- [Instalação e Execução](#instalação-e-execução)
- [Scripts Disponíveis](#scripts-disponíveis)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Configuração](#configuração)
- [Componentes MDX](#componentes-mdx)
- [Capturas de Tela](#capturas-de-tela)
- [Contribuindo](#contribuindo)
- [Licença](#licença)

## Stack Tecnológica

- **Framework:** [Next.js 15](https://nextjs.org/) (App Router, SSG via `generateStaticParams`)
- **Interface:** [React 19](https://react.dev/), [Tailwind CSS](https://tailwindcss.com/), [Radix UI](https://www.radix-ui.com/), [React Icons](https://react-icons.github.io/react-icons/) e fontes [Geist](https://vercel.com/font)
- **Linguagem:** [TypeScript](https://www.typescriptlang.org/)
- **Conteúdo & MDX:** `next-mdx-remote`, `gray-matter`, `remark-gfm`, `rehype-katex`, `rehype-prism-plus`, `rehype-code-titles`, `rehype-slug`, `rehype-autolink-headings`
- **Diagramas:** [Mermaid.js](https://mermaid.js.org/)
- **Temas & Analytics:** `next-themes` e `@next/third-parties` (Google Tag Manager)
- **Qualidade de Código:** ESLint, Prettier (`prettier-plugin-tailwindcss`, `@ianvs/prettier-plugin-sort-imports`) e Husky

## Funcionalidades

### Criação de Conteúdo

- **MDX com Frontmatter:** Escreva páginas em `contents/docs/<rota>/index.mdx` com suporte a metadados (`title`, `description`, `keywords`) e componentes JSX.
- **GitHub Flavored Markdown (GFM):** Suporte a tabelas, listas de tarefas e formatação estendida via `remark-gfm`.
- **Diagramas Mermaid.js:** Renderização de fluxogramas e diagramas diretamente no MDX com o componente `<Mermaid />`.
- **Matemática LaTeX:** Suporte a fórmulas matemáticas com `rehype-katex`.
- **Blocos de Código Aprimorados:** Realce de sintaxe (`rehype-prism-plus`), títulos em blocos de código (`rehype-code-titles`), numeração de linhas e botão para copiar código.

### Navegação e Experiência de Leitura

- **Navegação Multinível:** Barra lateral configurável com seções, subpáginas aninhadas e divisores.
- **Breadcrumb e Paginação:** Trilha de navegação no topo da página e links de página anterior/próxima no rodapé do documento.
- **Sumário Dinâmico (TOC):** Tabela de conteúdo gerada automaticamente a partir dos títulos (`h2`–`h4`) da página.
- **Busca Rápida (`Ctrl+K` / `Cmd+K`):** Modal de busca com destaque de termos e atalho de teclado.
- **Botão Voltar ao Topo e Feedback:** Links rápidos na barra lateral direita para abrir issues de feedback ou editar a página diretamente no GitHub.

### Temas, SEO e Integrações

- **Modos Claro e Escuro:** Alternância de tema com persistência e suporte ao tema do sistema (`next-themes`).
- **SEO Automatizado:** Geração de `metadata` (Open Graph, Twitter Cards, canonical URL), `sitemap.xml` e `robots.txt`.
- **Carregamento Local ou via GitHub:** Opção para ler arquivos MDX localmente ou diretamente de um repositório GitHub (`loadfromgithub`).
- **Google Tag Manager:** Integração opcional via `@next/third-parties/google`.

## Pré-requisitos

- **Node.js** (recomendado v20 ou superior) e **npm**
- **Git**

## Instalação e Execução

1. Clone o repositório:

   ```bash
   git clone https://github.com/danielrocs/superdocs.git
   cd superdocs
   ```

2. Instale as dependências:

   ```bash
   npm install
   ```

3. Inicie o servidor de desenvolvimento:

   ```bash
   npm run dev
   ```

4. Acesse [http://localhost:3000](http://localhost:3000) no navegador.

### Build de Produção

```bash
npm run build
npm run start
```

> **Deploy na Vercel:** O projeto é compatível com deploy direto na [Vercel](https://vercel.com/), que executa `next build` automaticamente.

## Scripts Disponíveis

| Script                          | Descrição                                                                   |
| ------------------------------- | --------------------------------------------------------------------------- |
| `npm run dev`                   | Inicia o servidor de desenvolvimento Next.js                                |
| `npm run build`                 | Gera o build otimizado de produção                                          |
| `npm run start`                 | Inicia o servidor Next.js em modo de produção                               |
| `npm run lint`                  | Executa o ESLint no projeto                                                 |
| `npm run lint:fix`              | Executa o ESLint corrigindo problemas automaticamente                       |
| `npm run format`                | Formata os arquivos com Prettier                                            |
| `npm run format:check`          | Verifica a formatação dos arquivos com Prettier                             |
| `npm run generate-content-json` | Executa `scripts/content.ts` para gerar `public/search-data/documents.json` |
| `npm run prepare`               | Configura os hooks do Git com Husky                                         |

## Estrutura do Projeto

```text
superdocs/
├── app/                    # Rotas Next.js App Router (home, docs/[[...slug]], sitemap, robots)
├── components/
│   ├── markdown/           # Componentes disponíveis no MDX (Card, Note, Step, Mermaid, FileTree...)
│   ├── navigation/         # Navbar, Sidebar, Search, TOC, Breadcrumb, Pagination, Footer
│   └── ui/                 # Componentes base de UI (Radix UI + Tailwind CSS)
├── contents/
│   └── docs/               # Páginas de documentação em MDX (cada rota usa index.mdx)
├── lib/                    # Utilitários, parser MDX, metadados, rotas e registro de componentes
├── public/                 # Arquivos estáticos e capturas de tela
├── scripts/                # Script de indexação de conteúdo MDX para busca
└── settings/               # Configurações centrais do site, navegação, ícones e árvore de docs
```

## Configuração

A personalização principal do projeto fica concentrada no diretório `settings/`:

- **`settings/settings.ts`**: URL base, nome do site (`sitename`), descrição, palavras-chave de SEO, imagens Open Graph, Google Tag Manager (`gtm`, `gtmconnected`), rodapé (`companyname`, `companylink`), exibição de barra lateral direita, TOC, feedback, botão de topo e `loadfromgithub`.
- **`settings/documents.ts`**: Estrutura hierárquica dos documentos exibidos na barra lateral e usados na paginação/rotas.
- **`settings/navigation.tsx`**: Links principais da barra de navegação superior e URL do repositório GitHub (`GitHubLink`).
- **`settings/icons.ts`**: Mapeamento de ícones utilizados nos componentes.

## Componentes MDX

Os seguintes componentes estão registrados em `lib/components.ts` e podem ser usados diretamente nos arquivos `.mdx`:

- `<Card />` e `<CardGrid />` — Cartões informativos e grade de cartões
- `<Note />` — Caixas de aviso/destaque
- `<Step />` e `<StepItem />` — Passos numerados para tutoriais
- `<Tabs />`, `<TabsList />`, `<TabsTrigger />` e `<TabsContent />` — Conteúdo em abas
- `<FileTree />`, `<Folder />` e `<File />` — Visualização de estrutura de arquivos
- `<Mermaid />` — Renderização de diagramas Mermaid.js

## Capturas de Tela

![Tela Principal](./public/screens/screen-10.png)
_Tela Principal_

![Tela de Documento](./public/screens/screen-12.png)
_Tela de Documento_

## Contribuindo

1. Faça um fork do repositório.
2. Crie uma branch para sua alteração (`git checkout -b minha-feature`).
3. Faça commit das alterações (`git commit -m 'Adiciona nova funcionalidade'`).
4. Envie para o repositório remoto (`git push origin minha-feature`).
5. Abra um Pull Request.

## Licença

Este projeto está licenciado sob a Licença MIT. Consulte o arquivo [LICENSE](./LICENSE) para mais detalhes.
