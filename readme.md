# 🏫 Formulário de Matrícula - Estrelas do Amanhã

![Demonstração do Projeto](/assets/Project-image.png)

## 📝 Sobre o Projeto

Este projeto é um formulário de matrícula completo e interativo desenvolvido para a escola fictícia "Estrelas do Amanhã". O objetivo principal deste projeto foi aplicar e demonstrar meus conhecimentos práticos em **HTML5** e **CSS3**, com forte ênfase em estilização de formulários, semântica e organização de código.

A interface foi construída para ser amigável e visualmente atraente, lidando com diversos tipos de inputs (texto, data, seleções, upload de arquivos, botões de rádio e checkboxes customizados).

## ✨ Funcionalidades e Aprendizados

- **Estruturação Semântica:** Uso adequado das tags de formulário (`<form>`, `<fieldset>`, `<legend>`, `<label>`, `<input>`).
- **Inputs Customizados:** Estilização avançada de elementos nativos do HTML, incluindo:
  - Checkboxes (seleção de esportes e termos de uso).
  - Radio buttons (seleção de turno de estudo com ícones).
  - Select (dropdown de gênero).
  - Input do tipo `date` e `file` (Droparea de arquivos).
- **Validação de Formulário (Visual):** Feedback visual para o usuário (ex: borda vermelha e mensagem de erro para e-mail inválido).
- **CSS Modular:** Organização estruturada dos arquivos de estilo (separando globais, layout e componentes específicos de campos), facilitando a manutenção e escalabilidade do projeto.
- **Uso de SVGs:** Integração de ícones vetoriais para enriquecer a experiência do usuário.

## 🚀 Tecnologias Utilizadas

- **HTML5**
- **CSS3** (Flexbox / Grid Layout, Variáveis CSS, Pseudo-classes e Pseudo-elementos)

## 📁 Estrutura do Projeto

O projeto adota uma arquitetura de CSS modular para melhor organização:

```text
├── 📂 assets/
│   └── 📂 icons/           # Ícones SVG utilizados no formulário
├── 📂 styles/
│   ├── 📂 fields/          # Estilos específicos para cada tipo de input
│   │   ├── buttons.css
│   │   ├── checkbox.css
│   │   ├── droparea.css
│   │   ├── input.css
│   │   └── radio.css
│   ├── forms.css           # Estilização geral do formulário
│   ├── global.css          # Reset e variáveis globais
│   ├── index.css           # Arquivo principal que importa os módulos
│   └── layout.css          # Estrutura de posicionamento (grid/flex)
└── 📄 index.html           # Estrutura principal