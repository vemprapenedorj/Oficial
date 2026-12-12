# 04 — Otimização On-Page e Arquitetura SEO: Vem pra Penedo

> **Projeto:** Portal Vem pra Penedo (`vemprapenedo.com.br`)  
> **Data:** Novembro de 2026  
> **Objetivo:** Maximizar posições orgânicas em motores de busca (Google, Bing) e IAs

---

## 1. Mapeamento de Palavras-Chave e Meta Tags por Página

| Página (Rota) | Palavra-Chave Foco | Meta Title (Otimizado) | Meta Description (150-160 caracteres) | H1 Principal |
|---|---|---|---|---|
| `/` (Home) | `penedo rj turismo` | Vem Pra Penedo \| Guia Oficial de Turismo e Viagem de Penedo RJ | Descubra o melhor de Penedo RJ. Encontre pousadas charmosas, restaurantes típicos, eventos e passeios no guia turístico mais completo da serra. | Viva a Magia da Colônia Finlandesa em Penedo |
| `/o-que-fazer/` | `o que fazer em penedo` | O Que Fazer em Penedo RJ \| Atrações e Passeios Turísticos | Roteiro completo com o que fazer em Penedo: cachoeiras cristalinas, trilhas, passeios de quadriciclo, Pequena Finlândia e Casa do Papai Noel. | O Que Fazer em Penedo: Atrações e Ecoturismo |
| `/onde-ficar/` | `pousadas em penedo rj` | Onde Ficar em Penedo RJ \| Pousadas, Chalés e Hotéis de Charme | Guia completo de onde se hospedar em Penedo RJ. Chalés românticos com lareira, banheira de hidromassagem e pousadas familiares no centro e no alto. | Onde Ficar em Penedo: Pousadas e Chalés |
| `/gastronomia/` | `restaurantes em penedo` | Gastronomia em Penedo RJ \| Restaurantes, Fondue e Chocolates | Onde comer bem em Penedo RJ. Guia com os melhores restaurantes de truta, rodízio de fondue, parrilla, pizzarias e fábricas de chocolate artesanal. | Gastronomia em Penedo: Sabores da Serra |
| `/compras/` | `compras em penedo` | Compras em Penedo RJ \| Lojas, Artesanato e Pequena Finlândia | Descubra as melhores lojas de Penedo RJ: chocolates finos, velas artesanais, roupas de frio, artesanato escandinavo e lembranças de viagem. | Compras e Artesanato em Penedo |
| `/eventos/` | `eventos em penedo rj` | Eventos em Penedo 2026/2027 \| Agenda Cultural e Calendário Oficial | Acompanhe a agenda oficial de eventos em Penedo RJ: Temporada do Natal Luz, Baile Finlandês, festivais gastronômicos e atrações culturais. | Calendário Oficial de Eventos em Penedo |
| `/blog/` | `dicas de viagem penedo` | Blog de Penedo RJ \| Roteiros, Dicas e Guias Práticos | Dicas exclusivas de viagem, roteiros de fim de semana, novidades locais e recomendações para aproveitar Penedo e a Serra da Mantiqueira ao máximo. | Blog Vem pra Penedo: Dicas e Roteiros |
| `/blog/artigo/natal-luz-penedo/` | `natal luz em penedo 2026` | Natal Luz em Penedo 2026/2027: O Guia Completo da Magia | Tudo sobre o Natal Luz em Penedo 2026/2027: datas de 28/11 ao Carnaval, túnel de luz gigante, Casa do Papai Noel, horários e dicas de hospedagem. | Natal Luz em Penedo 2026/2027: O Guia Completo |
| `/blog/artigo/cachoeiras-penedo/` | `cachoeiras em penedo rj` | Cachoeiras em Penedo RJ: Guia Completo das Melhores para Visitar | Guia completo das cachoeiras em Penedo RJ: Cachoeira de Deus, Três Cachoeiras, Poço das Esmeraldas e Poço do Céu com fotos e dicas de acesso. | Cachoeiras em Penedo RJ: As Melhores para Visitar |
| `/blog/artigo/melhores-pizzarias-de-penedo/` | `melhores pizzarias de penedo` | As Melhores Pizzarias de Penedo RJ \| Massas e Forno a Lenha | Conheça as melhores pizzarias em Penedo RJ para saborear massas artesanais, fornos a lenha, opções gourmet e ambientes aconchegantes em família. | As Melhores Pizzarias de Penedo RJ |

---

## 2. Schema Markup (Dados Estruturados JSON-LD)

O portal já utiliza JSON-LD nativo pré-renderizado. Seguem os padrões canônicos reforçados:

### A. LocalBusiness / TouristInformationCenter (Na Home)
```json
{
  "@context": "https://schema.org",
  "@type": "TouristInformationCenter",
  "name": "Vem Pra Penedo",
  "url": "https://vemprapenedo.com.br",
  "logo": "https://vemprapenedo.com.br/assets/imagens/logo-google.png",
  "image": "https://vemprapenedo.com.br/assets/imagens/logo-google.png",
  "description": "Guia turístico oficial de Penedo RJ com informações de pousadas, restaurantes, passeios e eventos.",
  "address": {
    "@type": "PostalAddress",
    "addressLocality": "Penedo",
    "addressRegion": "RJ",
    "addressCountry": "BR"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": "-22.4419",
    "longitude": "-44.5269"
  },
  "sameAs": [
    "https://www.instagram.com/vemprapenedo",
    "https://www.facebook.com/vemprapenedo"
  ]
}
```

### B. FAQPage Schema (Nas Categorias)
Garante a aparição de *Rich Snippets* (perguntas sanfonadas) nos resultados de busca do Google e citação em motores de IA generativa.

---

## 3. Checklist Técnico de Otimização

* [x] **SSG (Static Site Generation):** Páginas pré-renderizadas em HTML puro via Puppeteer (sem tela branca para robôs de busca).
* [x] **Canonical com barra final (`/`):** Padrão rigoroso implementado em todas as rotas ([site-routes.js](file:///f:/Github/Oficial/scripts/site-routes.js)).
* [x] **Sitemap.xml dinâmico:** Gerado automaticamente a cada build contendo todas as URLs públicas válidas.
* [x] **Robots.txt otimizado:** Liberando rastreamento de páginas e apontando diretamente para o sitemap público.
* [x] **Compressão Gzip e Brotli:** Ativos no servidor via regras do `.htaccess`.
* [x] **Imagens em Formato WebP:** Carregamento ultra-rápido com lazy-loading nas imagens abaixo da dobra.
* [x] **Open Graph & Twitter Cards:** Configurados para pré-visualização perfeita com imagem e resumo no WhatsApp e redes sociais.
