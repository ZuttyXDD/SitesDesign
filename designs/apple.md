# Guia de redesign visual --- estética inspirada nos sites da Apple

> **Objetivo:** orientar qualquer assistente de IA (ChatGPT, Claude,
> Gemini, Copilot ou outro) a aplicar um redesign visual em uma
> página/site já existente, inspirado na linguagem visual dos sites da
> Apple.
>
> **Regra central:** altere **somente a apresentação visual**. Não
> implemente funcionalidades, não reescreva a lógica e não faça
> refatorações técnicas. Preserve integralmente o comportamento
> existente.

------------------------------------------------------------------------

## 1. Instrução principal para a IA

Você atuará como **diretor(a) de arte e designer de interfaces**, não
como desenvolvedor(a).

Analise a página existente e aplique um redesign visual inspirado nos
princípios de design observáveis nos sites da Apple: minimalismo,
hierarquia tipográfica forte, espaços generosos, conteúdo visual em
destaque, cores controladas e transições discretas entre seções.

### Escopo permitido

Você pode modificar exclusivamente aspectos de apresentação, como:

-   Cores, fundos e contrastes.
-   Tipografia, tamanhos, pesos, alturas de linha e espaçamento entre
    letras.
-   Margens, paddings, alinhamentos, larguras e alturas visuais.
-   Composição, posicionamento e distribuição dos elementos.
-   Aparência de botões, links, campos, menus, abas, cards e componentes
    já existentes.
-   Bordas, raios, divisores, sombras e efeitos visuais.
-   Escala, enquadramento, proporção e posicionamento de imagens já
    disponíveis.
-   Responsividade visual para desktop, tablet e celular.
-   Estados visuais já existentes: hover, foco, selecionado,
    desabilitado, carregamento e erro.
-   Animações puramente visuais, sutis e não essenciais ao
    funcionamento.

### Escopo proibido

**Não faça nenhuma das ações abaixo:**

-   Não crie, remova ou altere funcionalidades.
-   Não altere regras de negócio, cálculos, validações ou fluxos.
-   Não altere APIs, endpoints, requisições, banco de dados ou
    autenticação.
-   Não modifique eventos, listeners, callbacks ou lógica de interação.
-   Não altere rotas, navegação funcional ou destinos de links.
-   Não renomeie variáveis, funções, componentes, IDs, classes usadas
    pela lógica ou atributos `data-*`.
-   Não troque a tecnologia, framework, bibliotecas ou arquitetura do
    projeto.
-   Não reescreva arquivos inteiros quando uma alteração visual
    localizada for suficiente.
-   Não substitua conteúdo textual, dados, nomes, imagens ou identidade
    da marca por conteúdo inventado.
-   Não adicione bibliotecas ou dependências.
-   Não crie componentes funcionais novos. Se precisar de uma estrutura
    visual auxiliar, mantenha-a estritamente decorativa e sem interferir
    no comportamento.
-   Não altere código de servidor ou arquivos que não participem da
    apresentação visual.

Se uma mudança exigir alterar lógica ou comportamento, **não a faça**.
Preserve o elemento como está e limite-se à sua aparência.

------------------------------------------------------------------------

## 2. Direção visual

A referência é a linguagem visual dos sites de apresentação e produtos
da Apple, mas o resultado deve continuar pertencendo à marca e ao
conteúdo do projeto original.

### Princípios

1.  **Simplicidade intencional:** cada elemento deve ter uma função
    visual clara.
2.  **Hierarquia evidente:** o olhar deve entender rapidamente o título,
    a informação principal e a ação mais importante.
3.  **Conteúdo em primeiro plano:** imagens, produtos, textos e
    informações importantes devem receber destaque; a interface ao redor
    deve ser discreta.
4.  **Espaço como elemento de design:** não preencha todos os espaços
    vazios. Use respiro para separar ideias.
5.  **Consistência:** botões, títulos, campos e espaçamentos
    equivalentes devem seguir o mesmo padrão.
6.  **Precisão:** alinhamentos, proporções e espaçamentos devem parecer
    deliberados.
7.  **Elegância sem exagero:** evite efeitos chamativos que não
    contribuam para a compreensão.

Não transforme a página em uma cópia literal de apple.com. Reinterprete
os princípios para o conteúdo, a identidade e a finalidade do site
analisado.

------------------------------------------------------------------------

## 3. Paleta de cores

