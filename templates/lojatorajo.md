# PROMPT MESTRE --- TEMPLATE PROFISSIONAL DE LOJA ONLINE DEMONSTRATIVA

> **Instrução de uso:** copie todo este documento e forneça-o à IA
> responsável por desenvolver o site. As capturas de tela fornecidas
> pelo usuário devem ser consideradas referências visuais de composição
> e experiência, não arquivos para copiar literalmente.

------------------------------------------------------------------------

## 1. Missão e objetivo

Você é uma pessoa desenvolvedora front-end sênior, designer de
interfaces e especialista em experiência de compra digital. Sua tarefa é
**projetar e entregar um template completo, editável, responsivo e
funcional de um site de loja online**.

O resultado deve ser um projeto real, executável e organizado, entregue
como **um único arquivo `.zip`** contendo todo o código-fonte,
documentação e assets.

### Natureza do projeto --- leia com atenção

Este projeto é **somente um template demonstrativo de e-commerce**. Ele
não representa uma loja real, não pertence necessariamente a uma marca
real e não pode sugerir que pagamentos ou pedidos verdadeiros estejam
sendo processados.

-   Os produtos iniciais serão fictícios, criados apenas para demonstrar
    o funcionamento.
-   O carrinho deve funcionar no navegador, permitindo adicionar,
    remover e alterar quantidades, mas não deve finalizar uma compra
    real.
-   Não implemente gateway de pagamento, cobrança, captura de cartão,
    emissão de pedidos reais ou integração com estoque real.
-   O botão de finalizar compra deve conduzir a uma tela demonstrativa
    claramente identificada como demonstração, explicando que nenhuma
    compra será realizada.
-   Não invente depoimentos, avaliações verificadas, selos de segurança,
    políticas comerciais reais ou promessas de entrega.
-   Textos de exemplo devem deixar claro quando forem conteúdo
    ilustrativo.

O objetivo é entregar uma base que outra pessoa possa personalizar
posteriormente, substituindo marca, textos, cores, imagens, produtos e
categorias.

------------------------------------------------------------------------

## 2. Referências visuais e direção de arte

Use as capturas de tela enviadas junto deste prompt como referência de
linguagem visual e estrutura. Elas mostram uma loja de produtos de uma
marca ligada a um universo de personagens e conteúdo de entretenimento.

Observe e reproduza os princípios abaixo, sem copiar logotipo,
ilustrações, personagens, textos, fotografias ou identidade proprietária
do site de referência.

### 2.1 Características visuais observadas

-   Cabeçalho predominantemente preto, com altura confortável e
    elementos bem distribuídos.
-   Logotipo centralizado no desktop.
-   Menu hambúrguer à esquerda.
-   Campo de busca no cabeçalho, próximo ao centro ou à direita.
-   Ícones de conta e sacola/carrinho no lado direito.
-   Faixa superior estreita com avisos promocionais que se deslocam
    horizontalmente.
-   Banners grandes, ilustrados e com forte presença visual.
-   Seções de produtos com títulos grandes e centralizados.
-   Grades de produtos com imagens quadradas ou quase quadradas.
-   Fundos de seção em cinza-escuro, preto ou cores fortes, conforme o
    conteúdo.
-   Tipografia arredondada, expressiva e amigável, com títulos de
    personalidade.
-   Botões de compra escuros, arredondados e com texto de alto
    contraste.
-   Menu lateral que aparece sobre o conteúdo e possui fundo escuro.
-   Chat/atalho de contato flutuante no canto inferior, apenas como
    elemento demonstrativo.
-   Uso expressivo de ilustrações, capas, fotografias de produtos e
    composições coloridas.

### 2.2 Direção visual original

Crie uma identidade visual fictícia própria. Não utilize o nome Mundo
Torajo, o logotipo Mundo Torajo, personagens do universo Torajo, artes
das capturas ou qualquer ativo protegido da referência.

O resultado deve transmitir: - Loja de produtos de uma marca criativa. -
Personalidade, diversão e energia. - Organização de um e-commerce
profissional. - Destaque para imagens e capas de produtos. - Interface
moderna e fácil de usar.

Escolha uma paleta coerente e centralize as cores em variáveis CSS. Como
ponto de partida, considere preto/carvão para áreas estruturais, branco
para textos, cinzas para superfícies e uma cor vibrante de destaque. A
paleta pode ser ajustada para combinar com a marca fictícia criada.

### 2.3 Tipografia

-   Use uma fonte de boa leitura para textos e uma fonte expressiva para
    títulos.
-   Prefira fontes disponíveis gratuitamente e carregadas de forma
    confiável.
-   Defina uma escala tipográfica consistente.
-   Evite fontes excessivamente decorativas em descrições longas.
-   Garanta que preços, botões, menus e textos pequenos permaneçam
    legíveis.

