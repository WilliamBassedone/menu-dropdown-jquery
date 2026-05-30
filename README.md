# Menu Dropdown — jQuery

Menu de navegação com dropdown animado via jQuery. O submenu desliza para baixo ao passar o mouse sobre cada item e fecha ao sair, usando `slideDown` e `slideUp`.

## Tecnologias

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![jQuery](https://img.shields.io/badge/jQuery-0769AD?style=flat&logo=jquery&logoColor=white)

## Como funciona

Cada item do menu tem um `.menu1` (título visível) e um `.menu2` (submenu oculto). O evento `hover` do jQuery aciona `slideDown()` na entrada e `slideUp()` na saída do mouse.

## Estrutura

```
Menu_Dropdown_jQuery/
├── index.html
├── style.css
├── script.js
└── jquery-3.1.0.min.js
```

## Como visualizar

```bash
git clone https://github.com/WilliamBassedone/menu-dropdown-jquery.git
cd menu-dropdown-jquery
```

Abra o `index.html` no navegador. Nenhuma dependência externa necessária.