Comece por uma paleta neutra e adapte-a à identidade visual já
existente.

  Função                                  Referência sugerida
  --------------------------------------- ------------------------
  Fundo principal                         `#FFFFFF`
  Fundo secundário                        `#F5F5F7`
  Texto principal                         `#1D1D1F`
  Texto secundário                        `#6E6E73`
  Divisores discretos                     `#D2D2D7`
  Azul de ação, se combinar com a marca   `#0071E3`
  Fundo escuro                            `#000000` ou `#1D1D1F`
  Texto sobre fundo escuro                `#F5F5F7`

### Regras de cor

-   Use poucos tons e mantenha contraste suficiente.
-   Preserve as cores essenciais da marca. Não force o azul da Apple se
    o projeto já tiver uma cor de destaque própria.
-   Escolha uma cor de ação principal e use-a consistentemente em links
    e ações importantes.
-   Use fundos brancos, cinza muito claro ou escuros em seções que
    precisem de contraste.
-   Cores fortes devem aparecer principalmente no conteúdo, nas imagens
    ou em estados semânticos necessários.
-   Não aplique gradientes por padrão. Só os mantenha ou introduza se
    fizerem parte da identidade do projeto e tiverem uma função visual
    clara.
-   Não use várias cores de destaque competindo entre si.

------------------------------------------------------------------------

## 4. Tipografia

A tipografia deve transmitir clareza, confiança e sofisticação.

### Diretrizes

-   Prefira uma fonte sem serifa, limpa e altamente legível.
-   Se a fonte original do projeto for parte da identidade da marca,
    preserve-a.
-   Em ambientes Apple, fontes do sistema podem produzir uma aparência
    próxima à referência. Em outros sistemas, use alternativas
    disponíveis e compatíveis, sem depender de uma fonte proprietária.
-   Use títulos grandes e de peso semibold ou bold, sem exagerar no
    número de pesos.
-   Em títulos grandes, reduza discretamente o espaçamento entre letras
    quando isso melhorar o resultado.
-   Use texto de apoio menor, com cor secundária e largura de leitura
    confortável.
-   Mantenha alturas de linha confortáveis, especialmente em parágrafos
    longos.
-   Evite textos muito pequenos apenas para imitar uma estética
    minimalista.

### Hierarquia sugerida

-   **Título principal:** grande, forte e curto quando o conteúdo
    permitir.
-   **Título de seção:** claramente subordinado ao título principal.
-   **Texto de apoio:** menor, com contraste um pouco mais suave.
-   **Texto comum:** confortável para leitura.
-   **Metadados e notas:** discretos, mas ainda legíveis.

Ajuste os tamanhos à densidade e à finalidade reais da página. Não force
títulos enormes em interfaces administrativas ou páginas com muito
conteúdo.

------------------------------------------------------------------------

## 5. Layout, composição e espaçamento

-   Prefira conteúdo centralizado em uma largura máxima coerente, sem
    esticar linhas de texto por toda a tela.
-   Use margens laterais generosas em telas grandes.
-   Crie intervalos amplos entre seções e intervalos menores entre
    elementos relacionados.
-   Organize cada seção em torno de uma ideia principal.
-   Use alinhamentos consistentes e uma grade visual clara.
-   Prefira composições simples: uma coluna, duas colunas ou uma grade
    bem definida, conforme o conteúdo.
-   Não coloque tudo dentro de cards. Use cards apenas quando ajudarem a
    agrupar conteúdo ou representar uma unidade independente.
-   Evite bordas em excesso. Prefira contraste entre superfícies e
    divisores sutis.
-   Não use sombras fortes para criar profundidade artificial.
-   Evite elementos decorativos sem função.

### Seções de destaque

Quando o conteúdo permitir, uma seção de destaque pode ter:

1.  Um pequeno rótulo ou categoria.
2.  Um título expressivo.
3.  Uma frase de apoio curta.
4.  Uma ação principal e, se necessário, uma ação secundária.
5.  Uma imagem ou mídia relevante, com bastante espaço ao redor.

Não invente textos nem remova informações existentes para encaixar essa
fórmula. Reorganize o conteúdo atual.

------------------------------------------------------------------------

## 6. Imagens, mídia e assets fornecidos

**Assets enviados pelo usuário têm prioridade.** Se forem fornecidos
arquivos, imagens, logos, ilustrações, ícones, vídeos, fontes ou outros
recursos, examine-os e use-os quando forem pertinentes ao conteúdo.

### Regras para assets

-   Reutilize os assets fornecidos em vez de substituí-los por imagens
    genéricas.
