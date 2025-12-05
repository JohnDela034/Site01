# Checklist — Aula Prática: robots.txt + SEO básico

## 1) robots.txt (obrigatório)
- [x] Arquivo acessível em https://SEUDOMINIO/robots.txt
- [x] User-agent: *
- [x] Disallow: /admin/
- [x] Disallow: /tmp/
- [x] Não bloquear /assets/css/ e /assets/js/ (Allow explícito adicionado para /css/ e /images/)
- [x] Disallow: /*?sessionid=
- [x] Sitemap: https://SEUDOMINIO/sitemap.xml referenciado
- [x] Testado no navegador (conteúdo confere)

### Conteúdo do robots.txt:
```txt
User-agent: *
Disallow: /admin/
Disallow: /tmp/
Disallow: /*?sessionid=
Allow: /css/
Allow: /images/

Sitemap: https://www.seusite.com.br/sitemap.xml
```

## 2) Metas on-page essenciais (3 páginas-chave)
- [x] Página 1 (index.html): Title único e Meta Description claros
- [x] Página 1: 1 H1 coerente
- [x] Página 2 (ficcao.html): Title e Meta Description únicos
- [x] Página 2: 1 H1 coerente
- [x] Página 3 (historia.html): Title e Meta Description únicos
- [x] Página 3: 1 H1 coerente
- [x] Alt text nas 3 imagens mais importantes do site

### Exemplo de Código (index.html):
```html
<title>Catálogo de Livros: Encontre Ficção, História e Mais | Uniube</title>
<meta name="description" content="Explore o melhor catálogo de livros da Uniube. Encontre obras de ficção, não-ficção, história e muito mais. Descubra sua próxima leitura hoje mesmo!">
...
<h1>Catálogo de Livros</h1>
...
<img src="images/logoUniube.png" alt="Logo Uniube - Universidade de Uberaba" class="logo">
<img src="images/background.jpg" alt="Estante repleta de livros diversos em uma biblioteca" width="200px" loading="lazy">
```

### Exemplo de Código (ficcao.html):
```html
<title>Livros de Ficção: Clássicos e Modernos para sua Leitura | Uniube</title>
<meta name="description" content="Mergulhe em mundos imaginários com nossa seleção de livros de ficção. De Dom Casmurro a 1984, encontre os clássicos que marcaram gerações.">
...
<h1>Catálogo de Livros - Ficção</h1>
...
<img src="images/ficção.jpg" alt="Capa ilustrativa de livro de ficção com design abstrato" width="200px" loading="lazy">
```

### Exemplo de Código (historia.html):
```html
<title>Livros de História: Biografias e Grandes Eventos Mundiais | Uniube</title>
<meta name="description" content="Viaje no tempo com nossa coleção de livros de história. Descubra o Império Romano, a Segunda Guerra Mundial e biografias de grandes personalidades.">
...
<h1>História - Catálogo de Livros</h1>
```

## 3) Sitemap XML
- [x] https://SEUDOMINIO/sitemap.xml acessível
- [x] Inclui apenas URLs públicas
- [x] Páginas relevantes incluídas

### Conteúdo do sitemap.xml:
(Ver arquivo sitemap.xml na raiz do projeto)

## 4) Links internos (UX + SEO)
- [x] Menu e rodapé levam a páginas-chave
- [x] 2 links internos contextuais em pelo menos 1 página de conteúdo (index.html)
- [x] Verificar links quebrados (Links do menu conferidos com arquivos existentes)

### Links Contextuais na Home:
```html
<p><a href="ficcao.html">Veja os livros de Ficção</a></p>
<p><a href="nao-ficcao.html">Explore livros de Não-Ficção</a></p>
```

## 5) Técnica mínima
- [ ] HTTPS ativo (Depende da hospedagem)
- [x] Meta viewport presente
- [x] Imagens otimizadas e loading="lazy" (Adicionado em imagens abaixo da dobra)
- [x] Não bloquear CSS/JS essenciais

## 6) Local (opcional)
- [ ] NAP (Não aplicável/Não informado)
- [ ] Link para Google Business Profile (Não informado)

## 7) Entrega
- [x] Link público do site: (Inserir link aqui se houver)
- [x] Conteúdo do robots.txt
- [x] Conteúdo do sitemap.xml
- [x] Print de 3 Titles + Descriptions (Códigos acima)
- [x] Print da Home com 2 links internos e 1 imagem com alt (Códigos acima)
- [x] Arquivo CHECKLIST.md
