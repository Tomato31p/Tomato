# Tomatinho (Tomato)

Landing page responsiva do **Tomato**, um projeto fictício de gerenciamento de projetos focado em organização, colaboração e produtividade. O objetivo deste repositório é apresentar uma interface moderna, com animações leves e navegação fluida, simulando o marketing site de um SaaS.

## Páginas
- `index.html`: landing page (hero, funcionalidades, preços, FAQ e métricas)
- `login.html`: tela de login (UI)

## Funcionalidades (UI)
- Navbar com efeito ao rolar a página
- Menu mobile (hamburger) com controle de acessibilidade (ARIA)
- Smooth scroll para âncoras
- Animações on-scroll com IntersectionObserver
- Contadores animados na seção de métricas
- FAQ estilo acordeão

## Tecnologias
- HTML5
- CSS3
- JavaScript (Vanilla)
- Bootstrap 5 (CDN)
- Bootstrap Icons (CDN)

## Estrutura do projeto
```text
Tomatinho/
├─ index.html
├─ login.html
├─ assets/
│  ├─ css/
│  │  ├─ index.css
│  │  └─ login.css
│  ├─ js/
│  │  ├─ index.js
│  │  └─ login.js
│  └─ img/
│     └─ (imagens e ícones do projeto)
```

## Como rodar
- Opção 1: abra o `index.html` diretamente no navegador
- Opção 2: use uma extensão de servidor local (ex.: “Live Server” no VS Code) e abra `index.html`

## Personalização rápida
- Textos e seções: edite `index.html`
- Estilos/tema: `assets/css/index.css`
- Interações/animações: `assets/js/index.js`
- Tela de login: `login.html`, `assets/css/login.css`, `assets/js/login.js`

## Observações
Este projeto é apenas front-end estático (sem back-end e sem autenticação real).