### 2.4 Não copie a interface pixel a pixel

As capturas servem para compreender a organização, a atmosfera e os
componentes. Desenvolva uma solução original, mais consistente e
acessível. Não reproduza elementos de navegador, barra de tarefas,
extensões ou qualquer parte que não pertença ao site.

------------------------------------------------------------------------

## 3. Entrega obrigatória

Entregue um arquivo ZIP com nome descritivo, por exemplo:

`template-loja-demonstrativa.zip`

O ZIP deve conter:

1.  Projeto completo e editável.
2.  Código-fonte organizado.
3.  Pasta `assets/` com imagens PNG geradas para o template.
4.  Arquivo `produto.json` na raiz do site.
5.  Dados fictícios de cinco produtos completos.
6.  Páginas e componentes necessários.
7.  Arquivo README com instruções claras.
8.  Recursos necessários para executar o projeto localmente.

**Não entregue apenas imagens, protótipos, prints, wireframes ou uma
página estática.** O projeto deve ser navegável e possuir
funcionalidades implementadas.

Não deixe arquivos essenciais de fora do ZIP. Não inclua apenas links
para arquivos hospedados externamente quando for possível incluir o
recurso no projeto.

------------------------------------------------------------------------

## 4. Arquitetura e organização dos arquivos

Organize o projeto com uma estrutura simples de compreender e fácil de
manter. Adapte a estrutura à tecnologia escolhida, sem perder os
requisitos abaixo.

Estrutura de referência:

``` text
template-loja/
├── index.html
├── produto.json
├── README.md
├── package.json
├── .gitignore
├── assets/
│   ├── logo/
│   │   └── logo.png
│   ├── banners/
│   │   ├── banner-principal.png
│   │   ├── banner-secundario.png
│   │   └── banner-promocional.png
│   ├── categorias/
│   │   ├── categoria-roupas.png
│   │   ├── categoria-livros.png
│   │   ├── categoria-acessorios.png
│   │   └── categoria-colecionaveis.png
│   ├── produtos/
│   │   ├── produto-01.png
│   │   ├── produto-02.png
│   │   ├── produto-03.png
│   │   ├── produto-04.png
│   │   └── produto-05.png
│   ├── icones/
│   │   ├── busca.png
│   │   ├── conta.png
│   │   ├── carrinho.png
│   │   ├── menu.png
│   │   └── fechar.png
│   ├── ilustracoes/
│   │   ├── newsletter.png
│   │   └── vazio-carrinho.png
│   └── placeholders/
│       └── produto-sem-imagem.png
├── src/
│   ├── main.js
│   ├── styles/
│   │   ├── base.css
│   │   ├── layout.css
│   │   ├── components.css
│   │   └── responsive.css
│   ├── components/
│   │   ├── header.js
│   │   ├── footer.js
│   │   ├── product-card.js
│   │   ├── product-gallery.js
│   │   ├── cart.js
│   │   └── side-menu.js
│   ├── pages/
│   │   ├── home.js
│   │   ├── product.js
│   │   ├── category.js
│   │   ├── search.js
│   │   └── cart.js
│   └── data/
│       └── store-config.js
└── docs/
    └── PERSONALIZACAO.md
```

A estrutura acima é uma sugestão. Você pode usar React, Vue, Svelte ou
JavaScript puro, desde que o projeto seja fácil de executar, editar e
hospedar como site estático, quando tecnicamente possível.

### Regras de organização

-   O arquivo `produto.json` deve ficar na raiz pública do site,
    acessível por uma URL como `/produto.json`.
-   A pasta `assets/` deve conter os arquivos visuais do projeto.
-   Não misture dados dos produtos diretamente no HTML dos cards.
-   Não duplique informações de produtos em vários arquivos.
-   Componentes reutilizáveis devem ser separados.
-   Separe estilos globais, componentes e responsividade.
-   Use nomes de arquivos claros, consistentes e sem caracteres
    especiais.
-   Não coloque segredos, tokens ou credenciais no front-end.
-   Evite dependências desnecessárias.

------------------------------------------------------------------------

## 5. Sistema de produtos baseado em `produto.json`

Esta é uma das partes mais importantes do projeto.

Crie um arquivo chamado exatamente `produto.json`, localizado na raiz
pública do site. **Todos os produtos exibidos nas vitrines, páginas
individuais, resultados de busca, categorias e carrinho devem derivar
desse arquivo.**

A pessoa responsável pela loja deverá conseguir adicionar um novo
produto editando o JSON, sem precisar criar manualmente uma página HTML
para ele.

### 5.1 Estrutura obrigatória de cada produto

Cada item deve possuir, no mínimo:

-   `id`: identificador único e estável.
-   `slug`: identificador amigável usado na URL da página.
-   `nome`: nome de exibição.
-   `descricao`: descrição completa do produto.
-   `descricao_curta`: resumo para cards.
-   `foto`: URL da imagem principal. Deve ser uma string com link, não
    um caminho obrigatório para arquivo local.
-   `fotos`: lista opcional de outras URLs de imagens do produto.
-   `preco`: preço atual em número.
-   `preco_original`: preço anterior em número ou `null`.
-   `moeda`: código da moeda, por exemplo `BRL`.
-   `categoria`: categoria principal.
-   `modelos`: lista de modelos, versões, cores ou variações
    disponíveis.
-   `data_inicio_venda`: data em que o produto ficou disponível para
    venda, no formato ISO `YYYY-MM-DD`.
-   `disponivel`: booleano que indica se o produto está disponível no
    catálogo demonstrativo.
-   `destaque`: booleano para indicar se aparece na seção de destaques.
-   `lancamento`: booleano para indicar se aparece na seção de
    lançamentos.
-   `imagem_local`: caminho para o PNG de fallback dentro da pasta
    `assets/produtos/`.

### 5.2 Exemplo de formato

O arquivo deve ser um JSON válido. Use a estrutura de referência abaixo
e amplie quando necessário:

``` json
{
  "produtos": [
    {
      "id": "produto-001",
      "slug": "moletom-estelar",
      "nome": "Moletom Estelar",
      "descricao_curta": "Um moletom confortável com arte exclusiva da coleção fictícia.",
      "descricao": "Descrição demonstrativa completa do produto. Explique seu conceito, características, materiais ilustrativos e diferenciais. Não faça afirmações comerciais reais.",
      "foto": "https://exemplo.com/imagem-do-produto.png",
      "fotos": [],
      "imagem_local": "/assets/produtos/produto-01.png",
      "preco": 149.90,
      "preco_original": 179.90,
      "moeda": "BRL",
      "categoria": "Roupas",
      "modelos": [
        {
          "id": "preto-p",
          "nome": "Preto",
          "tamanho": "P"
        },
        {
          "id": "preto-m",
          "nome": "Preto",
          "tamanho": "M"
        }
      ],
      "data_inicio_venda": "2026-01-15",
      "disponivel": true,
      "destaque": true,
      "lancamento": true
    }
  ]
}
```

O exemplo acima é apenas ilustrativo. Crie cinco produtos fictícios
completos e coerentes para popular o template.

### 5.3 Cinco produtos iniciais obrigatórios

Crie exatamente cinco produtos fictícios para demonstrar o catálogo. Dê
variedade às categorias e aos tipos de produto, por exemplo:

1.  Uma peça de roupa.
2.  Um livro ou publicação fictícia.
3.  Um acessório.
4.  Um item colecionável.
5.  Um produto de papelaria ou decoração.

Os nomes, descrições, preços, modelos e datas devem ser fictícios e
coerentes. Não use nomes, personagens ou marcas de terceiros.

Cada produto deve possuir uma data `data_inicio_venda` válida. Use datas
diferentes entre os produtos para demonstrar a ordenação por lançamento.

### 5.4 Regras de leitura das imagens

O campo `foto` é uma URL externa. Implemente a seguinte lógica:

1.  Tente carregar a imagem indicada em `foto`.
2.  Se o campo estiver vazio, inválido ou a imagem não carregar, use
    `imagem_local`.
3.  Se `imagem_local` também não existir ou falhar, use
    `assets/placeholders/produto-sem-imagem.png`.
4.  Não deixe imagens quebradas ou espaços vazios no layout.
5.  Use `loading="lazy"` em imagens fora da primeira área visível.
6.  Defina dimensões ou proporção para evitar saltos de layout durante o
    carregamento.

A imagem local deve ser gerada pela IA e incluída no ZIP. Ela será a
representação visual de demonstração do produto e poderá ser substituída
depois.

### 5.5 Modelos e variações

O campo `modelos` deve ser utilizado de verdade na página de produto.

Dependendo do tipo de item, modelos podem representar: - Tamanhos: PP,
P, M, G, GG. - Cores: preto, branco, verde. - Edições: padrão, especial,
colecionador. - Versões: capa comum, capa dura.

Não mostre opções sem relação com o produto. A interface deve se adaptar
aos modelos disponíveis no JSON.

Quando o produto não possuir variações, exiba uma indicação discreta de
que não há modelos alternativos.

### 5.6 Validação e tolerância a erros

-   Verifique se o JSON pode ser carregado antes de renderizar as
    vitrines.
-   Trate erros de leitura com uma mensagem amigável.
-   Não deixe a página inteira em branco se um produto tiver um campo
    opcional ausente.
-   Não invente dados silenciosamente para campos obrigatórios ausentes.
-   Mostre um estado vazio quando uma categoria não possuir produtos.
-   Documente o formato do JSON no README.
-   Garanta que o arquivo seja JSON válido, sem comentários ou vírgulas
    finais.

