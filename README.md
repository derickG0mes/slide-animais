# Slide Animais

Projeto desenvolvido no curso de JavaScript da [Origamid](https://www.origamid.com)
para implementar um slide responsivo e reutilizável de imagens de animais.

## Funcionalidades

- Navegação entre imagens com botões anterior e próximo.
- Controles personalizados com miniaturas.
- Navegação por arrastar e deslizar.
- Atualização do índice ativo da galeria.
- Estrutura JavaScript organizada em módulos.

## Tecnologias

- HTML5
- CSS3
- JavaScript ES Modules

## Estrutura do repositório

| Caminho | Conteúdo |
|---|---|
| `index.html` | Estrutura da galeria |
| `js/script.js` | Inicialização do slide |
| `js/slide.js` | Classe e lógica de navegação |
| `js/debounce.js` | Utilitário para limitar eventos repetidos |
| `css/style.css` | Estilos do slide e da página |
| `img/` | Imagens principais e miniaturas |

## Requisitos

- Navegador moderno
- Servidor local opcional, recomendado para módulos JavaScript

## Como executar

Clone o repositório:

```bash
git clone https://github.com/derickG0mes/slide-animais.git
cd slide-animais
```

Como o projeto usa módulos JavaScript, execute-o por meio de um servidor local.
Com a extensão Live Server do VS Code, abra `index.html` e utilize `Open with
Live Server`. Também é possível usar o Python:

```bash
python -m http.server 5500
```

Acesse `http://localhost:5500`.

## Testes

Este projeto não possui uma suíte automatizada de testes configurada.

## Autor

Desenvolvido por [Derick Gomes](https://github.com/derickG0mes).
