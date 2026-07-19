# Case Técnico Martech - DP6

Implementação de coleta de dados para Google Analytics 4, desenvolvida conforme as especificações do Case Técnico Martech da DP6.

## Projeto publicado

A URL do GitHub Pages será adicionada após a publicação.

## Tecnologia utilizada

- Google Analytics 4
- Google tag (`gtag.js`)
- JavaScript
- HTML
- GitHub Pages

## Measurement ID

`G-096NHNN8Q2`

## Eventos implementados

| Página | Interação | Evento |
|---|---|---|
| Todas | Carregamento da página | `page_view` |
| Todas | Clique em Entre em Contato | `click` |
| Todas | Clique em Download PDF | `file_download` |
| Análise | Clique no card Lorem | `click` |
| Análise | Clique no card Ipsum | `click` |
| Análise | Clique no card Dolor | `click` |
| Sobre | Primeira interação com o formulário | `form_start` |
| Sobre | Envio do formulário | `form_submit` |
| Sobre | Exibição do popup de sucesso | `view_form_success` |

## Parâmetros personalizados

### Entre em Contato

- `page_location`
- `element_name`: `entre_em_contato`
- `element_group`: `menu`

### Download PDF

- `page_location`
- `element_name`: `download_pdf`
- `element_group`: `menu`

### Cards da página Análise

- `page_location`
- `element_name`: `lorem`, `ipsum` ou `dolor`
- `element_group`: `ver_mais`

### Formulário

- `page_location`
- `form_id`
- `form_name`
- `form_destination`
- `form_submit_text`, quando aplicável

## Decisões de implementação

- O `page_view` é enviado automaticamente pelo comando `gtag('config')`.
- O `form_start` é enviado somente na primeira alteração de um campo por carregamento da página.
- O `form_submit` é monitorado no elemento `<form>`, permitindo envio pelo botão ou pela tecla Enter.
- O `view_form_success` é enviado somente quando o popup de sucesso fica realmente visível.
- Os cards utilizam delegação de eventos para capturar cliques em qualquer elemento interno.
- Os links para a página inicial utilizam caminhos relativos para preservar a navegação no GitHub Pages.

## Validação

A implementação foi validada manualmente no Chrome DevTools, na aba Network, por meio das requisições `collect?v=2`.

Foram verificados:

- Measurement ID;
- Nome de cada evento;
- `page_location`;
- Parâmetros personalizados;
- Ausência de duplicidades causadas pelo código;
- Funcionamento em todas as páginas.