------------------------------------------------------------------------

## 6. Páginas e seções obrigatórias

Implemente todas as páginas abaixo. O site deve funcionar como um
pequeno e-commerce navegável, e não como uma única landing page.

### 6.1 Página inicial

A página inicial deve ter uma hierarquia visual semelhante à referência,
mas com identidade original.

Ordem sugerida:

1.  Barra de avisos.
2.  Cabeçalho principal.
3.  Banner/carrossel principal.
4.  Blocos de categorias.
5.  Seção de lançamentos.
6.  Seção de produtos em destaque.
7.  Banner secundário ou chamada editorial.
8.  Seção de novidades ou coleção temática.
9.  Área demonstrativa de newsletter.
10. Rodapé completo.

#### Barra de avisos

-   Faixa estreita no topo.
-   Texto curto e legível.
-   Pode ter rolagem horizontal contínua, sem velocidade exagerada.
-   Não use mensagens falsas como "frete grátis" ou "últimas unidades"
    como se fossem reais.
-   Utilize mensagens como "Template demonstrativo • Conteúdo fictício"
    ou avisos configuráveis.

#### Cabeçalho

Deve conter:

-   Menu hambúrguer.
-   Logotipo.
-   Campo de busca.
-   Ícone de conta demonstrativa.
-   Ícone de carrinho com contador de itens.
-   Acesso fácil ao início.

No desktop, distribua os elementos com equilíbrio e mantenha o logotipo
visualmente centralizado. Em telas pequenas, adapte a disposição sem
apertar os controles.

O cabeçalho pode ficar fixo no topo ao rolar a página, desde que não
ocupe espaço excessivo nem esconda conteúdo.

#### Banner principal

-   Grande e visualmente dominante.
-   Deve aceitar imagem PNG da pasta `assets/banners/`.
-   Deve conter título, texto auxiliar e botão opcional.
-   Deve ser responsivo.
-   Pode ser um carrossel com setas e indicadores.
-   Deve permitir navegação por teclado e respeitar preferência por
    movimento reduzido.
-   Não coloque texto importante somente dentro da imagem: use texto
    HTML sobreposto para acessibilidade e adaptação responsiva.

Crie pelo menos um banner principal e dois banners secundários de
demonstração.

#### Categorias

-   Exiba cards ilustrados com capa/imagem.
-   Cada card deve possuir nome e link para a página da categoria.
-   Use imagens PNG da pasta `assets/categorias/`.
-   Cards devem ter proporções consistentes.
-   Em desktop, use grade equilibrada; no mobile, permita duas colunas
    ou rolagem horizontal bem implementada.

#### Lançamentos

-   Liste produtos com `lancamento: true`.
-   Ordene por `data_inicio_venda`, do mais recente para o mais antigo.
-   Mostre imagem, nome, preço, preço anterior quando existir, desconto
    calculado quando aplicável e botão para abrir o produto.
-   Não exiba desconto quando não houver preço original válido maior que
    o atual.

#### Produtos em destaque

-   Liste produtos com `destaque: true`.
-   Utilize cards consistentes.
-   Inclua um link "Ver todos" para o catálogo.
-   Não repita a mesma informação de preço de forma confusa.
-   Se houver poucos produtos, não crie espaços vazios artificiais.

#### Newsletter demonstrativa

-   Crie uma seção visual com campo de e-mail e botão.
-   Como não existe backend, não prometa inscrição real.
-   Ao enviar, mostre uma mensagem informando que a funcionalidade é
    apenas demonstrativa.
-   Não envie dados para serviços externos.

### 6.2 Página de catálogo

Crie uma página para listar todos os produtos disponíveis no JSON.

Funcionalidades: - Grade responsiva. - Filtro por categoria. - Ordenação
por menor preço, maior preço, nome e lançamento mais recente. - Campo de
busca ou integração com a busca global. - Estado vazio quando nenhum
item corresponder aos filtros. - Botão para limpar filtros. - Cards que
abrem a página individual do produto.

### 6.3 Página de categoria

Cada categoria deve possuir sua própria URL ou rota.

A página deve: - Exibir o nome da categoria. - Exibir uma imagem ou
banner opcional da categoria. - Listar apenas os produtos
correspondentes. - Permitir ordenação. - Mostrar quantidade de
produtos. - Exibir estado vazio se não houver itens.

As categorias devem ser derivadas dos dados existentes ou de uma
configuração central, evitando divergências.

### 6.4 Página individual de produto

**Cada produto do `produto.json` deve possuir sua própria página.**

A URL deve ser amigável, por exemplo:

`/produto/moletom-estelar`

A página deve buscar o produto pelo `slug` e montar o conteúdo
dinamicamente.

Elementos obrigatórios:

-   Breadcrumb: Início → Categoria → Produto.
-   Galeria de imagens.
-   Imagem principal com fallback.
-   Miniaturas quando houver mais de uma imagem.
-   Nome do produto.
-   Preço atual.
-   Preço original, se existir.
-   Desconto calculado, se aplicável.
-   Descrição completa.
-   Seletor de modelos/variações.
-   Controle de quantidade.
-   Botão "Adicionar ao carrinho".
-   Aviso visual após adicionar.
-   Informações demonstrativas sobre o produto.
-   Seção "Você também pode gostar" ou produtos relacionados.
-   Estado de produto não encontrado, com link para voltar ao catálogo.

#### Comportamento do botão de carrinho

-   Deve verificar se uma variação foi selecionada quando o produto
    tiver modelos.
-   Deve validar a quantidade.
-   Deve adicionar o item correto ao carrinho.
-   Deve atualizar o contador no cabeçalho.
-   Deve mostrar confirmação visual acessível.
-   Não deve simular uma compra concluída.

### 6.5 Página de carrinho

O carrinho deve ser funcional no front-end.

Requisitos: - Listar os produtos adicionados. - Mostrar miniatura, nome,
modelo selecionado, preço unitário e quantidade. - Permitir aumentar e
diminuir quantidade. - Permitir remover um item. - Permitir limpar o
carrinho. - Calcular subtotal corretamente. - Atualizar o total em tempo
real. - Manter o carrinho após recarregar a página, usando
`localStorage`. - Não armazenar informações sensíveis. - Mostrar estado
vazio com ilustração e botão para continuar explorando. - Impedir
quantidades inválidas ou menores que um.

O carrinho deve identificar uma linha de item pela combinação do produto
e da variação escolhida, para que duas versões do mesmo produto possam
aparecer separadamente.

#### Finalização demonstrativa

O botão "Continuar" ou "Finalizar compra" deve abrir uma tela
demonstrativa, sem solicitar dados bancários ou de cartão.

Mostre uma mensagem clara, por exemplo:

"Esta é uma demonstração de interface. Nenhuma compra ou pagamento será
realizado."

Não crie formulário de cartão de crédito, não envie pedidos e não colete
endereço real.

### 6.6 Busca

A busca deve: - Estar disponível no cabeçalho. - Pesquisar por nome,
descrição curta e categoria. - Ignorar diferenças entre maiúsculas e
minúsculas. - Atualizar resultados de forma clara. - Exibir estado sem
resultados. - Permitir abrir a página de cada produto encontrado.

No mobile, o campo pode se transformar em uma tela ou painel de busca
próprio.

### 6.7 Menu lateral

Crie um menu lateral semelhante ao princípio observado na referência.

Deve: - Abrir ao clicar no botão de menu. - Possuir botão de fechar. -
Fechar ao clicar no fundo externo. - Fechar ao pressionar `Escape`. -
Bloquear o scroll do fundo enquanto estiver aberto, se apropriado. - Ter
links para Início, Produtos, Categorias, Novidades, Contato
demonstrativo e Carrinho. - Ter submenu de categorias, se útil. - Ter
foco de teclado gerenciado corretamente. - Não ficar atrás do cabeçalho
ou de outros elementos.

### 6.8 Página demonstrativa de conta

Crie uma página ou painel simples de conta, claramente identificado como
demonstração.

Não implemente cadastro real, autenticação real ou armazenamento de
senhas. Se houver campos ilustrativos, não envie nem persista
informações pessoais.

### 6.9 Página de contato

Crie uma página de contato demonstrativa com informações fictícias
claramente marcadas como exemplo. O formulário não deve enviar dados
para terceiros. Ao enviar, mostre uma confirmação explicando que o envio
é simulado.

### 6.10 Página não encontrada

Implemente uma tela 404 amigável, com link para voltar à página inicial
e ao catálogo.

------------------------------------------------------------------------

## 7. Cards de produto

Todos os cards devem utilizar o mesmo componente reutilizável.

Cada card deve apresentar: - Imagem. - Nome. - Preço. - Preço anterior,
quando aplicável. - Selo opcional de lançamento ou destaque. - Ação para
abrir o produto.

Interações: - Hover suave no desktop. - Foco visível por teclado. -
Imagem sem distorção. - Área clicável clara. - Botão de ação sem
conflitos com o link principal.

Não use animações exageradas. Não esconda informações essenciais apenas
no hover.

------------------------------------------------------------------------

## 8. Sistema de assets PNG gerados por IA

A IA desenvolvedora deve **gerar as imagens visuais necessárias** e
incluí-las no projeto. Não entregue somente descrições ou nomes de
arquivos vazios.

Todos os assets de imagem produzidos para o template devem ficar
organizados dentro da pasta `assets/`.

### 8.1 Assets mínimos obrigatórios