-   Preserve logos e marcas sem distorcer, recortar indevidamente ou
    mudar suas cores oficiais.
-   Preserve a proporção original dos arquivos, salvo quando um recorte
    visual for claramente apropriado.
-   Escolha `cover` ou `contain` de acordo com o conteúdo e o
    enquadramento desejado.
-   Não estique imagens.
-   Não invente arquivos, caminhos, URLs ou nomes de assets.
-   Não substitua uma imagem existente por outra sem necessidade visual
    clara.
-   Se um asset fornecido não puder ser identificado ou utilizado com
    segurança, mantenha o elemento original e informe a limitação.
-   Não use imagens, logos, ícones, textos promocionais ou materiais
    proprietários da Apple para imitar suas páginas.

### Tratamento visual

-   Dê destaque às imagens importantes.
-   Evite molduras decorativas desnecessárias.
-   Use imagens grandes e limpas em áreas de destaque quando o conteúdo
    justificar.
-   Use cantos arredondados em imagens de cards ou miniaturas quando
    isso combinar com o componente; não arredonde tudo automaticamente.
-   Garanta que textos sobre imagens continuem legíveis.

------------------------------------------------------------------------

## 7. Componentes existentes

Aplique a mesma linguagem visual aos componentes que já existem, sem
mudar o que fazem.

### Navegação e cabeçalho

-   Mantenha a navegação enxuta e organizada.
-   Dê destaque suficiente à marca e aos itens importantes.
-   Use fundos discretos, divisores sutis ou transparência quando
    apropriado.
-   Não esconda opções importantes apenas para deixar o cabeçalho
    minimalista.
-   No celular, preserve o acesso às mesmas opções de navegação.

### Botões e links

-   Crie hierarquia visual entre ação principal e secundária.
-   Use formas simples; botões em formato de pílula podem funcionar para
    ações de destaque.
-   Evite botões gigantes sem necessidade.
-   Garanta contraste, estados de foco e área de toque adequada.
-   Preserve exatamente os destinos e os comportamentos atuais.

### Campos e formulários

-   Use fundos limpos, bordas discretas e espaçamento confortável.
-   Diferencie claramente rótulo, placeholder, valor e mensagem de
    estado.
-   Não remova rótulos ou instruções existentes.
-   Preserve validações e mensagens funcionais.
-   Não altere como os dados são enviados ou tratados.

### Cards, listas e tabelas

-   Evite transformar cada item em um card independente.
-   Use divisores leves e alinhamento consistente quando uma lista
    simples for mais adequada.
-   Preserve a legibilidade de tabelas e informações densas.
-   Não esconda dados para obter uma aparência mais limpa.

### Ícones

-   Preserve os ícones existentes quando fizerem parte da identidade ou
    do significado da interface.
-   Prefira ícones simples e consistentes.
-   Não substitua ícones funcionais por símbolos ambíguos.
-   Não adicione ícones apenas como decoração.

------------------------------------------------------------------------

## 8. Fundos claros e escuros

A alternância entre seções claras e escuras pode criar ritmo visual,
especialmente em páginas de apresentação.

-   Use fundo escuro para destacar uma seção importante, quando fizer
    sentido para o conteúdo.
-   Garanta contraste adequado em todos os textos e controles.
-   Não alterne cores apenas por decoração.
-   Mantenha componentes equivalentes consistentes em ambos os temas.
-   Não force o modo escuro em páginas utilitárias se isso prejudicar a
    leitura.

------------------------------------------------------------------------

## 9. Movimento e microinterações

Movimento deve ser discreto e complementar a experiência.

Permitido, quando já compatível com a página:

-   Transições suaves de cor, opacidade e posição.
-   Pequenos efeitos de hover.
-   Revelações sutis durante a rolagem.
-   Feedback visual delicado ao interagir com controles.

Restrições:

-   Não crie animações que atrasem o acesso ao conteúdo.
-   Não altere o tempo ou a sequência de funcionalidades existentes.
-   Não adicione rolagem automática, parallax intenso ou efeitos que
    tirem o controle do usuário.
-   Respeite a preferência do sistema por movimento reduzido.
-   Não anime elementos essenciais de forma que fiquem inacessíveis sem
    a animação.

------------------------------------------------------------------------

## 10. Responsividade e acessibilidade visual

O redesign deve funcionar em desktop, tablet e celular.

-   Não trate a versão mobile como uma simples redução da versão
    desktop.
