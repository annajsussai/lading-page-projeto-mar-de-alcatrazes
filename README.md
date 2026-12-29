<div align="center">
  <img src="./images/logo-mar-de-alcatrazes.png" width="120" alt="Logo Mar de Alcatrazes">
  &nbsp;&nbsp;&nbsp;
  <img src="./images/logo-labecmar.png" width="150" alt="Logo LABECMar">
  <h1> Landing Page Mar de Alcatrazes</h1>
  <p><strong>Cinco anos de pesquisa e conservação marinha no Arquipélago dos Alcatrazes</strong></p>
</div>

<div align="center">
  <img src="https://img.shields.io/badge/status-ativo-brightgreen" alt="Status">
  <img src="https://img.shields.io/badge/HTML5-E34F26" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E" alt="JavaScript">
  <img src="https://img.shields.io/badge/Ano-2026-006400" alt="Ano 2026">
</div>

<div align="center">
  <p><a href="https://labecmar.com"><strong>🔗 Acesse o projeto</strong></a></p>
  <p><a href="https://github.com/annajsussai/prototipo-projeto-alcatrazes">💻 Repositório</a></p>
</div>

Site institucional do projeto **Mar de Alcatrazes**, do **Laboratório de Ecologia e Conservação Marinha (LABECMar/UNIFESP)**, com cinco anos (2021–2025) de monitoramento de invertebrados, peixes e fatores abióticos no Arquipélago dos Alcatrazes, litoral norte de São Paulo.

Site de página única, em HTML, CSS e JavaScript puro, que apresenta a pesquisa e reúne os principais produtos do projeto: a reportagem-síntese, o documentário e o livro. O público-alvo são estudantes, educadores e apoiadores da conservação dos oceanos.

<div align="center">
  <img src="./preview/demo.gif" alt="Demonstração da navegação pelo site Mar de Alcatrazes" width="100%">
</div>

<p align="center"><em>Navegação pelo site: apresentação do projeto, frentes de pesquisa, história, reportagem, documentário e livro.</em></p>

## 📌 Seções do Site

<div align="center">
  <table>
    <thead>
      <tr><th width="30%">Seção</th><th width="70%">Conteúdo</th></tr>
    </thead>
    <tbody>
      <tr><td><strong>Sobre o projeto</strong></td><td>Apresentação da pesquisa e do selo Blue Park / Hope Spot.</td></tr>
      <tr><td><strong>Arquipélago</strong></td><td>Alcatrazes, o "Lugar de Aves", e sua biodiversidade.</td></tr>
      <tr><td><strong>Frentes de pesquisa</strong></td><td>Fatores abióticos, peixes, comunidades bentônicas e espécies exóticas.</td></tr>
      <tr><td><strong>Métodos</strong></td><td>BRUV, telemetria acústica, censos visuais, satélite e sensores.</td></tr>
      <tr><td><strong>História</strong></td><td>Da mira dos canhões à proteção integral.</td></tr>
      <tr><td><strong>Reportagem, Filme e Livro</strong></td><td>Os produtos do projeto.</td></tr>
    </tbody>
  </table>
</div>

## 📃 Funcionalidades Principais

<div align="center">
  <table>
    <thead>
      <tr><th width="30%">Funcionalidade</th><th width="70%">Descrição</th></tr>
    </thead>
    <tbody>
      <tr><td><strong>Leitor de livro com virada de página</strong></td><td>O PDF é renderizado no navegador, com animação de página, setas do teclado, gesto de deslizar no celular e modo tela cheia.</td></tr>
      <tr><td><strong>Visualizador de reserva</strong></td><td>Se o leitor falhar, o PDF é exibido por um visualizador alternativo.</td></tr>
      <tr><td><strong>Documentário sob demanda</strong></td><td>O vídeo só carrega quando o visitante clica em "Assistir ao documentário".</td></tr>
      <tr><td><strong>Reportagem-síntese</strong></td><td>Visualização incorporada, com opções de abrir em tela cheia e baixar o PDF.</td></tr>
      <tr><td><strong>Animações de texto</strong></td><td>Entrada em sequência no topo e aparecimento gradual ao rolar a página.</td></tr>
      <tr><td><strong>Tema claro e escuro</strong></td><td>Acompanha a preferência do sistema do visitante.</td></tr>
      <tr><td><strong>Menu responsivo</strong></td><td>Menu hambúrguer no celular, que fecha com a tecla Esc.</td></tr>
    </tbody>
  </table>
</div>

## 🛠️ Tecnologias Utilizadas

<div align="center">
  <table>
    <thead>
      <tr><th width="30%">Categoria</th><th width="70%">Tecnologias</th></tr>
    </thead>
    <tbody>
      <tr><td><strong>Frontend</strong></td><td><code>HTML5</code> (estrutura semântica), <code>CSS3</code> (layout responsivo, variáveis CSS e tema claro/escuro), <code>JavaScript Vanilla</code> (menu, animações e carregamento do filme e do livro)</td></tr>
      <tr><td><strong>Leitor do livro</strong></td><td><code>PDF.js</code> 3.11.174 (renderização do PDF no navegador)</td></tr>
      <tr><td><strong>Virada de página</strong></td><td><code>StPageFlip</code> (page-flip 2.0.7)</td></tr>
      <tr><td><strong>Tipografia</strong></td><td><code>Google Fonts</code> (Fraunces e Inter)</td></tr>
    </tbody>
  </table>
</div>

## 🎨 Design e UX/UI

### Identidade Visual
- Paleta em azul-marinho e azul-petróleo, com laranja queimado como cor de destaque
- Títulos em **Fraunces** (serifada) e textos em **Inter**
- Fotografias de campo como elemento central, com créditos ao fotógrafo

### Layout & Responsividade
- Página única com navegação por âncoras entre as seções
- Layout em colunas que se reorganiza para telas pequenas
- Leitor do livro adaptado ao formato paisagem da publicação

### Interações
- Barra de rolagem personalizada, com trilho branco e rolagem na cor do projeto
- Animações suaves de entrada, sem desfoque nem movimentos bruscos
- Leitor do livro com virada de página, setas do teclado e gesto de deslizar

### Acessibilidade
- Link "Pular para o conteúdo" no início da página
- Respeita a preferência "reduzir movimento" do sistema
- Rótulos ARIA, textos para leitores de tela e foco visível
- Conteúdo legível sem JavaScript e na impressão

---

<p align="center"><em>Site desenvolvido para o projeto Mar de Alcatrazes, do LABECMar/UNIFESP (Santos, SP, 2026), que reúne cinco anos de pesquisa e conservação marinha no Arquipélago dos Alcatrazes.</em></p>