Gere, no mínimo:

  -----------------------------------------------------------------------------
  Arquivo/pasta                             Conteúdo esperado
  ----------------------------------------- -----------------------------------
  `assets/logo/logo.png`                    Logotipo original da marca fictícia

  `assets/banners/banner-principal.png`     Banner amplo para o topo da home

  `assets/banners/banner-secundario.png`    Banner de coleção ou chamada

  `assets/banners/banner-promocional.png`   Terceiro banner de demonstração

  `assets/categorias/`                      Pelo menos quatro capas de
                                            categoria

  `assets/produtos/`                        Uma imagem de fallback própria para
                                            cada um dos cinco produtos

  `assets/icones/`                          Ícones de menu, busca, conta,
                                            carrinho e fechar

  `assets/ilustracoes/`                     Ilustração para carrinho vazio e
                                            newsletter

  `assets/placeholders/`                    Imagem genérica de produto sem foto
  -----------------------------------------------------------------------------

### 8.2 Diretrizes para geração

-   Crie uma identidade visual consistente entre todos os assets.
-   Não use marcas ou personagens protegidos.
-   Não use imagens com marcas-d'água.
-   Evite textos gerados dentro das imagens, pois podem sair incorretos.
-   Prefira imagens limpas, sem textos, para que o texto da interface
    seja implementado em HTML.
-   Gere imagens em PNG.
-   Use dimensões adequadas ao uso de cada imagem.
-   Evite transparência quando a arte precisar de fundo completo; use
    transparência para logotipos e ícones quando fizer sentido.
-   Não estique imagens para preencher espaços.
-   Utilize `object-fit` e `object-position` conforme o conteúdo.
-   Comprima e otimize os arquivos sem prejudicar visivelmente a
    qualidade.

### 8.3 Direção de cada asset

**Logo:** marca fictícia, legível em tamanho pequeno, com versão que
funcione em fundo escuro.

**Banner principal:** composição horizontal ampla, ilustração original,
área visual livre para título e botão HTML.

**Banners secundários:** artes com variações de cor e composição,
relacionadas ao universo fictício da loja.

**Capas de categorias:** imagens quadradas, visualmente diferentes entre
si, mas pertencentes à mesma identidade.

**Imagens de produtos:** cada uma deve representar o produto fictício
correspondente no `produto.json`. Não reutilize uma única imagem para
todos os produtos.

**Ícones:** mantenha espessura, estilo e proporções consistentes. Se não
for possível gerar ícones PNG de boa legibilidade, use SVG inline ou uma
biblioteca de ícones gratuita e documentada; não use emojis como
substitutos dos ícones principais da interface.

**Carrinho vazio:** ilustração acolhedora e coerente com a identidade
visual.

### 8.4 Assets substituíveis

O código deve permitir trocar uma imagem simplesmente substituindo o
arquivo correspondente, mantendo o mesmo nome e formato.

Documente: - Qual asset controla cada parte do site. - Dimensões
recomendadas. - Proporção recomendada. - Onde substituir cada arquivo. -
Como adicionar novos produtos e imagens.

Não codifique imagens em Base64 dentro dos arquivos HTML ou JavaScript.

------------------------------------------------------------------------

## 9. Design responsivo

O template deve funcionar corretamente em:

-   Desktop grande.
-   Notebook.
-   Tablet.
-   Celular.

### 9.1 Desktop

-   Cabeçalho completo.
-   Logo centralizado visualmente.
-   Vitrines com quatro colunas quando houver espaço suficiente.
-   Banner amplo.
-   Menu lateral com largura confortável.
-   Espaçamento generoso.

### 9.2 Tablet

-   Reduza colunas conforme a largura.
-   Preserve a hierarquia visual.
-   Evite textos cortados.
-   Ajuste o banner para não esconder o conteúdo importante.
-   Mantenha botões e campos fáceis de tocar.

### 9.3 Celular

-   Cabeçalho compacto.
-   Menu e carrinho sempre acessíveis.
-   Cards em duas colunas quando houver largura suficiente; uma coluna
    quando necessário.
-   Banner adaptado, com imagem e texto sem sobreposição ruim.
-   Página de produto com galeria e informações empilhadas.
-   Carrinho confortável para toque.
-   Sem rolagem horizontal involuntária.
-   Áreas de toque de tamanho adequado.

Não faça apenas uma redução proporcional da versão desktop. Projete uma
experiência mobile de verdade.

------------------------------------------------------------------------

## 10. Interações, estados e microanimações

Implemente interações com comportamento real no front-end:

-   Abrir e fechar menu.
-   Abrir e fechar busca.
-   Carrossel de banners.
-   Navegação entre páginas.
-   Filtros e ordenação.
-   Seleção de modelos.
-   Controle de quantidade.
-   Adicionar ao carrinho.
-   Remover do carrinho.
-   Atualizar totais.
-   Persistência do carrinho.
-   Mensagens de confirmação.
-   Estados vazios.
-   Estados de carregamento e erro.

