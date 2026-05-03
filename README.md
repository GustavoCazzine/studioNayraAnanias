# Studio Nayra Ananias

Site institucional da especialista em cílios e sobrancelhas **Nayra Ananias**, localizada em Piracicaba – SP.

🔗 **[studionayraananias.com.br](https://studionayraananias.com.br)**

---

## Sobre o Projeto

Landing page de alta performance desenvolvida com HTML, CSS e JavaScript puros — sem frameworks, sem dependências de build. Pensada para velocidade máxima de carregamento e conversão via WhatsApp.

### Seções

| Seção | Descrição |
|---|---|
| Hero | Apresentação com CTA de agendamento |
| Catálogo | Serviços de cílios e sobrancelhas com carrossel |
| Combos | Pacotes promocionais em destaque |
| Cursos | Formações profissionais expansíveis |
| Propósito | Valores do studio com contador de estatísticas |
| Depoimentos | Carrossel infinito de avaliações de clientes |
| Agendamento | CTA final com detalhes de atendimento |
| Localização | Mapa lazy-loaded com botões Google Maps e Waze |

---

## Stack

- **HTML5** — semântico, acessível, SEO-ready
- **CSS3** — custom properties, clamp(), grid, flexbox, animações
- **JavaScript** — vanilla, sem dependências
- **Imagens** — formato AVIF com variantes mobile (`_mobile.avif`)
- **Fontes** — self-hosted (woff2), sem Google Fonts
- **Ícones** — Font Awesome 6.5 via CDN com lazy load
- **Analytics** — Google Analytics 4 + Facebook Pixel
- **SEO** — Schema.org (BeautySalon, FAQ), Open Graph, sitemap, robots.txt

---

## Estrutura

```
├── index.html
├── robots.txt
├── sitemap.xml
├── googlecc6bca20bb4777c6.html   # Google Search Console
├── assets/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── funcoes.js
│   ├── fonts/
│   │   ├── PlayfairDisplay/      # Títulos (woff2 + woff)
│   │   ├── Open_Sans/            # Corpo (woff2 + woff)
│   │   └── Julius_Sans_One/      # Display (ttf)
│   └── img/
│       ├── servicos/             # Cílios e sobrancelhas
│       ├── combos/               # Pacotes promocionais
│       ├── cursos/               # Formações
│       ├── feedbacks/            # Fotos de clientes
│       ├── favicon/              # Ícones do site
│       └── Icones/               # UI icons
```

---

## Performance

- Imagens AVIF + `srcset` responsivo para mobile/desktop
- `loading="lazy"` em todas as imagens abaixo do fold
- `fetchpriority="high"` na imagem principal (LCP)
- Fontes com `font-display: swap`
- Mapa do Google carregado via `IntersectionObserver`
- Scroll handler com `requestAnimationFrame` (sem jank)
- Animações respeitam `prefers-reduced-motion`

---

## SEO

- Schema.org: `BeautySalon`, `LocalBusiness`, `FAQPage`, `AggregateRating`
- Canonical URL, Open Graph, Twitter Card
- `sitemap.xml` com declarações de imagens
- `robots.txt` configurado

---

## Deploy

Site estático — funciona em qualquer hospedagem:

```bash
# Netlify / Vercel
# Basta apontar para a pasta raiz do projeto

# GitHub Pages
# Ativar em Settings > Pages > Branch: main
```

---

## Licença

Este projeto está sob a licença especificada no arquivo [LICENSE](LICENSE).  
As fontes incluídas estão sob licença [OFL (Open Font License)](assets/fonts/PlayfairDisplay/).