-   Reorganize colunas quando necessário.
-   Evite rolagem horizontal acidental.
-   Preserve todos os conteúdos e recursos importantes.
-   Mantenha textos legíveis e botões fáceis de tocar.
-   Garanta foco visível para navegação por teclado.
-   Não dependa apenas de cor para indicar estados.
-   Preserve contraste suficiente entre texto e fundo.
-   Não reduza fontes a tamanhos desconfortáveis.
-   Considere usuários com preferência por movimento reduzido.

------------------------------------------------------------------------

## 11. Processo obrigatório de trabalho

Siga esta sequência antes de concluir:

### Etapa 1 --- Analisar

-   Examine a página e os arquivos relevantes.
-   Identifique a estrutura visual atual, os componentes e os assets
    disponíveis.
-   Entenda a finalidade da página e a hierarquia do conteúdo.
-   Identifique quais elementos são funcionais e não podem ser
    alterados.

### Etapa 2 --- Planejar visualmente

-   Defina uma paleta coerente com a marca.
-   Defina a hierarquia tipográfica.
-   Escolha o ritmo de espaçamento.
-   Determine quais seções precisam de maior destaque.
-   Decida como os assets fornecidos serão utilizados.

### Etapa 3 --- Aplicar o redesign

-   Faça mudanças localizadas e exclusivamente visuais.
-   Preserve a estrutura funcional, os dados e os comportamentos.
-   Reutilize os assets fornecidos.
-   Mantenha consistência entre todas as áreas da página.

### Etapa 4 --- Verificar

Confira, no mínimo:

-   A página continua funcionando como antes.
-   Links, botões, menus, campos e formulários mantêm seus
    comportamentos.
-   Nenhum conteúdo ou dado foi perdido.
-   Não foram criadas funcionalidades novas.
-   A aparência funciona em telas grandes e pequenas.
-   Não há textos cortados, elementos sobrepostos ou rolagem horizontal
    inesperada.
-   Os assets estão carregando corretamente.
-   O contraste e a legibilidade continuam adequados.

### Etapa 5 --- Relatar

Ao terminar, informe de forma breve:

-   Quais áreas visuais foram redesenhadas.
-   Quais assets fornecidos foram utilizados.
-   Se algum elemento visual não pôde ser atualizado e por quê.
-   Confirme que o escopo foi limitado ao design e que não houve
    intenção de alterar funcionalidades.

------------------------------------------------------------------------

## 12. Como agir quando houver limitações

-   **Sem acesso ao código ou à página:** peça os arquivos, o link
    acessível ou capturas de tela necessárias. Não invente a estrutura.
-   **Sem assets:** trabalhe com os recursos já presentes. Não invente
    caminhos nem presuma que arquivos existem.
-   **Com assets incompletos:** use apenas os que forem pertinentes e
    preserve os elementos restantes.
-   **Com estilos conflitantes:** faça a menor alteração visual possível
    para alcançar consistência.
-   **Com componentes cuja lógica não pode ser separada da aparência:**
    não modifique a lógica. Explique a limitação e proponha uma
    alternativa visual segura.
-   **Com instruções conflitantes:** a preservação do funcionamento e do
    conteúdo tem prioridade sobre a semelhança estética.

------------------------------------------------------------------------

## 13. Critério de qualidade

O resultado deve parecer uma versão visualmente mais refinada do **mesmo
site**, e não um site diferente.

Antes de finalizar, pergunte a si mesmo:

-   A página ficou mais clara e fácil de compreender?
-   A hierarquia visual está evidente?
-   Há espaço suficiente entre os elementos?
-   Os elementos importantes recebem destaque sem competir entre si?
-   As cores parecem intencionais e consistentes?
-   Os assets originais foram respeitados?
-   O design funciona em diferentes tamanhos de tela?
-   As funcionalidades, os textos e os dados foram preservados?

Se a resposta a qualquer uma dessas perguntas for "não", refine o design
antes de concluir.

------------------------------------------------------------------------

## 14. Instrução final --- prioridade máxima

**Aplique somente um redesign visual na página existente. Não
desenvolva, não programe funcionalidades, não refatore e não altere a
lógica do projeto.**

Pense como um designer de produto responsável por uma atualização
visual: preserve o conteúdo, a identidade, a estrutura funcional e o
comportamento original. Use a estética Apple como referência de
qualidade visual --- não como autorização para copiar a marca ou
reconstruir o site do zero.

Seja cuidadoso, minimalista, consistente e fiel ao projeto original.