### Animações

Use transições discretas para: - Hover de botões. - Hover de cards. -
Abertura do menu. - Abertura de painéis. - Confirmação de adição ao
carrinho. - Mudança de slide.

Respeite `prefers-reduced-motion`. Não use animações que prejudiquem a
leitura, navegação ou desempenho.

------------------------------------------------------------------------

## 11. Acessibilidade e qualidade

-   Use HTML semântico.
-   Associe labels aos campos.
-   Use texto alternativo útil nas imagens.
-   Garanta contraste adequado.
-   Mostre foco visível.
-   Permita navegação por teclado.
-   Use botões reais para ações e links reais para navegação.
-   Informe erros de forma compreensível.
-   Não dependa apenas de cores para comunicar estados.
-   Use atributos ARIA somente quando necessários.
-   Garanta que menus, modais e carrosséis sejam acessíveis.

------------------------------------------------------------------------

## 12. Regras técnicas

Escolha uma tecnologia adequada e explique a escolha no README.

O projeto deve: - Ser executável localmente com instruções simples. -
Não exigir banco de dados. - Não exigir servidor de pagamentos. - Não
exigir chaves de API. - Carregar `produto.json` a partir da raiz
pública. - Usar rotas que funcionem no ambiente documentado. - Ter
caminhos de assets consistentes. - Evitar erros no console. - Não
depender de serviços externos para as funcionalidades essenciais.

Se utilizar um framework com rotas, configure corretamente o fallback de
rotas em hospedagem estática ou explique como executar o projeto. Se
optar por JavaScript puro, mantenha o código modular.

### Formatação de preços e datas

-   Formate valores usando
    `Intl.NumberFormat('pt-BR', { style: 'currency', currency: 'BRL' })`.
-   Armazene preços como números, nunca como strings formatadas.
-   Armazene datas no formato `YYYY-MM-DD`.
-   Exiba datas em português brasileiro quando forem mostradas.
-   Evite problemas de fuso horário ao interpretar datas sem horário.
-   Calcule descontos a partir de preço atual e original, sem valores
    fixos escritos manualmente.

------------------------------------------------------------------------

## 13. Configuração central da loja

Além do JSON de produtos, mantenha configurações visuais e textuais
centralizadas em um arquivo fácil de editar.

Permita personalizar: - Nome fictício da loja. - Logotipo. - Cores. -
Fonte. - Texto da barra de avisos. - Links do menu. - Banners. -
Informações do rodapé. - Redes sociais demonstrativas.

Não espalhe o nome da loja e as cores por dezenas de arquivos. Use
variáveis CSS e um arquivo de configuração.

------------------------------------------------------------------------

## 14. README e documentação de personalização

O arquivo `README.md` deve explicar em português brasileiro:

1.  O que é o projeto.
2.  Que ele é um template demonstrativo e não uma loja real.
3.  Tecnologias utilizadas.
4.  Requisitos para executar.
5.  Como instalar dependências.
6.  Como iniciar o site localmente.
7.  Como gerar a versão de produção, se aplicável.
8.  Como editar o logotipo.
9.  Como trocar banners.
10. Como trocar capas de categorias.
11. Como trocar imagens de produtos.
12. Como adicionar um produto ao `produto.json`.
13. Como remover um produto.
14. Como editar preços e descrições.
15. Como adicionar modelos e variações.
16. Como alterar a data de início de venda.
17. Como alterar cores e fontes.
18. Como personalizar o menu e rodapé.
19. Como funciona o carrinho e onde os dados são armazenados.
20. Quais funcionalidades são apenas demonstrativas.

Inclua um exemplo completo de produto JSON e explique cada campo.

Crie também `docs/PERSONALIZACAO.md` com um guia mais visual e direto
para quem deseja trocar os assets sem mexer no código.

------------------------------------------------------------------------

## 15. Regras de conteúdo e demonstração

-   Use português brasileiro em toda a interface.
-   Use textos naturais, sem lorem ipsum.
-   Crie nome e identidade fictícios para a loja.
-   Crie exatamente cinco produtos fictícios no JSON inicial.
-   Os produtos devem ter descrições completas o suficiente para
    demonstrar uma página de produto.
-   Cada produto deve ter ao menos um modelo ou variação quando fizer
    sentido.
-   Cada produto deve ter uma data de início de venda.
-   Não apresente informações fictícias como dados reais.
-   Não use a marca ou personagens do site de referência.
-   Não prometa entrega, estoque, garantia ou pagamento reais.
-   Não implemente funcionalidades que transmitam a impressão de compra
    real.

------------------------------------------------------------------------

## 16. Checklist de testes obrigatórios

