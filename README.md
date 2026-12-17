# FL Conecta Digital — site institucional

Site da FL Conecta Digital, onde ofereço criação de sites, landing pages, sistemas web e integrações para pequenas empresas. O objetivo da página é um só: transformar o visitante em uma conversa no WhatsApp, já com as informações de que preciso para fazer um orçamento.

**[Acessar o site](https://flconectadigital.com.br)**

![Tela inicial do site da FL Conecta Digital](docs/preview.jpg)

---

## Como o site converte

Em vez de um formulário que cai no e-mail e fica sem resposta, o visitante preenche um diagnóstico curto (nome, WhatsApp, tipo de negócio, cidade, necessidade e e-mail opcional). O script valida os campos e abre o WhatsApp com uma mensagem já montada. A conversa começa com contexto, sem precisar de back-end.

## Seções

- Benefícios de ter presença online
- Serviços: sites, landing pages, sistemas web, integrações, manutenção e SEO básico
- Processo de trabalho, da conversa inicial à publicação
- Diagnóstico com envio para o WhatsApp
- Perguntas frequentes em acordeão

## Detalhes técnicos

- HTML, CSS e JavaScript puro, sem dependências
- Validação de formulário no cliente (WhatsApp com DDD, formato de e-mail, campos obrigatórios)
- Animações de entrada com `IntersectionObserver`, desligadas para quem ativa `prefers-reduced-motion`
- Menu responsivo para celular
- SEO local: meta tags, Open Graph, dados estruturados Schema.org (`ProfessionalService`), `sitemap.xml` e `robots.txt`
- Publicado em hospedagem compartilhada (cPanel)

## Estrutura

```
├── index.html
├── css/style.css
├── js/script.js        menu, FAQ, animações e formulário
├── assets/images/
├── docs/preview.jpg
├── robots.txt
└── sitemap.xml
```

Para rodar localmente basta abrir o `index.html` no navegador ou usar o Live Server do VS Code.

## Autor

**Fabricio Costa** — [LinkedIn](https://www.linkedin.com/in/fabricio-costa-b71b293a9) · [GitHub](https://github.com/fabriciocostacp-svg)
