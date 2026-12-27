<div align="center">

<img src="docs/marca/logo.svg" alt="Logo: Landing Page" width="120" />

# Landing Page: apresentação e projetos de estudo

**A página de apresentação de Estevam Souza e uma coleção de projetos de front-end que abrem no navegador.**

Site estático já compilado (Astro): a página inicial, com serviços e contatos, e a pasta `projects/` com componentes, jogos e aplicações pequenas, cada um funcionando sozinho.

🔗 **Produção:** [landingpage-estevam.vercel.app](https://landingpage-estevam.vercel.app)

> 🤝 **Vai continuar o projeto (você ou outro agente/dev)?** Aqui está o resultado compilado, não o código-fonte do Astro: os arquivos de `_astro/` têm nome com hash e não devem ser editados à mão.

<br/>

![Astro](https://img.shields.io/badge/Astro-BC52EE?style=for-the-badge&logo=astro&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

</div>


## Situação em 27/12/2026

- Os dados da página (nome, descrição, imagem) agora são de Estevam Souza. Antes eram do canal Coding in Public, com o Google Analytics dele. O crédito do desenho fica no rodapé.
- Fonte Anek Latin em `fonts/` (licença OFL). A página inicial não carrega nada de fora.
- Nove documentos em `/legal`, página `404.html`, `sitemap.xml`, `robots.txt` e cabeçalhos de segurança em `vercel.json`.
- Os exercícios em `/projects` continuam no ar, fora dos buscadores.

---

## 📑 Sumário

1. [O que é](#-o-que-é)
2. [É um SaaS ou Micro-SaaS?](#-é-um-saas-ou-micro-saas)
3. [Visão geral em números](#-visão-geral-em-números)
4. [Projetos incluídos](#-projetos-incluídos)
5. [Arquitetura](#-arquitetura)
6. [Como rodar localmente](#-como-rodar-localmente)
7. [Estrutura de pastas](#-estrutura-de-pastas)
8. [Perguntas frequentes](#-perguntas-frequentes)
9. [Licença](#-licença)

---

## 🎯 O que é

Landing page de Estevam Souza com apresentação e links, mais uma coleção de projetos de front-end que abrem direto no navegador: componentes, jogos e aplicações pequenas. Site estático gerado em Astro.

---

## 🏷 É um SaaS ou Micro-SaaS?

Site pessoal. Não tem planos, conta nem cobrança.

---

## 📊 Visão geral em números

| Item | Quantidade |
|---|---|
| Arquivos no repositório | 192 |
| Linhas de código | 10.708 |
| Linguagens principais | HTML, JavaScript, CSS |

Contagem de 25/12/2026, sem dependências nem arquivos gerados pela instalação.

---

## 🧩 Projetos incluídos

| Tipo | Pastas em `projects/` |
|---|---|
| Componentes | `accessible-tab-component`, `accordion-component`, `card-component-react-ts`, `image-slider`, `popup-image-slider`, `responsive-navigation`, `review-card-uuid`, `review-slider` |
| Aplicações | `audio-player`, `coffee-recipes`, `notes-app`, `one-thing-react-app`, `password-generator`, `react-router-budget-app`, `react-todo-app-with-local-storage`, `tic-tac-toe`, `analogue-world-clocks` |
| Páginas | `blog-post-layout`, `blog-post-filter`, `desgn-landing-page`, `homesmart-landing-page`, `parallax-landing-page`, `google-calendar-event-page` |
| Temas e conteúdo | `custom-site-theming`, `light-dark`, `astro-blog-tutorial`, `astro-search-fusejs`, `notion-cms` |

---

## 🧠 Arquitetura

```text
index.html          página inicial
   ├── _astro/      CSS e JavaScript compilados
   ├── js/          dados dos projetos
   ├── images/      figuras
   └── projects/    cada pasta é um site independente
```

Não há servidor, banco nem variável de ambiente.

---

## 💻 Como rodar localmente

```bash
npx serve .        # ou: python3 -m http.server
```

Abrir o arquivo direto pode quebrar os caminhos que começam com `/`.

---

## 📁 Estrutura de pastas

```text
index.html         página inicial
_astro/            arquivos compilados
js/projectInfo.js  lista dos projetos
images/            figuras e foto
projects/          os projetos de estudo
```

---

## ❓ Perguntas frequentes

**Os projetos são todos originais?**
Vários são exercícios de cursos e tutoriais; confira a origem antes de reutilizar.

---

## 📄 Licença

Sem arquivo de licença neste repositório: até que uma seja incluída, valem os direitos do autor. Fale com [Estevam Souza](https://www.estevamsouza.com.br/contact) antes de reutilizar.

---

<div align="center">

Feito por [Estevam Souza](https://www.estevamsouza.com.br)

</div>