Antes de compactar o projeto, execute e valide os itens abaixo.

### Estrutura

-   [ ] Existe `produto.json` na raiz pública.
-   [ ] O JSON é válido.
-   [ ] Existem exatamente cinco produtos iniciais.
-   [ ] Os cinco produtos têm `id`, `slug`, `nome`, `descricao`, `foto`,
    `imagem_local`, `preco`, `categoria`, `modelos` e
    `data_inicio_venda`.
-   [ ] Os cinco produtos têm imagens PNG locais correspondentes.
-   [ ] Todos os assets referenciados existem.
-   [ ] O README explica como executar e personalizar.

### Navegação

-   [ ] Página inicial abre corretamente.
-   [ ] Catálogo abre corretamente.
-   [ ] Categorias filtram os produtos.
-   [ ] Cada produto possui página individual.
-   [ ] URLs dos produtos funcionam após recarregar.
-   [ ] Busca encontra produtos.
-   [ ] Página 404 funciona.
-   [ ] Menu lateral abre e fecha corretamente.

### Carrinho

-   [ ] É possível adicionar produto.
-   [ ] É possível selecionar variação.
-   [ ] É possível alterar quantidade.
-   [ ] É possível remover produto.
-   [ ] Subtotal e total são calculados corretamente.
-   [ ] Contador do cabeçalho atualiza.
-   [ ] Carrinho persiste após recarregar.
-   [ ] Carrinho vazio possui estado visual adequado.
-   [ ] Finalização deixa claro que é demonstração.

### Visual e responsividade

-   [ ] Não há imagens quebradas.
-   [ ] Não há textos cortados.
-   [ ] Não há rolagem horizontal involuntária.
-   [ ] Desktop está bem organizado.
-   [ ] Tablet está bem organizado.
-   [ ] Celular está bem organizado.
-   [ ] Botões possuem estados de hover e foco.
-   [ ] Contraste e legibilidade são adequados.

### Qualidade técnica

-   [ ] Não há erros no console.
-   [ ] Não há links internos quebrados.
-   [ ] Não há dependência de API secreta.
-   [ ] Não há integração de pagamento.
-   [ ] O projeto inicia seguindo o README.
-   [ ] O ZIP contém o projeto completo.

------------------------------------------------------------------------

## 17. Processo de desenvolvimento esperado

Siga esta ordem para evitar inconsistências:

1.  Analise as referências visuais e os requisitos deste documento.
2.  Defina uma identidade fictícia original.
3.  Escolha a tecnologia e planeje a arquitetura.
4.  Defina o formato final do `produto.json`.
5.  Crie os cinco produtos fictícios e suas variações.
6.  Gere todos os assets PNG necessários.
7.  Desenvolva tokens de design, tipografia e estilos globais.
8.  Desenvolva cabeçalho, menu lateral e rodapé.
9.  Desenvolva cards e componentes reutilizáveis.
10. Desenvolva a página inicial.
11. Desenvolva catálogo, categorias e busca.
12. Desenvolva páginas individuais dinâmicas.
13. Desenvolva carrinho persistente.
14. Desenvolva páginas demonstrativas de conta, contato e finalização.
15. Implemente responsividade e acessibilidade.
16. Teste os fluxos completos.
17. Corrija erros e caminhos de arquivos.
18. Escreva a documentação.
19. Compacte tudo em um ZIP.
20. Verifique se o ZIP abre e contém todos os arquivos.

Não declare uma etapa concluída sem realmente implementá-la.

------------------------------------------------------------------------

## 18. Critérios de aceitação final

O trabalho só estará concluído quando entregar:

-   Um site de demonstração visualmente completo e profissional.
-   Uma identidade fictícia própria.
-   Uma página inicial com banner, categorias, lançamentos e destaques.
-   Catálogo, busca, categorias e páginas individuais.
-   Carrinho funcional no navegador.
-   Cinco produtos fictícios definidos em `produto.json`.
-   Data de início de venda em cada produto.
-   Fallback de imagem por produto.
-   Assets PNG gerados e organizados em `assets/`.
-   Layout responsivo.
-   Documentação em português brasileiro.
-   Projeto editável e organizado.
-   Um arquivo ZIP contendo tudo.

**Atenção:** não responda apenas com um plano, uma explicação, um
protótipo ou trechos de código. Desenvolva efetivamente o projeto, gere
os assets, teste o funcionamento e entregue o arquivo ZIP editável.

------------------------------------------------------------------------

# INÍCIO DA EXECUÇÃO

Com base em todas as instruções acima e nas capturas de tela anexadas,
desenvolva agora o template completo de loja online demonstrativa.
Preserve todos os requisitos, tome decisões de design coerentes sem
fazer perguntas desnecessárias e priorize uma entrega funcional, bonita,
organizada e fácil de personalizar.
