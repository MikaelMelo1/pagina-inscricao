# Página de Inscrição

Página simples de inscrição/registro em HTML/CSS para uso local ou com servidor Apache (XAMPP). Ideal para eventos, newsletters ou protótipos rápidos. O formulário é estático e aponta para uma página de confirmação (`enviado.html`) por padrão.

## Principais recursos
- Formulário responsivo básico (HTML5 + CSS).
- Confirmação em `enviado.html`.
- Estrutura fácil de personalizar e integrar com backend.

## Estrutura do projeto
```
pagina-inscricao/                 # pasta do projeto
├── index.html                    # formulário de inscrição
├── enviado.html                  # página de confirmação
├── css/
│   └── styles.css                # estilos
└── img/                          # imagens (logo, ícones)
```

Observação: no seu ambiente atual o README está em
`C:\xampp\htdocs\pagina-inscrição\pagina-inscricao\README.md`. Ajuste o caminho do navegador conforme a localização real da pasta no `htdocs`.

## Pré-requisitos
- Navegador moderno (Chrome, Edge, Firefox).
- Para testes com backend: XAMPP (Apache) instalado e em execução.

## Como executar

1) Abrir localmente  
- Abra `index.html` no navegador (duplo clique ou "Abrir arquivo").

2) Usando XAMPP / Apache (recomendado para integração com backend)  
- Coloque a pasta do projeto dentro de `C:\xampp\htdocs\` (por exemplo `C:\xampp\htdocs\pagina-inscricao\`).  
- Inicie o Apache no painel do XAMPP.  
- Acesse no navegador: `http://localhost/pagina-inscricao/` (ajuste o caminho se a pasta tiver outro nome/estrutura).

## Integração com backend
- Atualmente o formulário aponta para `enviado.html`. Para enviar dados a um servidor, altere o atributo `action` do `<form>` para o endpoint desejado (ex.: `action="processa_inscricao.php" method="post"`).
- Exemplos de integração: PHP, Node.js, ou APIs REST que recebam JSON/form-data.

## Personalização rápida
- Campos do formulário: editar `index.html`.  
- Estilos: editar `css/styles.css`.  
- Imagens: adicionar em `img/` e referenciar em `index.html`.  
- Mensagem de confirmação: editar `enviado.html`.

## Dicas e solução de problemas
- Erro 404 ao abrir no navegador: verifique se a pasta está em `htdocs` e se o Apache está rodando.  
- CSS não carregando: confirme caminho do arquivo em `<link rel="stylesheet" href="css/styles.css">`.  
- Para testes de envio via JavaScript, abra o console do navegador (F12) para depurar requisições.

Licença: use conforme desejar; adicione um arquivo LICENSE se quiser especificar termos.

Fim.
