# Marcio Demelo — Landing Page (EN / PT / ES)

Landing page em três idiomas para **Marcio Demelo**, *Mortgage Loan Originator* da **Amethyst Mortgage** (Miami, FL), no estilo do template **Levi (index-12)**: navbar flutuante, hero com foto, cards de serviço, faixa de números, CTA verde, depoimentos, FAQ, contato e rodapé escuro.

Cada página é um arquivo único, com HTML, CSS e JavaScript embutidos e imagens locais. Não precisa de build, servidor ou banco de dados: basta abrir no navegador ou publicar a pasta.

| Arquivo | Idioma | `lang` | Observação |
|---|---|---|---|
| `index.html` | Inglês | `en` | **Página principal / padrão** (raiz do site) |
| `pt.html` | Português | `pt-BR` | |
| `es.html` | Espanhol | `es` | |

As três páginas têm o mesmo layout e se conectam pelo seletor **EN | PT | ES** (barra superior e menu lateral), com `<link rel="alternate" hreflang>` recíprocos e `x-default` apontando para `index.html`.

> **Dados a revisar antes de publicar:** os casos recentes (valores, códigos `MD-001…MD-006`, bairros e metragens), os textos do blog (links de exemplo) e os links de Política de Privacidade / Termos de Uso são **conteúdo ilustrativo**. Telefone, e-mail, endereço, NMLS, prêmio e depoimentos vieram de perfis públicos e da página do corretor na Amethyst Mortgage.

---

## 1. Estrutura

```
Projeto01/
├── index.html          ← versão em inglês (padrão)
├── pt.html             ← versão em português
├── es.html             ← versão em espanhol
├── README.md           ← este guia
└── assets/
    └── img/            ← fotos usadas nas três páginas
```

Para publicar, envie os **três HTMLs** e a pasta `assets/` juntos, mantendo a mesma estrutura. Se o site for para o domínio da Amethyst, o caminho natural é publicar o conteúdo de `index.html` na raiz (ou redirecionar a raiz para ele).

---

## 2. Onde editar

Cada HTML é independente. Ao mudar um texto, procure o mesmo trecho nos três arquivos (Ctrl+F) para manter os idiomas alinhados. Os comentários `✏️ EDITE` marcam os blocos editáveis.

| O que mudar | Como encontrar | Observações |
|---|---|---|
| **Número do WhatsApp** | busca `CONFIGURAÇÃO RÁPIDA` ou `var WHATSAPP` | Somente dígitos com DDI: `19178436850`. Vale para todos os botões e formulários. Repita nos três arquivos. |
| Nome, cargo e logo | busca `logo-text` | Aparece na navbar, menu lateral, rodapé e `<title>`. O ícone da casa é um SVG inline. |
| Telefone, e-mail, endereço, horário | busca `(917) 843-6850` / `marcio@amethystmortgage.com` | Também nos links `tel:` e `mailto:` e no bloco de contato/rodapé. |
| SEO | início do arquivo | `<title>`, `description`, Open Graph e o bloco `application/ld+json` (tipo `FinancialService`). |
| Hero | busca `HERO` | Eyebrow, título, texto, botões e selos (NMLS, 20+ anos, idiomas). |
| Sobre mim | busca `SOBRE MIM` | Texto, destaques e foto `assets/img/broker.jpg`. |
| Simulador | busca `SIMULADOR` | Valores iniciais (`value="500000"`, `100000`, `6.5`), prazo padrão e aviso. Formatação em dólar por idioma. |
| Serviços | busca `SERVIÇOS` | 6 cards: foto, ícone, título, texto e mensagem do WhatsApp. |
| Como funciona | busca `COMO FUNCIONA` | 5 etapas; cada `<div class="step">` tem `data-img`, `data-alt`, título e descrição. |
| Números | busca `NÚMEROS` | Edite `data-count` e o sufixo de cada card; a animação usa esse valor. |
| Diferenciais | busca `DIFERENCIAIS` | 4 cards com ícone, título, texto e frase de destaque. |
| Faixa de pré-aprovação | busca `PRÉ-APROVAÇÃO` | Título, texto, botão e foto `assets/img/cta-clientes.jpg`. |
| Depoimentos | busca `DEPOIMENTOS` | 3 slides (frase, nome, contexto, avatar e estrelas). |
| FAQ | busca `PERGUNTAS FREQUENTES` | 6 perguntas; a primeira abre expandida. |
| Contato | busca `CONTATO` | Horário, e-mail, telefone, escritório e formulário. |
| Casos recentes | busca `CASOS RECENTES` | 6 cards. Para adicionar, copie um `<article class="property-card">` e ajuste `data-category` (`compra`, `refinanciamento` ou `investimento`), preço, dados e `data-wa`. |
| Blog | busca `BLOG` | 3 posts: categoria, data, título, resumo, imagem e link (`href="#"` com `data-demo`). |
| Newsletter | busca `INSCRIÇÃO` | Título e texto; o e-mail digitado vai na mensagem do WhatsApp. |
| Rodapé | busca `RODAPÉ` | Descrição, redes, links, serviços, contato, NMLS e links legais. |
| Links de exemplo | busca `data-demo` | Blog, privacidade e termos. Substitua por URLs reais e **remova** o `data-demo`. |

---

## 3. WhatsApp

Todos os CTAs são âncoras com `data-wa="mensagem"`; o JavaScript monta o link:

```
https://wa.me/<WHATSAPP>?text=<mensagem codificada>
```

A mensagem é traduzida em cada idioma (inclusive a simulação do financiamento e o resumo do formulário). Para trocar o número, edite **apenas** a linha no `<script>` de cada arquivo:

```js
var WHATSAPP = '19178436850';
```

O formulário de contato e a newsletter **não enviam e-mail**: validam os campos, abrem o WhatsApp com a mensagem pronta e mostram um aviso na tela. Para envio real (CRM, e-mail, planilha), será preciso integrar um serviço (Formspree, Brevo, backend próprio etc.).

---

## 4. Idiomas, datas e moeda

- **Idioma do documento:** `<html lang="pt-BR">`, `en` e `es`.
- **Moeda:** o simulador formata em **USD** conforme o idioma (`$3,658.96` em inglês, `US$ 3.658,96` em português, `3.658,96 US$` em espanhol). A configuração fica em `var LOCALE` no `<script>` (`en-US`, `pt-BR`, `es-ES`).
- **Datas do blog:** escritas manualmente em cada arquivo (ex.: `Dec 2, 2026`, `02 dez 2026`, `02 dic 2026`).
- **Seletor de idioma:** os links EN/PT/ES e o estado ativo vêm no HTML; se você renomear os arquivos, atualize os três links em cada página (barra superior, menu lateral e `hreflang`).

---

## 5. Imagens (`assets/img/`)

Substitua mantendo o mesmo nome de arquivo (mais simples) ou atualize os caminhos no HTML/CSS.

| Arquivo | Uso | Tamanho recomendado |
|---|---|---|
| `hero-bg.jpg` | fundo do topo | 1920×1280 ou maior, horizontal |
| `broker.jpg` | retrato do corretor | 900×1100, vertical |
| `servico-compra / venda / locacao / avaliacao / financiamento / investimento .jpg` | 6 cards de serviço | 800×500 |
| `processo-01 / 02 / 03 / 05 .jpg` | etapas do processo | 900×700 |
| `cta-clientes.jpg` | faixa de pré-aprovação | 1200×700 |
| `depoimentos-bg.jpg` | fundo lateral dos depoimentos | 1200×1200 |
| `avatar-1 / 2 / 3 .jpg` | fotos dos clientes | 200×200 (quadradas) |
| `imovel-1…6.jpg` | cards de casos recentes | 900×600 |
| `blog-3.jpg` | imagem dos posts | 800×500 |
| `subscribe-bg.jpg` | fundo da newsletter | 1600×600 |

As fotos atuais são de banco de imagens (Unsplash), usadas como demonstração. Para uso comercial, troque pelas fotos do corretor/clientes ou por imagens com licença adequada. Otimize (JPG/WebP, até ~300 KB).

> Os nomes `servico-venda.jpg` e `servico-locacao.jpg` são herança do layout original; hoje ilustram “Refinanciamento” e “Primeira compra”. O texto alternativo (`alt`) já está correto em cada idioma.

---

## 6. Cores, fontes e estilo

No início do `<style>` de cada arquivo:

```css
--green:#00c195;      /* verde principal */
--dark:#0d1820;       /* títulos, rodapé, navbar */
--light:#f5f7fb;      /* fundos claros */
--text:#667085;       /* textos corridos */
--font-head:'Montserrat', ...;
--font-body:'Poppins', ...;
```

As fontes vêm do Google Fonts. Para funcionar 100% offline, baixe as fontes e troque o `<link>` por `@font-face` locais.

---

## 7. Funcionalidades já prontas

- Navbar flutuante que fixa ao rolar; menu lateral (offcanvas) com Esc, clique fora, link e navegação por teclado.
- Simulador de financiamento (Tabela Price) com validação, formatação em dólar por idioma e botão que envia a simulação pelo WhatsApp.
- Etapas em acordeão com troca automática da foto e barra de progresso.
- Contadores animados, carrossel de depoimentos (setas, indicadores, autoplay, swipe, teclado) e FAQ em acordeão.
- Filtro de casos (Todos / Compra / Refinanciamento / Investimento).
- Máscara de telefone no padrão dos EUA `(XXX) XXX-XXXX` e validação dos formulários.
- Botões flutuantes de WhatsApp e voltar ao topo, avisos (toast) para links não configurados.
- Layout responsivo (desktop, tablet e celular) e respeito a “reduzir movimento”.
- Ano do rodapé atualizado automaticamente e JSON-LD `FinancialService` por idioma.

---

## 8. Checklist antes de publicar

1. Confirmar `var WHATSAPP` nos três arquivos.
2. Revisar telefone, e-mail, endereço e NMLS em todas as ocorrências (busque pelos textos atuais).
3. Revisar os **casos recentes**: valores, códigos, bairros, metragem e disponibilidade (são exemplos).
4. Trocar depoimentos/avatares se quiser usar apenas avaliações verificadas.
5. Publicar os 3 posts do blog de verdade e remover `data-demo`.
6. Criar as páginas de Política de Privacidade e Termos de Uso e apontar os links do rodapé.
7. Ajustar `<title>`, descrição, Open Graph e JSON-LD; se possível, definir o domínio final e incluir `canonical` + `og:image` absolutos.
8. Testar no celular: menu, simulador, filtros, FAQ e envio pelo WhatsApp nos três idiomas.
