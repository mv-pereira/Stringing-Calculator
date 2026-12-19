# Stringing Calculator — Manual de instruções

[**Abrir a calculadora**](https://mv-pereira.github.io/Stringing-Calculator/) · [Repositório](https://github.com/mv-pereira/Stringing-Calculator) · [README](README.md) · [Licença MIT](LICENSE)

Este manual destina-se a construtores, restauradores, conservadores, pesquisadores e estudantes de instrumentos históricos de teclado. A primeira parte permite começar a trabalhar rapidamente; a segunda explica as configurações, os modelos, os critérios de escolha, a interpretação dos resultados e os seis laboratórios. Os nomes em inglês dos comandos são mantidos ao lado das explicações em português para facilitar a consulta em ambas as interfaces.

> **Princípio fundamental:** o programa avalia encordoamentos e geometrias sob hipóteses explícitas. Um resultado mecanicamente admissível não certifica a resistência da estrutura, a autenticidade histórica nem a qualidade sonora de um instrumento. Uma estimativa não é uma medição.

<a id="indice"></a>
## Índice

**Parte I — Guia rápido**

- [1. Começar um projeto em poucos minutos](#quick)
- [2. Verificar, ajustar e salvar o resultado](#quick-review)

**Parte II — Referência detalhada**

- [3. Organização do programa e conceitos básicos](#organization)
- [4. Projetos, arquivos e worksheets](#projects)
- [5. Instrumento, diapasão, registro e teclado](#instrument)
- [6. Mensuras: medição, interpolação e mensuras complementares](#lengths)
  - [6.1 Medição e edição](#measurement) · [6.2 Interpolação](#interpolation) · [6.3 Jogos complementares](#complementary) · [6.4 Pinçamento e ataque](#excitation)
- [7. Fundamentos da mecânica das cordas](#mechanics)
- [8. Configurações de referência e D²L](#reference)
- [9. Fabricantes, catálogos e propriedades dos arames](#catalogues)
- [10. Motores de cálculo e configurações avançadas](#engines)
  - [10.1 Convencional e integrado](#engine-choice) · [10.2 Políticas de baixos](#bass) · [10.3 Parâmetros avançados](#advanced)
- [11. Tabela principal e edição de cordas](#table)
- [12. Diagnósticos e interpretação da carga](#diagnostics)
- [13. Biblioteca histórica e referências documentais](#historical)
- [14. Gráficos e comparação de instrumentos](#graphs)
- [15. Modulação histórica de carga (H6)](#modulation)
- [16. Materials: planejamento de fabricação e compra](#materials)
- [17. Laboratórios: funcionamento comum](#labs)
- [18. Laboratório 1 — Extensão e reconstrução cromática](#lab1)
- [19. Laboratório 2 — Projeto de cordas encapadas](#lab2)
- [20. Laboratório 3 — Comparação de construções](#lab3)
- [21. Laboratório 4 — Análise de tangentes do clavicórdio](#lab4)
- [22. Laboratório 5 — Adaptação de diapasão e mensuras](#lab5)
- [23. Laboratório 6 — Exploração de diapasão e encordoamento](#lab6)
- [24. Exportação, documentação e reprodutibilidade](#export)
- [25. Exemplos de investigação e fluxos de trabalho](#workflows)
- [26. Resolução de problemas](#troubleshooting)
- [27. Glossário e critérios de revisão final](#glossary)
- [28. Limitações, fontes, contribuição e licença](#limitations)

---

# Parte I — Guia rápido

<a id="quick"></a>
## 1. Começar um projeto em poucos minutos

Abra a [calculadora](https://mv-pereira.github.io/Stringing-Calculator/). Não é necessário instalar software nem criar uma conta. Também é possível baixar `index.html` do repositório e abri-lo localmente em um navegador moderno.

| Passo | O que fazer |
| --- | --- |
| 1 | Use **Open → New project** ou **Open stringing from library** para importar a variante histórica desejada para **Calculator**. |
| 2 | Informe ou confirme **Instrument type**, **Pitch (Hz)**, **Register** e **Compass**. Cada jogo independente de cordas deve ter sua worksheet. |
| 3 | Na tabela, introduza as mensuras vibrantes em **L (mm)**. Se tiver distâncias de pinçamento ou ataque, ative **Show Pluck / Strike**. Use **Keyboard** quando houver notas ausentes, oitava curta, teclas divididas ou dúvidas de correspondência física. |
| 4 | Para completar lacunas geométricas, use **Interpolate**, após conferir as notas, os cursos e as divisões de cavalete. Inclua os pontos de pinçamento/ataque somente se desejar, marcando **Include plucking / striking points**. Estimativas devem ser conferidas antes de fabricar. |
| 5 | Selecione **Wire maker**, **Safety limit (ST)** e **Reference gauge (mm)**. Como ponto de partida experimental, pode-se usar SF = −2 ST e uma bitola comercial adequada ao registro; não são valores universais. |
| 6 | Escolha o modelo **D²L** e **Calculation mode**. Para um cravo com cordas lisas, o motor convencional é um bom ponto de partida; para graves encapados ou políticas específicas de piano/clavicórdio, examine o integrado. |
| 7 | Confira o resultado: **Ø theor.**, **Ø wire**, materiais, **Show T / SF**, carga total e diagnósticos. Ajuste as escolhas se necessário. |

Para um instrumento com dois jogos de 8′, crie duas worksheets. Não represente dois jogos duplicando arbitrariamente as tensões de um só: as mensuras e os encordoamentos podem diferir.

<a id="quick-review"></a>
## 2. Verificar, ajustar e salvar o resultado

Clique em uma bitola comercial da coluna **Ø wire** para experimentar outro diâmetro ou material; **Automatic** devolve a corda à seleção automática. Use as informações avançadas da linha para proteger uma construção específica ou conferir os motivos de um bloqueio.

Em **Graphs**, compare a distribuição de mensuras, tensão, fL, SF e D²L. Em **Materials**, introduza margens reais de fabricação e examine a lista de compra. Salve o projeto em JSON e exporte a tabela em CSV. O JSON permite reabrir o projeto; um CSV não o substitui.

Se a investigação envolver uma geometria nova, uma corda encapada, tangentes, alteração de diapasão ou escolha de encordoamento em diferentes frequências, abra **Laboratories** e selecione o laboratório correspondente:

| Objetivo | Laboratório |
| --- | --- |
| Acrescentar notas, reduzir o âmbito ou reconstruir cromaticamente os graves | Scale extension and chromatic reconstruction |
| Projetar uma corda encapada para uma tensão | Wound string design |
| Comparar corda lisa, torcida e encapada | String construction comparison |
| Avaliar resposta mecânica e contato da tangente | Clavichord tangent analysis |
| Redimensionar mensuras e pinçamentos ao mudar o diapasão | Pitch & Scaling Adaptation |
| Investigar materiais e carga para diferentes diapasões e bitolas comerciais | Pitch & Stringing Exploration |

**Antes de fabricar:** confirme as dimensões, o mapeamento do teclado, a qualidade do arame e todas as cordas físicas. Uma carga parcial ou um campo desconhecido não constitui resultado completo. Salve uma cópia do projeto original antes de aplicar propostas experimentais.

---

# Parte II — Referência detalhada

<a id="organization"></a>
## 3. Organização do programa e conceitos básicos

A calculadora reúne quatro áreas de trabalho: **Calculator**, **Historical Reference** (biblioteca histórica), **Settings** (configurações e ferramentas) e **Laboratories**. A aparência e a tradução dos rótulos podem variar com o idioma e a largura da janela. Os temas claro, escuro e automático e o idioma são preferências de apresentação: não mudam as equações físicas.

A área principal contém os dados gerais do instrumento, a worksheet ativa, as referências de encordoamento, o motor de cálculo, a tabela das cordas e os resultados. Painéis adicionais podem ser expandidos para evitar sobrecarregar a visualização. As informações de oficina, os gráficos, a comparação documental e as opções avançadas são complementos do mesmo projeto, e não calculadoras independentes concorrentes.

### 3.1 O que uma linha representa

Uma linha descreve uma posição musical de uma worksheet. Em um cravo ordinário, uma nota de um jogo costuma corresponder a uma corda física. Em um clavicórdio ligado, várias notas podem compartilhar uma corda ou curso físico. Em uma oitava curta, a tecla aparente pode não corresponder à altura produzida; em uma tecla dividida, cursos distintos podem compartilhar uma posição aparente de tecla.

Por isso, o programa distingue:

- **Nota nominal de referência:** rótulo musical utilizado para identificar a linha, normalmente à referência de 8′.
- **Tecla aparente:** posição física no teclado.
- **Frequência sonora:** determinada pela altura de referência e pelo registro.
- **Curso físico:** posição construtiva na sequência de cordas; não é necessariamente a ordem cromática.
- **Identidade física:** identificador que permite reconhecer a mesma corda em vários estados de excitação.

A distinção é indispensável para que a interpolação respeite o instrumento e para que a carga total e as quantidades de compra não contem uma corda compartilhada várias vezes.

### 3.2 Três naturezas de informação

| Natureza | Exemplos | Como interpretar |
| --- | --- | --- |
| Documental | Mensura publicada, marcação de gauge, descrição de um registro | Evidência da fonte, com suas lacunas e qualificações. |
| Operacional | Mensura introduzida pelo usuário, SF, fabricante, registro confirmado | Hipóteses ou dados de trabalho do projeto. |
| Calculada | Tensão, diâmetro teórico, bitola comercial selecionada, carga, estimativa geométrica | Resultado condicionado aos dados e modelos adotados. |

Não transforme uma hipótese de conversão de bitola, uma escolha de diapasão ou uma reconstrução geométrica em informação histórica confirmada apenas porque ela produz um cálculo coerente.

<a id="projects"></a>
## 4. Projetos, arquivos e worksheets

### 4.1 Criar, abrir e identificar

**Open → New project** inicia um projeto novo. **Save** exporta o projeto em JSON; **Open** permite reabri-lo. Dê-lhe um nome que permita distinguir instrumento, variante, diapasão e hipótese, por exemplo `Reconstrução — dois 8′ — A415,3`. Salve o trabalho anterior antes de trocar de projeto ou importar outro instrumento.

Os comandos de abrir e salvar JSON permitem conservar dados estruturados. O arquivo registra o projeto, worksheets, identidades e especificações físicas, hipóteses de geometria, apresentação histórica e configurações pertinentes de fabricação; uma sessão de modulação aplicada pode ser reavaliada na abertura. Se uma referência já não for válida, o programa pode rejeitá-la ou informar que não pôde restaurá-la. Não edite manualmente o JSON sem conhecer sua estrutura.

**Project comments** serve para registrar a procedência de medidas, arames, convenções de diapasão, correções, decisões de restauração e dúvidas. Não substitui a citação bibliográfica. Recomenda-se arquivar também fotografias, plantas e tabelas originais fora do aplicativo.

### 4.2 Worksheets

Cada worksheet é uma unidade de encordoamento independente, com nome, registro, âmbito, mensuras, catálogo, modelo D²L, bitola de referência, SF e modo de cálculo próprios. O diapasão A e a família instrumental pertencem ao projeto como um todo. Os resultados gerais podem reunir todas as worksheets.

| Comando | Finalidade e precaução |
| --- | --- |
| **Worksheet** / abas | Alterna o jogo em edição. Confira o jogo ativo antes de alterar um parâmetro. |
| **Add worksheet** | Adiciona um jogo independente. Defina registro e âmbito; introduza suas medidas. |
| **Duplicate** | Cria um ponto de partida baseado em outro jogo. Revise as mensuras, pois jogos próximos não são necessariamente idênticos. |
| **Delete** | Remove o jogo selecionado. Faça backup se houver medições únicas. |
| Mover à esquerda/direita | Reorganiza a apresentação das worksheets; a ordem física deve ser definida explicitamente onde exigida. |
| **Worksheet name** | Identifica o jogo, p.ex. `8′ anterior`, `8′ posterior`, `4′`. |

Uma worksheet de 4′ deve permanecer distinta de uma de 8′, mesmo quando as duas são excitadas pela mesma tecla. A frequência muda com o registro; a mensura e a corda não são obtidas por simples multiplicação do número de jogos.

### 4.3 Edições e restauração

**Edit note range**, **Undo** e **Redo** são associados às operações de âmbito/edição cobertas pela interface. Os laboratórios geométricos e a adaptação de diapasão têm comandos próprios de desfazer a última aplicação. Não presuma que exista um histórico universal e ilimitado de todas as edições. Alterações posteriores podem invalidar uma prévia ou impedir o desfazer específico do laboratório.

Em **Worksheet tools**, **Clear estimates** elimina mensuras estimadas, **Reset gauge adjustments** zera os ajustes de bitola da worksheet e **Clear lengths** limpa as mensuras de trabalho aplicáveis. Limpar ajustes não equivale a liberar todas as construções físicas protegidas. Leia a confirmação antes de executar ações destrutivas.

<a id="instrument"></a>
## 5. Instrumento, diapasão, registro e teclado

### 5.1 Instrument type

| Família | Quando escolher |
| --- | --- |
| Harpsichord | Cravos e instrumentos afins de cordas pinçadas, quando este é o modelo mecânico pertinente. Virginais e espinetas podem aparecer com classificação documental própria na biblioteca; confira a família operacional. |
| Fortepiano | Instrumentos de martelos para os quais políticas de arame, carga e baixos de piano são relevantes. |
| Clavichord | Instrumentos acionados por tangentes, incluindo casos de cordas compartilhadas e políticas de baixos específicas. |
| Square Piano (experimental) | Pianos quadrados; as políticas experimentais de dimensionamento devem ser avaliadas à luz da documentação. |

A família não é apenas um título. Ela condiciona os perfis refinados D²L e as políticas automáticas do motor integrado. Não escolha outra família apenas para obter uma tensão aparentemente favorável.

### 5.2 Pitch (Hz)

É a frequência de A de referência (lá de referência do sistema), não a frequência de todas as cordas. Use o valor que deseja investigar, sem pressupor que instrumentos históricos utilizavam um padrão universal. A calculadora determina as alturas nominais cromáticas por razões de temperamento igual. Não há aqui uma seleção de temperamentos históricos individuais.

Valores como 390, 415,3, 430 e 440 Hz são hipóteses possíveis de trabalho, não classificações geográficas automáticas. A escolha altera f, fL, T e SF de todas as worksheets. Para uma construção e mensura fixas, elevar A em 10% eleva todas as frequências em 10% e as tensões em 21%. A seleção automática de arames pode mudar; nesse caso, a carga global não precisa seguir essa simples proporção.

Em projetos importados, **Historical pitch** aparece quando existem alternativas documentais. Leia as qualificações: um valor de referência usado por um pesquisador, uma hipótese de restauração, um intervalo ou um diapasão efetivamente documentado não têm o mesmo valor probatório. Quando não houver valor absoluto estabelecido, escolha explicitamente um cenário e registre-o nos comentários.

### 5.3 Register

| Registro | Frequência relativa à nota de 8′ |
| --- | ---: |
| 16′ | 1/2 |
| 8′ | 1 |
| 4′ | 2 |
| 2′ | 4 |

Uma nota de referência A = 415,3 Hz corresponde a 207,65 Hz num jogo de 16′, a 415,3 Hz num jogo de 8′ e a 830,6 Hz num jogo de 4′. Esse exemplo vale para a mesma nota nominal. Não interprete uma antiga designação dimensional de caixa em pés como registro sonoro sem evidência organológica.

### 5.4 Compass e notação

**Compass** define os limites nominais da worksheet. Selecione a nota inicial e final e clique **Apply**. Posições existentes mantidas conservam os dados; novas posições precisam de mensuras; reduzir o âmbito pode excluir informações. O simples comando de âmbito não projeta uma extensão geométrica: para isso use o Laboratório 1.

O cabeçalho **Note** permite alternar a notação de Helmholtz e a científica. Exemplos: `GG` = G1, `C` = C2, `c` = C3, `c¹` = C4, `c²` = C5. A notação muda a apresentação, não a identidade da nota.

### 5.5 Keyboard: presença e identidade construtiva

Abra **Keyboard** para revisar as posições:

- **Present:** a nota/posição é considerada existente.
- **Absent:** ausência confirmada; não inventar corda nem interpolar essa posição como se fosse presente.
- **Unknown:** existência ou interpretação não estabelecida. Não equivale a ausência.

**Edit sound / course order** exibe a edição avançada. **Sounding note** é o rótulo sonoro de referência a 8′, antes de aplicar o registro. **Apparent key** identifica a tecla. **Course order** é a sequência física, com 1 como primeiro curso, normalmente dos graves aos agudos; preencha somente onde precisa desambiguar a ordem. **Break before** inicia um segmento de interpolação distinto — útil em cavaletes divididos ou descontinuidades reais de escala.

Em oitavas curtas, mantenha a nota efetivamente produzida associada à mensura correta. Por exemplo, uma tecla que aparenta E mas produz C deve conservar essa distinção; não mova a mensura para E só por causa da tecla aparente. Na apresentação operacional, as mensuras conhecidas são organizadas de acordo com a geometria/ordem construtiva pertinente, de modo que a sequência de comprimentos possa ser lida pelo construtor. Teclas divididas podem compartilhar a tecla aparente sem representar a mesma corda.

Se **Register (user confirmation)** aparecer, a fonte não resolveu a tessitura. A confirmação constitui uma hipótese de trabalho; não corrige a publicação. A ação **Mark all unknown positions present** só deve ser usada quando a presença de todas essas posições estiver efetivamente estabelecida. Revise as linhas marcadas e clique **Apply**. A partir daí, repita a interpolação quando necessário.

<a id="lengths"></a>
## 6. Mensuras: medição, interpolação e mensuras complementares

<a id="measurement"></a>
### 6.1 Medição e edição direta

**L (mm)** é o comprimento vibrante entre os limites efetivos de vibração, não o comprimento de corte total. Meça na trajetória da corda; não confunda a projeção de uma planta, a distância entre cavaletes ou a dimensão de caixa com a mensura vibrante. Em clavicórdios, considere cada estado de excitação associado à tangente.

Digite as medidas confirmadas na tabela. Quando ausentes, deixe o campo vazio; zero não representa uma corda de comprimento desconhecido. Verifique a unidade de fontes antigas (polegadas, onças/once ou outras unidades locais) antes de converter para milímetros. Guarde a medida original e o fator de conversão nos comentários de pesquisa.

<a id="interpolation"></a>
### 6.2 Interpolate: completar a escala existente

O interpolador reconstrói **lacunas de mensura** da worksheet a partir de âncoras geométricas válidas. Não deriva a mensura do diapasão, da tensão desejada ou de um limite de ruptura. Portanto, mudar A não deve, por si só, alterar a geometria interpolada.

| Método | Como funciona / por que usar |
| --- | --- |
| **Automatic (shape-preserving log spline)** | Padrão. Interpola na escala logarítmica com preservação de forma, apropriada para progressões aproximadamente geométricas e para evitar oscilações artificiais. |
| **Log-linear** | Segmentos retilíneos no logaritmo de L; equivale a uma razão geométrica constante entre âncoras dentro do trecho. Útil como comparação simples. |
| **Natural spline (bounded)** | Spline cúbica em L com condições naturais de contorno e restrições do interpolador. Teste em escalas suaves; examine curvaturas. |
| **Not-a-knot spline (bounded)** | Spline cúbica com outra condição de contorno; útil para investigar a sensibilidade às extremidades. |
| **Log-natural spline (bounded)** | Spline natural na escala logarítmica; adequada para progressões multiplicativas suaves. |
| **Log-not-a-knot spline (bounded)** | Variante logarítmica da condição not-a-knot; compare com as demais em trechos documentados. |

Os métodos não são seis formas de determinar a escala verdadeira. São hipóteses numéricas condicionadas às âncoras e aos segmentos. O motor inclui tratamentos de geometria histórica quando há fundamentação para o mapeamento; não se deve forçar uma interpolação cromática uniforme sobre uma oitava curta ou um curso indeterminado.

**Procedimento:** introduza medidas em pontos representativos, confirme o teclado, marque rupturas geométricas, selecione o método e clique **Interpolate**. Examine o resultado e as posições que permaneceram sem estimativa. As mensuras estimadas têm indicação visual e proveniência na linha, incluindo método e âncoras. Alterar âncoras ou relações de geometria pode invalidar e limpar estimativas anteriores; gere-as novamente. **Clear estimates** preserva as medidas que não são estimativas de interpolação.

Prefira muitas âncoras distribuídas ao longo da escala, em especial em transições de cavalete e nos graves encurtados. Não aceite extrapolações ou estimativas extremas como se fossem medições. A existência de apenas uma mensura ou de segmentos insuficientemente conhecidos pode bloquear o cálculo de lacunas.

**Verificação prática:** oculte deliberadamente algumas mensuras conhecidas em uma cópia do projeto, interpole e compare a previsão com os valores originais. Esse procedimento de validação por retirada de dados fornece uma ideia do erro geométrico para aquele instrumento, sem transformar o método em prova histórica.

Os seis métodos acima referem-se às mensuras L e não foram alterados pela introdução do pinçamento. Para completar também P, marque **Include plucking / striking points**. A interpolação de P usa exclusivamente a reta entre as duas âncoras vizinhas em milímetros; a escolha do método de mensura continua independente. Confira as duas contagens na prévia antes de aplicar. **Clear Pluck / Strike estimates** remove as estimativas de pinçamento/ataque geradas pelo interpolador, incluindo membros vinculados, sem apagar mensuras nem medidas originais de P.

<a id="complementary"></a>
### 6.3 Estimate lengths: estimar jogos complementares

Esta função é distinta de **Interpolate**. Ela calcula mensuras de outros jogos do **mesmo registro**, supondo espaçamento geométrico uniforme entre cursos consecutivos do jogo de referência. É útil quando uma planta ou tabela fornece somente as mensuras do primeiro jogo de 8′, mas o projeto contém dois ou mais jogos.

O modelo usa a interpolação linear em comprimento entre a mensura do curso de referência e a do curso seguinte, na ordem física. Se N jogos participam localmente e j é a posição do jogo desejado:

$$L_j=L_1+\frac{j-1}{N}(L_{\text{seguinte}}-L_1).$$

Exemplo ilustrativo: se duas mensuras consecutivas do primeiro jogo são 400 e 380 mm, o segundo de dois jogos recebe 390 mm naquele curso. Para três jogos, os valores são 400, 393,33 e 386,67 mm. Na última posição, sem curso seguinte, o modelo conserva a mensura da referência. Isso não significa que o instrumento real tenha exatamente essa geometria terminal.

1. Abra **Estimate lengths** e escolha a **Reference worksheet**, preferencialmente o primeiro jogo independente e documentado.
2. Ordene os jogos participantes em **Physical order / target games**; use as setas para ajustar a sequência.
3. **Include** faz o jogo participar da multiplicidade local, mesmo quando suas mensuras não serão alteradas. **Replace** seleciona os jogos que receberão a estimativa.
4. Clique **Preview**; compare as mensuras anteriores e propostas e a coluna `j / N`.
5. Use **Replace lengths** somente se aceitar a hipótese. As mensuras de trabalho dos jogos selecionados serão substituídas; as observações documentais e identidades físicas permanecem registradas.

Não exclua da multiplicidade um jogo documental irmão apenas porque não deseja recalculá-lo. Jogos de registros diferentes, sequências físicas incompatíveis, lacunas na referência ou fronteiras de cavalete não fundamentadas são motivos de bloqueio. A referência não deve ser ela própria um jogo complementar estimado. Quando as medidas reais do segundo jogo existem e são confiáveis, prefira-as a esta hipótese.

<a id="excitation"></a>
### 6.4 Pinçamento e ataque — Pluck / Strike

Na calculadora, **Show Pluck / Strike** revela a coluna **Pluck / Strike (mm)**, imediatamente após L. P é a distância, em milímetros, **desde o apoio do lado do nut/capodastro até o ponto de pinçamento ou ataque**, medida ao longo da corda vibrante. A coluna é ocultada por padrão; o tooltip do cabeçalho recorda a convenção. Um P documental pode ser conhecido mesmo quando L falta: preserve P, deixe L em branco e não invente a mensura. Se ambas são conhecidas, a geometria admissível exige 0 < P < L. L−P e 100 × P/L (%) são resultados derivados, não medidas independentes de origem.

Os valores documentais, medidos, assumidos, interpolados e extrapolados têm proveniência. Um conflito ou datum incerto exige revisão, não média automática. O programa só propaga distâncias entre cordas de um coro quando o grupo de distância comum foi confirmado. Não cadastra pontos de tangência para clavicórdios nesta coluna; a análise de tangentes continua no Laboratório 4.

**Previsão geométrica:** a interpolação de P é linear entre as duas âncoras vizinhas na ordem física dentro do segmento. Para extrapolar, utilize o Laboratório 1 ou o perfil do Laboratório 5: regressão linear com as **duas a cinco âncoras originais consecutivas mais próximas**. Com quatro âncoras utilizam-se as quatro; com três, as três; com duas, obtém-se a reta entre elas; com apenas uma, não há extrapolação. O horizonte máximo é de cinco posições. Estimativas anteriores não se tornam âncoras documentais.

Não se extrapola automaticamente através de um cavalete dividido, de uma fronteira geométrica de excitação ou de uma presença/identidade indeterminada. A confirmação da continuidade dos saltarelos numa planta é uma avaliação construtiva, não uma autorização automática do modelo. Examine eventuais posições sem estimativa; mantenha-as desconhecidas se faltar evidência. A validação de Vater e Grimaldi favoreceu P absoluto, mas não prova linearidade espacial em todas as famílias: a ordem das cordas não é uma planta 2D. A razão P/L continua disponível em tabelas, gráficos e análise, não como grandeza de previsão.

<a id="mechanics"></a>
## 7. Fundamentos da mecânica das cordas

As equações a seguir explicam o comportamento básico do programa e os limites da interpretação. Use unidades coerentes: comprimento em metros, massa linear em kg/m, força em newtons, diâmetro em metros nas equações SI.

### 7.1 Frequência, mensura e massa linear

No modelo ideal de uma corda uniforme:

$$f=\frac{1}{2L}\sqrt{\frac{T}{\mu}},\qquad T=4\mu (fL)^2.$$

Para uma corda lisa cilíndrica de densidade $\rho$ e diâmetro $d$:

$$A_c=\frac{\pi d^2}{4},\qquad \mu=\rho A_c.$$

Uma corda mais espessa tem maior massa linear e, à mesma frequência e mensura, maior tensão. Com material e diâmetro fixos, dobrar f ou L quadruplica T. Para uma mesma frequência e mensura, a tensão varia com o quadrado do diâmetro e proporcionalmente à densidade.

Exemplo didático: uma corda lisa de 0,25 mm, densidade 8.500 kg/m³, L = 350 mm e f = 440 Hz tem aproximadamente 0,417 g/m de massa linear e 39,6 N (4,04 kgf) de tensão ideal. O resultado do catálogo real pode diferir por sua densidade e propriedades específicas.

### 7.2 fL e resistência

O produto fL (m/s) sintetiza a exigência de frequência e comprimento sobre a corda. Para corda lisa ideal, a tensão mecânica no material (stress, não a força longitudinal T) é:

$$\sigma=T/A_c=4\rho(fL)^2.$$

Dessa relação resulta que aumentar o diâmetro, mantendo material e geometria, **não reduz automaticamente a tensão mecânica específica**. A resistência à tração pode, entretanto, variar com a bitola, processo de fabricação e lote; por isso, a admissibilidade de diâmetros comerciais deve ser examinada com os dados reais do catálogo.

Se a resistência à tração (TS) for conhecida:

$$T_{\mathrm{rupt}}=\sigma_{\mathrm{rupt}} A_c,\qquad (fL)_{\mathrm{rupt}}=\sqrt{\sigma_{\mathrm{rupt}}/(4\rho)}.$$

### 7.3 Safety factor (SF) em semitons

O programa usa uma distância **assinada** ao limite nominal de ruptura, em semitons (ST):

$$SF=12\log_2\!\left(\sqrt{T/T_{\mathrm{rupt}}}\right)=6\log_2(T/T_{\mathrm{rupt}}).$$

Equivalente, no modelo liso: $SF=12\log_2[(fL)/(fL)_{\mathrm{rupt}}]$.

| SF (ST) | T / T de ruptura | Interpretação nominal |
| ---: | ---: | --- |
| −6 | 50,0% | Maior distância da ruptura |
| −4 | 63,0% | Critério mais conservador que −2 |
| −3 | 70,7% | Abaixo do limite nominal |
| −2 | 79,4% | Exemplo de limite de trabalho |
| −1 | 89,1% | Mais próximo da ruptura |
| 0 | 100% | Ruptura nominal teórica |

Um SF calculado de −3,5 respeita um limite escolhido de −2 ST; −1,8 não o respeita. SF = −2 **não significa** dividir a carga de ruptura por dois, nem representa uma margem de 2%.

Para arame de resistência conhecida, a mensura de trabalho a uma dada frequência é a mensura de ruptura multiplicada por $2^{SF_{\mathrm{limite}}/12}$. Aumentar a margem (tornar o SF mais negativo) reduz o domínio admissível. Nunca use SF 0 como meta de trabalho. A ruptura real depende de defeitos, curvaturas, terminais, corrosão, fadiga, lote e condições de ensaio.

### 7.4 Corda encapada e massa medida

Para uma corda encapada, a massa linear inclui alma e encapamento; o esforço de tração é avaliado segundo a hipótese de alma resistente. O encapamento acrescenta massa, o que permite atingir determinada altura em mensuras graves compactas sem exigir uma alma lisa maciça muito grossa. O ganho de massa não é certificação de resistência composta.

Na opção **Measured linear mass**, a massa linear total é uma observação de entrada; ela permite estimar T sem reconstruir a geometria desconhecida da hélice. O diâmetro da alma e sua resistência ainda são necessários para avaliações de stress e ruptura. Não deduza automaticamente o material do encapamento de uma massa medida.

<a id="reference"></a>
## 8. Configurações de referência e D²L

### 8.1 Wire maker, Safety limit e Reference gauge

Esses três controles são independentes. O fabricante estabelece os candidatos disponíveis e propriedades; o SF define o critério mecânico; a bitola de referência orienta o perfil teórico de diâmetros. Alterar um deles não equivale a alterar os demais.

**Reference gauge (mm)** é o diâmetro nominal teórico na nota de referência D²L. Não é uma ordem de instalar aquele diâmetro em todas as cordas. Os botões de diminuição/aumento seguem a sequência comercial do catálogo básico selecionado; a escolha efetiva por nota é calculada separadamente, considerando as políticas e séries configuradas. Nos estudos da biblioteca, pode existir uma hipótese documental de referência. Leia sua proveniência antes de adotá-la.

**Safety limit (ST)** deve ser negativo para um limite de trabalho. Um limite em branco ou uma resistência desconhecida não autoriza o programa a presumir segurança. A capacidade de selecionar um arame pode ser condicionada por uma referência prática documentada, mesmo quando a ruptura não foi verificada.

### 8.2 D²L: distribuição de diâmetros

O parâmetro D²L combina diâmetro ao quadrado com comprimento; nas unidades de apresentação, é dado em mm³. Para cordas lisas da mesma densidade, relaciona-se à massa vibrante. O modelo fornece uma progressão de diâmetros teóricos ao longo da escala, que o motor aproxima por diâmetros comerciais admissíveis.

No modelo original de Donahue, a lei aplicada é de potência em frequência, com expoente −1,41. Esquematicamente, tomando uma nota de referência r:

$$d_i=d_r\sqrt{\frac{L_r}{L_i}\left(\frac{f_i}{f_r}\right)^{-1,41}}.$$

Isso não é uma regra de tensão constante: uma progressão de D²L produz tendências de massa e tensão relacionadas à geometria e à altura.

| D²L model | Finalidade |
| --- | --- |
| **Donahue — Original (−1.41)** | Referência comum de lei de potência; útil em estudos comparativos e para confrontar resultados com um modelo simples. |
| **Refined D²L — by family / register** | Perfis ajustados por família e registro, com possíveis correções quadráticas ou segmentadas. Consulte o perfil efetivo, intervalo de calibração e quantidade de séries de treinamento quando mostrados. Fora da faixa calibrada, a continuidade pode utilizar a inclinação de Donahue. |
| **Square piano — experimental (plain)** | Hipótese refinada específica para cordas lisas de piano quadrado, a usar criticamente e comparar com medidas e materiais documentados. |
| **Constant** (quando apresentado) | Mantém o diâmetro teórico de referência, como caso de controle, sem uma progressão D²L. |

O perfil refinado não prova que determinado instrumento histórico seguiu aquela progressão. A adequação depende do instrumento, da família e do registro. Faça comparações entre perfis com o restante dos dados fixo para compreender sua influência.

### 8.3 D²L reference note

O seletor mostra a nota de referência efetiva mesmo no estado **Automatic**. Os botões `<` e `>` percorrem as notas de referência admissíveis; ao mudar a nota, o estado se torna manual imediatamente. **Automatic** restaura a escolha automática.

Use uma âncora que tenha mensura conhecida e seja compatível com o modelo de corda lisa. Em geral, uma nota de referência em uma região estável e bem documentada é preferível a uma nota desconhecida ou de transição. O motor integrado pode excluir cordas encapadas como âncoras do modelo de cordas lisas. Quando nenhuma âncora é resolvida, revise a geometria e as condições de cálculo.

Deslocar a referência mantendo o mesmo diâmetro nominal altera a normalização da curva; não é apenas mudar um rótulo. Registre tanto a nota quanto a bitola de referência em uma comparação reproduzível.

### 8.4 Retain gauge at material changes

Esta opção prioriza a continuidade de bitola nas transições de material nos caminhos de seleção em que a regra se aplica. Ajuda a evitar mudanças artificiais de diâmetro quando o solver troca latão por ferro, por exemplo. Desativá-la permite que o caminho de seleção realize uma mudança de bitola na transição, conforme as demais restrições.

Ela não congela todas as bitolas e não obriga o programa a utilizar um candidato inadmissível. Compare os resultados com a opção ligada e desligada para distinguir uma necessidade mecânica de uma preferência de progressão. Observe a série de arames, o SF e as tensões locais, não apenas a aparência da curva D²L.

<a id="catalogues"></a>
## 9. Fabricantes, catálogos e propriedades dos arames

### 9.1 Catálogos disponíveis

O seletor **Wire maker** utiliza os dados embutidos no aplicativo. Inclui Malcolm Rose, Instrument Workshop, Zuckermann (ensaios de ruptura), Vogel, Birkett, Voss, Microfil FADD, Ormiston e Mount Joy (Modern Steel), além do catálogo personalizado da worksheet, quando definido. A lista de diâmetros não é um inventário de estoque em tempo real. Alguns fabricantes têm dados para apenas um ou dois materiais; o programa não deve inventar uma bitola ou uma resistência para suprir uma lacuna.

Os materiais de núcleo da seleção ordinária são latão vermelho (*red brass*), latão amarelo (*brass*) e ferro (*iron*, categoria do catálogo). Sua ordem de preferência não deve ser confundida com uma classificação absoluta de qualidade. A densidade, a resistência e a série de arame podem variar entre fornecedores. A denominação da cor do latão não determina sozinha a composição exata do lote.

### 9.2 Wire catalogue · configured worksheet

O painel de catálogo apresenta as propriedades efetivas da configuração da worksheet. Consulte-o antes de interpretar uma troca de arame. Observe:

| Campo | Significado |
| --- | --- |
| Material / Density | Material e densidade adotada em kg/m³. |
| Diameter | Bitola comercial em mm. |
| Series | Série de arame, relevante para escolhas específicas de ferro. |
| Tensile strength (MPa) | Resistência à tração de referência; pode estar ausente. |
| Practical load (N) | Limite ou referência prática de força, quando disponível. |
| Reference / Source / Basis | Natureza do dado e fonte; diferencia ensaio, referência prática, estimativa e informação do usuário. |

Uma referência prática não é necessariamente uma força de ruptura. Um catálogo com TS ausente pode ainda permitir uma avaliação frente a uma referência prática; o SF de ruptura permanece desconhecido. Por exemplo, as séries Rose B/C fornecem referências práticas, não força de ruptura verificada. Alguns dados históricos de resistência são estimativas derivadas de referências práticas; não os trate como certificados de lote.

### 9.3 Custom wire catalogue · worksheet

Use um catálogo personalizado para arames realmente disponíveis em sua oficina, lotes ensaiados, reproduções especiais ou cenários de pesquisa com propriedades distintas. O catálogo pertence à worksheet, não substitui globalmente os catálogos embutidos.

- Copie o catálogo configurado como ponto de partida ou crie um rascunho novo.
- Use **Edit draft in table** para modificar os dados em tabela ou, se familiarizado com JSON, edite o rascunho estruturado.
- Informe nome, densidades, diâmetros, propriedades mecânicas e fontes. Preserve a estrutura e os códigos de material produzidos pelo próprio editor.
- **Preview** permite verificar o rascunho antes de aplicar. A aplicação valida os dados; erros não devem substituir a configuração anterior.
- Aplique à worksheet ativa. Para voltar a um catálogo padrão, selecione-o em **Wire maker**. Um rascunho vinculado a outra worksheet deve ser revisto ou copiado na worksheet correta antes de ser aplicado.

Exemplo de uma linha de dados, seguindo o formato apresentado pelo editor (não é um catálogo completo):

```json
{
  "diameterMm": 0.30,
  "tensileMPa": null,
  "practicalN": null,
  "source": "Fornecedor / lote a ensaiar",
  "basis": "Resistência à ruptura desconhecida"
}
```

`null` indica ausência de informação. Nunca coloque zero ou uma resistência fictícia apenas para completar a tabela. Caso exista ensaio, registre método, diâmetro medido, força de ruptura e lote; se calcular TS, use a área real da seção transversal. Se houver somente uma carga prática recomendada, registre-a como tal.

<a id="engines"></a>
## 10. Motores de cálculo e configurações avançadas

<a id="engine-choice"></a>
### 10.1 Calculation mode: Conventional e Integrated

**Conventional** calcula a progressão e a seleção de cordas lisas comerciais mediante o perfil D²L, a hierarquia de materiais, o SF e as restrições da worksheet. Construções protegidas continuam sendo avaliadas conforme a sua especificação. É uma escolha direta para muitos cravos e investigações de arame liso.

**Integrated** acrescenta mecanismos de projeto de baixos, séries comerciais alternativas, referências práticas, seleção de encapamentos e objetivos de continuidade ou tensão. Sua configuração depende da família. O motor integrado é particularmente útil quando a geometria dos graves não pode ser atendida satisfatoriamente pela simples progressão de cordas lisas. Não é necessariamente mais adequado para todo instrumento: faça comparação controlada com o convencional.

Ambos trabalham com a geometria existente. O motor integrado não prolonga automaticamente a caixa nem muda as mensuras para conseguir um resultado. A seleção de materiais/bitolas é uma busca discreta condicionada aos candidatos e às regras, não uma otimização acústica universal.

<a id="bass"></a>
### 10.2 Bass design

As opções aparecem quando o motor integrado é ativado. Algumas são condicionadas à família.

| Opção | O que faz | Quando usar |
| --- | --- | --- |
| **Automatic — by instrument family** | Seleciona a política de baixos de acordo com a família. | Primeiro ensaio sem uma regra de baixos já estabelecida. |
| **Automatic wound-bass design** | Procura uma transição e uma configuração de baixos encapados dentro das possibilidades. | Explorar instrumentos de graves encurtados. Não garante que um encapamento será escolhido. |
| **Force wound bass** | Exige encapamento até a última nota de baixo escolhida, respeitando a identidade dos cursos. | Quando a presença de baixos encapados e a fronteira são especificadas. |
| **Manual bass design** | Utiliza as configurações explícitas de construção e transição. | Quando se dispõe de uma proposta de oficina ou evidência suficientemente detalhada. |
| **Plain strings only** | Exclui a geração automática de encapamentos. | Testar a capacidade de um encordoamento liso; não apaga automaticamente construções manuais protegidas. |
| **Swedish clavichord model** | Política específica de baixos de clavicórdio. | Investigar essa hipótese de construção em um clavicórdio. |
| **Barnes clavichord model** | Política alternativa específica para clavicórdio. | Confrontar diferentes hipóteses para baixos de clavicórdio. |

Os modelos específicos são regras operacionais de projeto, não atribuições automáticas de autoria ou tradição. Confirme a adequação à escala e ao instrumento. Em cursos compartilhados, uma fronteira de encapamento não pode dividir arbitrariamente uma mesma corda física entre duas construções.

### 10.3 Catalogue series

| Série | Interpretação |
| --- | --- |
| **Automatic — by instrument family** | Resolve a série conforme família e catálogo. Em pianos com Malcolm Rose, podem ser usadas séries de ferro alternativas. |
| **Manufacturer standard series** | Mantém as séries básicas do fabricante. |
| **Malcolm Rose — Type B (iron)** | Seleciona a série de ferro B; usa suas referências disponíveis. |
| **Malcolm Rose — Type C (iron)** | Seleciona a série de ferro C. |
| **Paulello — Type 2 (iron)** | Utiliza a série de ferro Type 2, incluindo a referência PBL disponível. |

Uma série alternativa explícita substitui a parte de ferro do catálogo configurado, não todas as propriedades dos demais materiais. Um catálogo personalizado utiliza sua série própria. A seleção efetiva de série deve ser verificada nos detalhes da corda, não somente no rótulo do fabricante. PBL, referência prática Rose e TS nominal não são grandezas intercambiáveis.

<a id="advanced"></a>
### 10.4 Advanced worksheet settings

Acesse **Settings** (ou **Specialized settings…**) → **Tension and stringing** → **Advanced worksheet settings** após ativar o motor integrado. Os controles disponíveis dependem do modo de baixos; alguns ficam ocultos quando sua função já foi decidida por outra política. **Apply integrated settings** valida e aplica as alterações em conjunto. Alterar apenas um campo no formulário avançado sem aplicar não deve ser confundido com alterar o projeto.

#### Bass and wound strings — fronteira e limites

| Campo | Como e por que configurar |
| --- | --- |
| Automatic winding | Habilita a geração automática de encapamentos quando a política permite. |
| Bass boundary: search / explicit | Procura automaticamente uma fronteira ou utiliza a fronteira informada. |
| Transition: explicit / diameter | Define a forma de acionar a transição: nota explícita ou critério de diâmetro. |
| Last wound note | Última nota da região encapada. Em curso compartilhado, selecione uma fronteira que não divida a identidade física. |
| Maximum plain Ø (mm) | Referência superior de diâmetro liso para a política de transição, não limite universal de fabricação. |
| Winding type: open / close / both | Permite encapamento aberto, fechado ou ambos como candidatos. |
| Min / Max winding pitch | Delimita a geometria de passo da busca, em mm por volta. O passo aberto não pode ser menor que o diâmetro do fio de encapamento no modelo. |
| Use automatic winding grid | Permite que o motor derive a grade de candidatos conforme sua política; pode sobrepor limites manuais. Desative quando precisar controlar a grade explicitamente. |
| Automatic nominal for square piano | Permite que a política automática de piano quadrado determine uma referência nominal derivada, quando aplicável. Desative para testar um valor de referência sob seu controle. |

#### Wires and materials — candidatos de alma e encapamento

| Campo | Como e por que configurar |
| --- | --- |
| Core material | Material de alma para os encapamentos automáticos. |
| Wrap material | Material do fio de encapamento; cobre, cobre estanhado, latão, ferro, latão vermelho ou prata, conforme as opções. O material da alma e o do encapamento têm funções diferentes. |
| Wrap diameters (mm, comma-separated) | Lista de diâmetros admissíveis de encapamento, separados por vírgulas, p.ex. `0.15, 0.20, 0.25`. Use ponto decimal na lista. |
| Min core Ø / Max core Ø | Limites dos diâmetros de alma a investigar. Limites mais estreitos podem evitar candidatos de fabricação impraticáveis. |
| Allow unknown rupture strength in automatic winding | Permite candidatos de resistência desconhecida segundo a política. Serve para cenários exploratórios, não para certificar a construção. Mantenha desativado se exigir SF verificado, e revise os candidatos condicionais à referência prática. |

#### Tension and stringing — objetivos de baixos

| Campo | Finalidade |
| --- | --- |
| Target tension (kgf) | Tensão alvo usada pela política aplicável de encapamento; deve ser atingível pela geometria e candidatos. |
| Bass tension exponent | Expoente da progressão de tensão de baixos; controla a forma da tendência, não uma tensão fixa em todas as notas. Faixa validada: 0–2. |
| Bass scale ratio | Parâmetro da razão de escala usado na política de baixos derivada (1–4). É uma hipótese de projeto, não alteração direta de L na tabela. |
| Winding target: constant | Trabalha com uma meta constante de tensão no modelo de alvo aplicável. |
| Winding target: mass-law | Usa uma lei de massa/tensão dependente da escala, segundo o expoente. |
| Winding target: curve | Define alvos por pontos de uma curva musical. |
| Mass exponent | Controla a progressão da lei de massa no alvo selecionado. |
| Target curve (note:kgf, comma-separated) | Pares nota:tensão, p.ex. `GG:3.0, C:3.6, c:4.1`. Use notas válidas, valores positivos e pontos coerentes com a escala. |

Um alvo de tensão é um objetivo de seleção, não garantia de que todos os candidatos serão encontrados ou aceitos. Se não houver solução, reveja material, diâmetro de alma, encapamento, mensura e SF, em vez de aumentar indiscriminadamente a carga alvo.

#### Solver — Catalogue policy

- **auto:** resolve a política segundo a família (em geral, objetivo de carga em pianos e preferência de material em outros casos).
- **legacy:** seleção de referência que conserva a política básica do modelo, útil como controle comparativo.
- **priority:** privilegia a hierarquia dos materiais.
- **target:** considera a proximidade a um objetivo de utilização mecânica (referência prática, PBL ou ruptura nominal, conforme os dados disponíveis).
- **continuity:** privilegia a continuidade da sequência de candidatos dentro do modelo de seleção.

As políticas alteram o critério de escolha entre candidatos; não dispensam restrições de viabilidade. Alguns valores internos do motor não são controles expostos: este manual não recomenda editar o JSON ou o código para acessar parâmetros experimentais não apresentados na interface.

### 10.5 Como comparar motores corretamente

Use duas cópias do mesmo projeto, com A, L, referência D²L, SF e fabricante idênticos. Altere apenas o modo ou uma política por vez. Compare carga total, cargas por região, SF, material, diâmetros comerciais, transições e quantidade de cordas sem solução. Uma redução de tensão que resulte de omitir cordas não é uma melhoria.

<a id="table"></a>
## 11. Tabela principal e edição de cordas

### 11.1 Colunas da tabela

| Coluna | Significado |
| --- | --- |
| **Note** | Nota da linha. Clique no cabeçalho para mudar a notação. |
| **L (mm)** | Mensura de trabalho editável; uma estimativa pode ter aparência própria. |
| **Pluck / Strike (mm)** | Distância desde o nut/capodastro até o ponto de pinçamento/ataque; visível com **Show Pluck / Strike**. Pode existir sem L; a razão e a distância complementar aguardam ambas as dimensões. |
| **Ø hist.** | Diâmetro métrico documental quando disponível. Pode não descrever a mesma função construtiva do diâmetro atual. |
| **Gauge hist.** | Marcação histórica original, mesmo na ausência de conversão métrica. |
| **~Ø hist.** | Diâmetro histórico conjectural, quando uma hipótese de conversão permitida é selecionada. O til indica estimativa, não medida. |
| **Ø theor.** | Diâmetro teórico da progressão D²L; não precisa existir comercialmente. |
| **Ø wire** | Diâmetro comercial selecionado ou especificação protegida. Em cordas encapadas, examine a alma e o encapamento nos detalhes. |
| **T (kgf)** | Tensão do estado da nota, visível com **Show T / SF**. |
| **SF (ST)** | Distância assinada à ruptura nominal, quando conhecida. |
| **⋯** | Detalhes, dados documentais, diagnósticos, opções de ajuste e edição física. |

As colunas históricas são condicionadas à existência de dados. A ausência de conversão para mm não justifica omitir a marcação original: **Gauge hist.** pode existir sem **~Ø hist.**. Um traço indica falta de valor aplicável, não zero. As cores e descrições indicam materiais e estados; consulte o texto e o diagnóstico, especialmente ao comparar temas.

### 11.2 Seletor rápido de bitola comercial

Clique sobre **Ø wire** numa linha com construção calculada. O seletor permite escolher material, usar as setas para a bitola comercial anterior/seguinte e restaurar **Automatic**. O seletor leva em conta a série efetiva quando aplicável. Não avança por incrementos fixos de 0,01 mm, mas pelos diâmetros existentes no catálogo daquele material.

A escolha é uma intervenção física protegida, não uma simples edição cosmética da coluna. Ao alterar uma alma encapada, as propriedades da nova alma são recuperadas do catálogo quando disponíveis e a geometria do encapamento permanece associada; revise a nova tensão e o SF. Se a construção usar massa medida ou não for editável pelo seletor rápido, recorra ao editor físico.

**Automatic** libera a escolha manual daquela corda e devolve a seleção ao motor, incluindo a remoção de ajustes/travas relacionados quando aplicável. Uma proteção criada pelo Laboratório 5 também pode ser liberada individualmente dessa maneira. Isso pode alterar a seleção de outras cordas na progressão; reveja o conjunto.

### 11.3 Ajuste de bitola e trava de material

Nos detalhes da linha, o ajuste de gauge/offset permite deslocar a escolha dentro das possibilidades comerciais; uma trava de material restringe o núcleo desejado. São distintos da fixação explícita de uma construção física. Use ajustes locais para investigar alternativas discretas, e travas para respeitar uma especificação documental ou experimental deliberada. Não confunda travar material com garantir que exista um diâmetro admissível desse material.

### 11.4 Edit physical construction

Use este editor para especificar uma corda real: lisa, encapada aberta, encapada fechada ou de massa linear medida. Os campos incluem:

| Campo | Descrição |
| --- | --- |
| Construction | `plain`, `open`, `close`, `measured`. |
| Core material / Core Ø | Material e diâmetro da alma (mm). |
| Wrap / Wrap Ø | Material e diâmetro do fio de encapamento. |
| Open winding pitch | Passo axial da hélice aberta em mm por volta. |
| Measured mass (g/m) | Massa linear total medida, para a construção `measured`. |
| Explicit tensile strength (MPa) | Resistência da alma informada explicitamente. Em branco, utiliza o valor de catálogo quando conhecido. |

**Preview construction** calcula todos os estados associados à corda. Leia a tensão, o SF, a referência prática e o diagnóstico. **Apply protected construction** aplica a especificação à identidade física; a proteção impede que a seleção automática a substitua silenciosamente. Ela pode continuar violando o limite de trabalho: o fato de ter sido possível aplicar não significa que tenha sido aprovada para fabricar.

Em corda compartilhada, a alteração vale para todas as notas que utilizam aquela identidade física; não altera jogos independentes de outras worksheets. Mudar o material ou diâmetro pode invalidar a resistência explicitamente informada; confira o valor correspondente à nova alma. Para construções torcidas ou de encapamento parcial, use os laboratórios; esses modelos não são transferíveis como especificações ordinárias de fabricação da calculadora.

<a id="diagnostics"></a>
## 12. Diagnósticos e interpretação da carga

### 12.1 Estados de cálculo

| Estado | Significado e ação |
| --- | --- |
| Compatível / within working SF | Os dados e candidatos atendem aos critérios avaliados. Ainda exige verificação estrutural e de oficina. |
| Above working SF | SF mais próximo da ruptura do que o limite escolhido. Reveja geometria, diapasão, material ou especificação protegida. |
| Above practical reference | Ultrapassa a referência prática adotada; não confunda com a ruptura. |
| Rupture SF unknown / conditional | Resistência de ruptura não estabelecida. Pode haver avaliação prática, mas não SF verificado. |
| No admissible wire / no solution | Nenhum candidato admissível encontrado nas condições da busca. Não implica impossibilidade universal de construir a nota. |
| Indeterminate / unresolved | Falta dado geométrico, identidade, registro, propriedade ou outra condição necessária. Corrija a origem ou mantenha explicitamente desconhecido. |
| Absent | Posição confirmada como não existente. Não participa como uma corda a fabricar. |

Os diagnósticos podem oferecer botões para ir diretamente à configuração ou corda problemática. Leia a causa antes de mudar o SF ou o catálogo. Campos destacados em vermelho suave com asterisco podem indicar parâmetros ainda não estabelecidos; é possível editar e comparar a geometria mesmo antes de completar o encordoamento.

### 12.2 Tensão por estado e carga física

Tensão de uma linha é uma força longitudinal, não a massa da corda. `1 kgf = 9,80665 N`. A carga de várias cordas fisicamente distintas é a soma de suas forças longitudinais de referência. Uma corda compartilhada por várias notas não deve ser somada uma vez por nota.

O motor agrupa por identidade física. Se a mesma corda possui estados de excitação com valores diferentes, os limites inferior e superior utilizam, para essa identidade, os valores mínimo e máximo avaliáveis; depois agregam as identidades. Essa faixa é um limite de contabilização dos estados modelados, não uma simulação dinâmica de todas as combinações de tangentes, nem uma determinação da tensão de repouso de uma corda ligada.

**Carga parcial** significa que algumas identidades/estados não puderam ser contabilizados integralmente. O total conhecido não deve ser comparado como carga completa. Uma carga de 80 kgf para 40 cordas avaliadas de 45 não significa que a carga real das 45 seja 80 kgf.

### 12.3 Por que carga total não é certificação estrutural

A carga longitudinal combinada não determina sozinha forças verticais sobre cavalete e tampo, momentos, flambagem, deformações, esforços na caixa ou nos pinos. A direção de cada corda, os ângulos de quebra, os apoios, a madeira, as colagens, a umidade e o estado de conservação são relevantes. Em instrumento original, consulte avaliação material e estrutural competente antes de elevar o diapasão ou mudar o encordoamento.

<a id="historical"></a>
## 13. Biblioteca histórica e referências documentais

A biblioteca integrada contém 295 variantes documentais. Uma variante pode representar um registro, fonte ou conjunto de observações diferente para o mesmo instrumento; o número de variantes não é o número de instrumentos físicos independentes.

### 13.1 Localizar e ler uma fonte

Na área histórica, navegue pelas famílias/instrumentos, utilize a busca ou as entradas de referência e escolha a variante. Leia o nome, data, descrição, registro, tabelas, unidades, notas de qualificação e citações. Tabelas podem incluir mensuras, pontos de pinçamento/ataque, gauges, diâmetros, dados de encapamento, constantes e distribuição de bitolas por intervalos, conforme a documentação disponível.

Não confunda uma medida registrada pelo autor, uma série de cordas de restauração, um valor reconstruído, uma observação isolada ou uma hipótese de transposição. A tabela documental mantém a referência aos rótulos da fonte, mesmo quando a calculadora oferece um mapeamento operacional de oitava curta.

### 13.2 Importar para a calculadora

Use **Open stringing from library** ou a ação de abrir projeto na área **Historical Reference**. Revise a variante e confirme a substituição do projeto atual. O aplicativo organiza registros e jogos conforme as informações documentais; nem sempre existem mensuras separadas de todos os jogos. Uma hipótese complementar pode ser apropriada, mas não deve preencher silenciosamente a documentação original.

Após importar:

1. Confira a família e o registro sonoro. Confirme em **Keyboard** se o registro não estiver estabelecido.
2. Confira o diapasão e sua qualificação; use uma opção documental apenas quando pertinente.
3. Examine notas ausentes, desconhecidas, compartilhamentos e ordem física.
4. Verifique separadamente as mensuras e os pontos de pinçamento/ataque importados. Confira as origens e indicações editoriais. Aplique a interpolação de L e, opcionalmente, de P quando justificável.
5. Confira o fabricante, a bitola e nota de referência e o SF. Dados de encordoamento podem estar pendentes mesmo com uma geometria completa.

### 13.3 Gauges históricos

Marcas como números de uma série de arames não têm conversão métrica universal. Sistemas de gauge podem variar segundo época, oficina e material. O programa conserva a marcação original independentemente da possibilidade de converter.

O cabeçalho **Gauge hist.** permite selecionar a apresentação original ou as hipóteses de conversão autorizadas para aquela fonte. Quando uma hipótese é escolhida, **~Ø hist.** indica diâmetros conjecturais. Não confunda a série de gauge original, um diâmetro medido e um valor estimado a partir de uma marca.

Quando houver mais de uma série documental, confira qual está sendo exibida. Se não houver hipótese de conversão sustentada, conserve a marcação original. A seleção de arame comercial mais próximo de um diâmetro histórico, quando disponível, exige a mesma revisão de resistência e carga que qualquer outro encordoamento; não converte o arame moderno em reprodução exata do histórico. Uma conjectura documental incompatível pode ser desativada sem apagar a observação histórica.

### 13.4 Referência histórica sem substituir seu projeto

Em **Graphs** e nos controles de referência históricos associados, é possível sobrepor referências documentais a um projeto atual medido na oficina. Não é preciso abandonar esse projeto para consultar a biblioteca. Selecione família, instrumento, variante/registro e as opções disponíveis para cada referência. Compare grandezas equivalentes: uma curva de diâmetros hipotéticos não equivale a uma curva de bitolas medidas; uma carga histórica reconstruída não é uma medição direta.

O aplicativo não oferece uma inferência de diapasão absoluto por tradição construtiva como resultado certificado. A mesma geometria pode ser compatível com diferentes hipóteses de diapasão, material e regra de escala. Use o Laboratório 6 para investigar possibilidades mecânicas, e fontes independentes para justificar uma atribuição histórica.

<a id="graphs"></a>
## 14. Gráficos e comparação de instrumentos

O painel **Graphs · calculated physical states** fornece representações do encordoamento calculado e comparações com referências históricas. Use o seletor de escopo para observar uma worksheet ou o conjunto. A visualização de conjunto não significa que todos os gráficos tenham a mesma regra de agregação: alguns são estados por nota, outros somas por tecla.

### 14.1 Gráficos principais

| Grandeza | O que procurar |
| --- | --- |
| Speaking length / L | Perfil de escala, regiões encurtadas, mudanças de cavalete, lacunas e coerência geométrica. Escala logarítmica permite comparar razões de mensura. |
| Tension / T | Distribuição da tensão e transições de diâmetro/material. Não imponha tensão constante como objetivo universal. |
| fL | Proximidade às possibilidades mecânicas dos materiais e a forma da escala. |
| SF | Regiões próximas aos limites escolhidos, incluindo mudanças abruptas. |
| D²L | Tendência de massa geométrica de cordas lisas, em relação ao perfil de referência. A comparação usa a grandeza aplicável, não trata encapamentos como cordas lisas equivalentes sem qualificação. |
| Plucking / striking points | Sexto gráfico, disponível quando há pontos elegíveis. P/L (%) é a visualização inicial; alterne para P (mm) para examinar a distância absoluta. Identifique origem e segmentos; pontos com P conhecido e L ausente podem ser vistos em P (mm), nunca como P/L igual a zero. |

As opções de visualização e séries de referência dependem da grandeza. Nos gráficos de mensura, examine as referências mecânicas de comprimento de trabalho quando disponíveis; elas indicam limites sob as hipóteses atuais, não a mensura histórica correta.

### 14.2 Modos de tensão

Os gráficos permitem distinguir tensão individual por estado, agregação por worksheet/tecla e agregação em uníssono/tecla. A agregação usa identidades físicas dentro de cada grupo, evitando somar repetidamente a mesma identidade no grupo. O ponto de uma tecla pode ainda compartilhar uma corda com outra tecla; não some os pontos do gráfico de teclas para deduzir a carga física global. Para isso, utilize os resultados agregados do projeto.

### 14.3 Additional graph / Physical metrics

A tabela e o CSV de métricas físicas e a seleção de grandeza adicional permitem investigar:

| Métrica (unidade) | Interpretação |
| --- | --- |
| Wire/core diameter (mm) | Diâmetro do arame liso ou alma resistente. |
| Frequency (Hz) | Frequência sonora calculada. |
| Linear mass (g/m) | Massa por comprimento, incluindo encapamento quando modelado. |
| Vibrating mass (g) | Massa da parte vibrante. |
| Equivalent diameter at 8500 kg/m³ (mm) | Diâmetro de uma corda lisa hipotética de mesma massa linear nessa densidade; não é a bitola real. |
| Core stress (MPa) | Força por área da alma. |
| Impedance (N s/m) | Impedância característica ideal da corda, relacionada a T e massa linear; não é a resposta completa do instrumento. |
| Outer diameter (mm) | Diâmetro externo da construção encapada. |
| Winding pitch (mm) | Passo axial do encapamento. |
| Rupture fL (m/s) | fL de ruptura nominal, quando conhecido. |
| Working length ceiling (mm) | Mensura máxima de trabalho sob o SF escolhido, para a construção avaliada. |
| T / practical reference | Razão de utilização de uma referência prática; pode ser apresentada em %. |
| Combined working length ceiling (mm) | Restrição mais exigente entre os limites mecânicos disponíveis. |
| Nominal Young modulus (GPa) | Hipótese de módulo elástico, não ensaio específico do arame. |
| Flexural rigidity EI (N m², ideal plain) | Rigidez à flexão ideal de uma corda lisa. |
| Inharmonicity B (ideal plain) | Coeficiente ideal de inarmonicidade por rigidez; não é aplicável automaticamente a cordas encapadas. |
| 8th partial deviation (cents, ideal plain) | Desvio ideal do oitavo parcial em relação ao fundamental. |

Algumas grandezas só existem se a construção e suas propriedades forem conhecidas. Não complete lacunas gráficas com zero. Use a legenda, a seleção de séries e os detalhes do ponto. Abra a visualização ampliada para examinar trechos densos; use as funções de exportação de gráfico disponíveis (dados CSV e imagens vetoriais/raster, conforme o comando apresentado).

### 14.4 Comparações históricas

Os botões **+ Reference 1** e **+ Reference 2** abrem o diálogo **Historical references**; permitem até duas comparações históricas simultâneas. Escolha fontes com cobertura e unidades compatíveis, configure cada cenário de referência quando houver opções e examine a legenda. Se a comparação resultar de reconstrução de diâmetros ou de cálculo a um diapasão suposto, registre essa qualificação. Não trate lacunas na curva como ausência histórica de uma corda.

A interpretação mais útil geralmente surge da análise conjunta de L, fL, D²L, T e SF. Por exemplo, um degrau de T pode decorrer de mudança de diâmetro comercial, não de erro na mensura. Um aumento de fL com SF estável pode ser explicado por uma mudança de material.

<a id="modulation"></a>
## 15. Modulação histórica de carga (H6)

A modulação é uma ferramenta de redistribuição/redução de carga com base em referências históricas, não um sétimo laboratório. Ela parte do encordoamento nativo e procura alternativas admissíveis de bitola comercial, respeitando o material, as restrições aplicáveis e as construções protegidas. É apropriada para investigar um teto de carga comparável a uma referência histórica sem impor uma tensão constante a todas as notas.

### 15.1 Configuração

- Ative o painel de modulação na calculadora e escolha **Historical reference**: Grimaldi (A410) ou Vater (diapasão histórico), conforme disponibilizado. Essas referências constituem modelos de comparação, não limites estruturais universais.
- Em **Maximum reference load (%)**, informe um percentual inteiro de 70–120 ou use o seletor. **100%** restaura a referência. Acima de 100%, o teto permitido excede a carga de referência histórica; isso não significa necessariamente que a carga proposta a exceda, mas requer justificativa especial.
- Abra **Advanced reference options** para escolher a geometria e o mapeamento da referência para as worksheets. Confirme quais jogos correspondem a **Reference string 1** e **Reference string 2**; a correspondência não é simplesmente a ordem das abas em todos os instrumentos.

As geometrias disponíveis são:

| Opção | Uso |
| --- | --- |
| Historical reference reconstruction | Reconstrução histórica de referência fixa; bom ponto inicial para comparações reproduzíveis. |
| Commercial Rose · preferred geometry | Reconstrução dinâmica com seleção comercial Rose e geometria preferida. |
| Commercial Rose · linear / geometric geometry | Alternativas lineares e geométricas para estudar a influência da reconstrução. |
| Continuous · preferred / linear / geometric geometry (experimental) | Alternativas contínuas experimentais; úteis para comparar hipóteses analíticas, não para confundir um diâmetro contínuo com arame à venda. |

### 15.2 Preview modulation e estratégias

Clique **Preview modulation**. Se a proposta for admissível, compare:

- **Minimize gauge changes:** prioriza pequenas reduções globais de diâmetro, com controle de reduções locais adicionais.
- **Match historical load distribution:** prioriza a aproximação da distribuição regional de carga da referência, dentro do orçamento de redução disponível.

Ambas utilizam bitolas comerciais admissíveis e busca heurística; nenhuma garante ótimo global. Em **Advanced analysis**, examine carga original, carga de referência, teto, carga proposta, número de bitolas alteradas, redução máxima/média, quantidade de diâmetros distintos e diferenças regionais. Uma diferença regional em pontos percentuais não é o mesmo que uma diferença de kgf.

### 15.3 Aplicar, desfazer e interpretar bloqueios

**Apply modulation** somente deve ser utilizado após revisar a prévia. Uma proposta bloqueada ou inviável não pode ser tornada admissível por ignorar a mensagem. **Restore original stringing** restaura o encordoamento nativo; ocultar a modulação aplicada também requer confirmação de restauração. Mudar as configurações de prévia não substitui automaticamente uma modulação que já esteja aplicada. Uma alteração relevante no projeto invalida a sessão ou exige nova prévia.

O modelo pode bloquear casos fora de seu escopo, como mapeamento incompatível de jogos/identidades, referências incompletas, limites de SF divergentes entre worksheets, cursos ligados não suportados, ausência de candidatos ou carga fixa já superior ao teto. Revise as causas indicadas. Não libere uma construção protegida sem razão documental ou construtiva apenas para conseguir reduzir a carga.

O sexto laboratório não inclui H6 em cada hipótese de sua varredura: ele recalcula o encordoamento de base e preserva a sessão H6 do projeto. Portanto, não compare o mapa de carga do Laboratório 6 diretamente a uma carga modulada sem considerar essa diferença.

<a id="materials"></a>
## 16. Materials: planejamento de fabricação e compra

A área **Materials · fabrication planning** calcula quantidades a partir das identidades físicas e das construções efetivamente avaliadas. Seu objetivo é converter um encordoamento num plano de corte e aquisição. Comprimento vibrante, comprimento de corte e comprimento de compra são grandezas distintas.

### 16.1 Escopo e agrupamento

Selecione todas as worksheets ou a worksheet pertinente; quando disponível, agrupe por material/diâmetro ou por worksheet. A tabela distingue alma e encapamento, materiais, diâmetros, série/catálogo e número de cordas. Construções manuais protegidas podem aparecer separadas, especialmente quando sua origem/propriedades exigem identificação própria. Não considere esse agrupamento um erro ou material adicional sem conferir a identidade física.

### 16.2 Margens de fabricação

| Parâmetro | Finalidade |
| --- | --- |
| Core allowance / extra cut (mm) | Comprimento adicional da alma para trechos não vibrantes, fixação, laços, enrolamento em cravelhas e manuseio. |
| Winding allowance (mm) | Comprimento axial adicional a encapar, se houver encapamento além da mensura útil. |
| Winding lead wire (mm) | Fio adicional para iniciar e terminar o encapamento. |
| Purchase reserve (%) | Reserva de aquisição para perdas, ensaios e substituições; não aumenta cada corte. |

Preencha os valores com base nas dimensões e práticas reais da oficina. Um campo em branco indica informação desconhecida; use zero somente quando o adicional for de fato zero. As margens de compra não alteram a tensão nem a mensura vibrante. Clique **Apply fabrication assumptions** para validar as entradas e calcular as quantidades.

### 16.3 Overrides por corda física

Em **Advanced manufacturing options → Per-string cut overrides · physical ID**, podem ser informados cortes específicos, úteis quando o comprimento não vibrante varia fortemente de nota para nota. Exemplo de formato mostrado pelo programa:

```json
{
  "s-123": {"coreCutMm": 900, "woundAxialMm": 400}
}
```

Substitua `s-123` pela identidade real da corda. O primeiro valor é o corte de alma em mm, o segundo o comprimento axial encapado em mm. O comprimento axial não pode exceder o corte da alma e as restrições geométricas devem ser respeitadas. A configuração é validada antes de substituir as margens anteriores.

### 16.4 Tabelas e exportações

**Detailed material quantities** apresenta mínimos, cortes, compra em metros e massa de compra em gramas. **Physical cut list** fornece identidade, worksheet, notas associadas, tipo de construção, mensura máxima, corte de alma, extensão encapada, comprimento de fio de encapamento e diagnóstico. Em cursos compartilhados, use a identidade e a mensura máxima em vez de fabricar uma corda por linha musical.

Para uma corda encapada, o comprimento do fio de enrolamento é maior que o comprimento axial: a hélice percorre várias voltas em torno da alma. Uma massa linear medida sem geometria de encapamento conhecida pode permitir cálculo de tensão, mas não estimativa completa da quantidade de fio de encapamento. O sistema indica as quantidades desconhecidas e omissões; o subtotal conhecido não equivale à compra integral.

Exporte a lista de compra e a lista de corte quando disponíveis. Confirme na bancada as dimensões não vibrantes e as margens antes de cortar arames. Um plano de materiais com avisos mecânicos não constitui autorização de fabricação.

<a id="labs"></a>
## 17. Laboratórios: funcionamento comum

Os seis laboratórios oferecem espaços de investigação complementares. São apropriados para testar hipóteses antes de alterar o projeto. Abra **Laboratories** e expanda o painel desejado. A maioria trabalha com uma cópia do estado atual ou com entradas independentes; mudar uma entrada do laboratório não é, por si só, editar a worksheet.

### 17.1 Escolher a ferramenta correta

| Problema | O que se mantém | O que se investiga |
| --- | --- | --- |
| Lacuna numa escala existente (Interpolate) | Âmbito, âncoras e geometria conhecida | Mensuras faltantes; opcionalmente P em mm por interpolação linear. |
| Mensuras de jogos complementares | Geometria de um jogo de referência | Espaçamento entre cursos de jogos do mesmo registro. |
| Laboratório 1 | Geometria preservada e restrições de construção | Novas notas, reconstrução ou redução do âmbito; estimativa opcional de P para novas posições. |
| Laboratório 2 | Frequência, mensura e parâmetros especificados | Encapamento, massa e tensão, inclusive projeto inverso. |
| Laboratório 3 | Estado sonoro comum | Alternativas de construção física. |
| Laboratório 4 | Corda e geometria axial escolhidas | Resposta ideal à tangente e contato com hélice. |
| Laboratório 5 | Proporções geométricas e, por padrão, construções | Redimensionamento do instrumento para outro diapasão. |
| Laboratório 6 | Mensuras e identidades físicas | Faixa de diapasões e bitolas comerciais com recálculo do encordoamento. |

### 17.2 Prévia, aplicação e atualização

Uma prévia geométrica ou mecânica deve ser reavaliada quando os dados de origem mudam. **Refresh project**, **Refresh project / controls**, **Reload source** e **Copy selected state** atualizam a referência conforme o laboratório. Após editar entradas, execute novamente o cálculo. Uma prévia antiga não deve ser aplicada a outro instrumento, outra identidade física ou outra geometria.

Apenas comandos explícitos de aplicação modificam o projeto. Alguns experimentos são exclusivamente analíticos. Um resultado exportado do laboratório pode registrar uma hipótese incompatível; exportar não é aprovar. Use JSON do projeto para guardar estados de trabalho e os arquivos de laboratório para guardar estudos independentes.

<a id="lab1"></a>
## 18. Laboratório 1 — Scale extension and chromatic reconstruction

Este laboratório resolve um problema geométrico: modificar o âmbito sem simplesmente extrapolar uma progressão cromática ideal. É útil para projetar uma extensão grave ou aguda, transformar uma oitava curta em região cromática ou reduzir um instrumento de referência para outra encomenda.

### 18.1 Política de encordoamento: Stringing

Escolha antes de avaliar as consequências mecânicas:

| Política | Consequência |
| --- | --- |
| **Recalculate stringing (default)** | Recalcula a distribuição automática na nova geometria, conservando as travas manuais aplicáveis. Útil para um novo projeto integral. |
| **Preserve existing constructions** | Cria proteções ordinárias para cordas físicas inalteradas e calculáveis nas worksheets modificadas. Posições novas ou reconstruídas são calculadas normalmente. Útil quando se quer conservar o encordoamento existente. |
| **Preserve stringing and original D²L reference** | Usa a referência D²L original exata num cálculo temporário; protege construções existentes e recém-calculadas. Mantém as configurações nominais originais. Pode ser útil em extensões sucessivas que não devem mudar a normalização. Uma referência indisponível ou uma nova construção não resolvida bloqueia a aplicação. |

A última política não significa que a referência continua sendo apropriada após toda alteração possível de projeto; alterações relevantes invalidam a continuidade dessa hipótese. Use o modo padrão para estudar o efeito de recalcular o conjunto, e os modos de preservação para isolar o efeito de acrescentar ou remapear cursos.

### 18.2 Bass extension e Treble extension

1. Em **Operation**, escolha **Bass extension** (graves) ou **Treble extension** (agudos).
2. Em **Scope**, escolha **Current worksheet** ou **All worksheets**. O modo global acrescenta o mesmo número de posições terminais a cada worksheet, podendo resultar em notas extremas diferentes se os âmbitos iniciais diferirem.
3. Use **Extend to note** e as setas para definir a nota extrema de destino. A quantidade de notas é apresentada.
4. Informe **Maximum new length (mm)** e, se necessário, **Final length (mm)**. O máximo é uma restrição dimensional; a mensura final é um alvo explícito para a nova extremidade. Não confunda os dois campos.
5. Abra **Advanced terminal geometry / divided bridges** se houver restrições adicionais.
6. Se desejar estimar também o pinçamento/ataque das novas notas, marque **Extrapolate plucking / striking points** e confira o limite de posições (§ 18.7). Clique **Preview extension**, compare as alternativas geométricas e selecione uma compatível com a construção pretendida.
7. Clique **Evaluate mechanical consequences** para calcular o encordoamento da proposta sem aplicá-la. Revise cargas, SF e novas cordas.
8. **Apply selected geometry** modifica o projeto somente após a validação da proposta.

#### Parâmetros de geometria terminal

| Campo | Quando usar |
| --- | --- |
| Local observations (blank = automatic) | Delimita a quantidade de observações terminais consideradas, quando uma tendência local é mais representativa que o conjunto. Em branco, permite a seleção automática. |
| Terminal fit: Automatic | Escolhe o tratamento terminal padrão. Use como ponto de partida. |
| Terminal fit: Linear | Investiga tendência terminal linear. Útil em escalas cuja evolução local em comprimento se aproxima de uma reta. |
| Terminal fit: Shortening | Investiga comportamento de encurtamento terminal. Útil quando a geometria grave já se afasta da progressão ideal. |
| Minimum new length (mm) | Restrição inferior de mensura para o novo trecho. |
| Maximum divided bridges (0–3) | Número máximo de divisões adicionais admissíveis. Não é a obrigação de criar todos os cavaletes permitidos. |
| Manual partition (principal, independent…) | Define uma repartição explícita de novas cordas entre segmentos/cavaletes, se desejado; utilize a ordem e formato indicados pelo campo. A soma das quantidades deve corresponder à extensão. |
| Independent worksheet dimensions | Em extensões globais, permite limites distintos por worksheet; campos em branco herdam os limites comuns. |

As alternativas podem incluir extrapolação da tendência, redistribuição compacta e soluções com cavaletes divididos, conforme os dados e as restrições. Compare todas as candidatas, não apenas a preferida. Uma geometria marcada como compatível atende ao modelo geométrico; isso não garante que suas cordas atendam ao SF.

Quando forem oferecidas opções de refinamento manual da candidata, use-as para ajustar mensuras dentro das restrições; gere novamente a avaliação mecânica. Não use o refinamento para ignorar uma fronteira de cavalete ou inverter inadvertidamente a sequência construtiva.

**Exemplo ilustrativo:** um instrumento termina em AA e deve chegar a FF, com mensura final não superior a 2.195 mm. Indique FF como destino e use 2.195 mm no limite máximo. Se desejar exatamente essa mensura na extremidade, informe-a também como final. Compare a solução que continua o cavalete principal com as alternativas compactas/divididas. O valor informado é uma restrição de projeto; não é medição do FF histórico.

### 18.3 Chromatic reconstruction

A reconstrução cromática permite redistribuir uma região existente de baixos e inserir os cromatismos faltantes. É diferente de simplesmente marcar teclas ausentes como presentes e interpolar; pode remapear mensuras existentes para novas notas de maneira construtivamente coerente.

- **Target lowest note:** nota mais grave do âmbito cromático desejado.
- **Target highest note / immutable join:** nota de junção que delimita a região a reconstruir; sua mensura deve estar confirmada e a geometria preservada.
- **Original bass string order (before join) → Edit:** liste cada curso grave confirmado anterior à junção, uma única vez, em ordem física. Verifique o mapeamento de oitava curta e as mensuras.
- **Minimum bass length**, **Maximum bass length** e **Final bass-edge length:** limites e alvo da região reconstruída.

Use **Preview design** para gerar candidatas. Compare o remapeamento das mensuras existentes, as novas mensuras, o comprimento da extremidade, os pontos de divisão e os diagnósticos. O modelo pode aproveitar uma mensura originalmente pertencente a uma nota grave para uma nota diferente da nova sequência. Isso é uma decisão geométrica explícita, não erro de associação musical.

O programa exige que as posições graves desconhecidas sejam resolvidas, que as mensuras de origem existam e que a ordem dos cursos esteja estabelecida. Não use uma ordem cromática fictícia para satisfazer o formulário. Em projetos com várias worksheets, a reconstrução conjunta pode exigir que cada uma tenha sua proposta compatível; quando o modo conjunto se aplica, as mudanças são aplicadas em conjunto ou nenhuma é aplicada.

### 18.4 Reduce compass

Selecione **Reduce compass**, informe o novo limite inferior e superior dentro do âmbito existente, gere a prévia e avalie as consequências. As posições removidas desaparecem do projeto de trabalho; as restantes preservam suas identidades e mensuras. Uma construção protegida que seria integralmente removida pode bloquear a operação: libere-a deliberadamente somente se a redução for de fato desejada. A redução não é o mesmo que confirmar que uma nota nunca existiu historicamente.

### 18.5 Dois jogos de 8′ e cavalete físico comum

Quando elegível, **Bridge arrangement** permite **Independent worksheets** ou **Two 8′ games — shared physical bridge**. Em **Construction reference (Game 1)**, escolha o jogo que orientará a construção. O outro jogo conserva identidades independentes e suas mensuras teóricas requerem verificação física.

Ao utilizar cavaletes divididos, escolha a associação dos segmentos dos dois jogos aos cavaletes físicos comuns. A interface informa o número de novas cordas por cavalete e jogo. **Last applied shared bridge assignment** apresenta o registro da distribuição aplicada. O modelo não desenha coordenadas reais de cavalete nem garante que todas as cordas caberão no tampo; a disposição, espaçamento, ângulos, pinçamento e estrutura precisam ser projetados fisicamente.

### 18.6 Aplicar ou cancelar

Use **Cancel preview** para descartar propostas; **Refresh project / controls** quando a origem mudar; **Undo last application** para desfazer a última aplicação enquanto permitido. Sempre exporte um JSON antes de uma reconstrução extensa. Quando o objetivo for apenas completar mensuras faltantes sem alterar o âmbito, retorne ao interpolador comum.

### 18.7 Extrapolate plucking / striking points

A opção **Extrapolate plucking / striking points** (Extrapolar pontos de pinçamento / ataque) fica no painel do Laboratório 1 para extensão grave/aguda e reconstrução cromática. Começa desmarcada; não modifica o resultado de mensura quando desativada. Não se aplica à redução do âmbito nem ao clavicórdio.

- **Limit (0–5 positions; blank = up to 5):** horizonte máximo de previsão de P além da âncora terminal mais próxima. Zero impede extrapolação terminal; em branco, permite as novas posições elegíveis até cinco. Não é o limite de mensura (mm) e tampouco limita a extensão de L.
- **Also interpolate new interior points linearly:** na reconstrução cromática, permite preencher novas posições interiores entre âncoras elegíveis; a estimativa é feita por interpolação linear. Não é necessário extrapolar para recuperar uma lacuna interior.
- A extrapolação é uma regressão linear em **P (mm)** das 2–5 âncoras originais consecutivas mais próximas do lado pertinente. Com cinco disponíveis, usa cinco; com quatro, usa quatro; com três, usa três; com duas, usa duas. Uma única âncora não basta.

Ao avaliar cada geometria, a prévia apresenta as novas posições, L, P, P/L e informação sobre o método ou motivo de omissão. O número de âncoras da regressão identifica a opção efetivamente usada. As mensuras são calculadas pelos métodos de geometria existentes do laboratório, separadamente; a razão P/L é informativa. Uma candidata de cavalete dividido pode não ter âncoras de excitação no novo segmento; nesse caso, P permanece desconhecido. Nenhum ponto existente é sobrescrito. A aplicação com cobertura parcial exige confirmação.

**Exemplo:** para Grimaldi, estender até FF com a mensura de FF fixada num limite pode gerar alternativas de cavalete contínuo ou dividido. O P em mm segue a tendência local somente se o segmento for elegível; não force o nut a acompanhar a mudança de L. Se a continuidade da linha de saltarelos através de uma divisão for estabelecida na planta, compare-a geometricamente fora da hipótese automática atual. O gráfico ordinal não equivale a coordenadas reais do nut/cavalete.

<a id="lab2"></a>
## 19. Laboratório 2 — Wound string design

Este laboratório analisa uma construção individual ou resolve o problema inverso: encontrar o passo de encapamento necessário para atingir uma tensão alvo, dentro de uma geometria idealizada. Não substitui a seleção automática de baixos de toda a worksheet.

### 19.1 Origem dos dados

Escolha a fonte dos dados de acordo com a investigação:

- Entrada manual: defina uma corda hipotética, independentemente do projeto.
- Corda do projeto: selecione o estado calculado em **Copy calculated state** / seleção de corda e clique **Copy selected state**. Os valores são copiados como entradas editáveis; nada é alterado na worksheet.
- Exemplo documental: em **Catalogue wire selection**, o caso **Broadwood 1793 restoration case** permite carregar observações de Broadwood n.º 2433 (1793), conforme Strange (2010), pp. 18–19, 25. Trata-se de restauração e remanescentes, com densidades nominais e referência A415, não de um encordoamento original completo. Resistência e liga não são presumidas.

Para utilizar um arame comercial como alma, escolha **Laboratory catalogue**, material e **Laboratory commercial core**; clique **Load laboratory catalogue wire**. O programa copia densidade, bitola e resistência quando conhecida. Se o catálogo configurado mudar, selecione novamente. Carregar propriedades não altera o projeto nem significa que o arame está em estoque.

### 19.2 Mode e Construction

**Analysis** resolve a mecânica para uma especificação fornecida. **Design — target tension** procura o passo necessário para atingir T alvo em newtons. Para analisar uma construção, escolha:

| Construction | Modelo |
| --- | --- |
| Plain | Corda lisa de alma cilíndrica. |
| Open-wound | Hélice com passo axial aberto, maior que o diâmetro do fio de encapamento. |
| Close-wound | Hélice ideal de espiras próximas, passo nominal igual ao diâmetro do fio. |
| Measured linear mass | Massa linear total conhecida, mesmo quando a hélice não pode ser reconstruída. |

No modo de projeto inverso, a solução é uma construção encapada aberta ou fechada, conforme a tensão alvo. Uma tensão alvo abaixo do limite ideal de massa do encapamento ou acima da construção fechada não possui solução para os parâmetros escolhidos.

### 19.3 Entradas físicas

| Campo | Unidade e significado |
| --- | --- |
| Speaking length | mm, comprimento vibrante. |
| Frequency | Hz, frequência efetiva da corda. |
| Frequency input | Direct frequency ou Note and reference pitch. |
| Sounding note / Laboratory A | Nota sonora e A do laboratório. Clique **Set laboratory frequency** após escolher; a altura deve corresponder à corda efetivamente sonora, inclusive oitava de registro. |
| Core material | Identificação do material da alma, ou desconhecido. |
| Core Ø | mm, diâmetro da alma resistente. |
| Core density | kg/m³, densidade da alma. Pode ser hipótese informada. |
| Young modulus hypothesis | GPa, módulo elástico hipotético, necessário para rigidez e resposta axial; pode ficar em branco se não conhecido. |
| Winding material / Wrap density | Identificação e densidade do fio de encapamento em kg/m³. |
| Winding diameter | mm, diâmetro do fio de encapamento, não diâmetro externo da corda. |
| Winding pitch | mm/turn, avanço axial por volta completa. Para encapamento fechado, o modelo resolve o passo nominal. |
| Unwound left / right | mm, comprimentos vibrantes sem encapamento nas extremidades. Use zero para encapamento uniforme integral. |
| Total free length | mm, comprimento axial livre total que contribui para elasticidade, incluindo trechos não vibrantes pertinentes; deve ser pelo menos L. |
| Measured total mass | g/m, massa linear da construção medida. |
| Known core TS | MPa, resistência da alma conhecida. Se não houver dado, deixe vazio. |
| Conditional working SF | ST, limite negativo para avaliação condicional da alma. |
| Target tension | N, alvo no modo Design; converta kgf multiplicando por 9,80665. |

Os controles aparecem conforme o modo e a construção. **Edit string properties**, **Advanced core properties** e **Partial winding and advanced options** permitem revisar propriedades e hipóteses que não precisam ser mostradas em todos os ensaios. Alterar o material, densidade ou bitola pode limpar TS, pois a resistência anterior pode não pertencer à nova alma.

### 19.4 Modelo de encapamento uniforme

Se $d_c$ é o diâmetro da alma, $d_w$ o do encapamento e $p$ o passo axial, a razão ideal entre comprimento de fio da hélice e comprimento axial é:

$$q=\sqrt{1+\left[\frac{\pi(d_c+d_w)}{p}\right]^2}.$$

A massa linear total uniforme é a soma da massa linear de alma com a massa linear do fio de encapamento multiplicada por q. A tensão deriva da massa total e do fL. Reduzir o passo aumenta a quantidade de fio por unidade axial e, consequentemente, a tensão necessária para o mesmo fL.

O diâmetro externo ideal é $d_c+2d_w$. Não há modelagem completa de achatamento das espiras, interação entre fios, aderência, defeitos de fabricação ou contato irregular. A estimativa de rigidez axial considera a alma resistente, não certifica a ruptura composta.

### 19.5 Encapamento parcial

Se **Unwound left** ou **Unwound right** for positivo, o laboratório usa um modelo de trechos de massas lineares diferentes para determinar a frequência fundamental e os parciais ideais. A soma dos trechos não encapados deve ser menor que L. O cálculo do fundamental não é simplesmente substituir a massa linear pela média ponderada em todas as circunstâncias: a distribuição axial de massa também importa.

Examine a tensão do modelo segmentado, a comparação com a aproximação por massa média e os desvios de parciais. O resultado pode ser especialmente relevante para cordas cujo encapamento não cobre toda a região vibrante. **Encapamento parcial permanece um modelo de laboratório**, sem transferência direta para o motor ordinário da calculadora.

### 19.6 Projeto inverso e análise dos resultados

Clique **Run independent laboratory**. Observe T (kgf), stress da alma (MPa), passo, diâmetro externo, massa linear média, SF condicional, rigidez axial e estimativas de fabricação, conforme o caso. Em modo de projeto, uma solução encapada fechada representa o limite superior ideal de massa para aquela alma e aquele fio; uma aberta aproxima o alvo pela variação do passo. Se o alvo não for atingível, escolha outra combinação de alma/encapamento ou outra mensura, justificadamente.

**Manufacturing allowances** contém margens próprias de alma, extensão axial, fio inicial/final e reserva. **Copy project fabrication assumptions** copia as margens de oficina vigentes. Uma margem vazia não é zero. A quantidade de fio de encapamento depende da hélice e do trecho axial a encapar, e a reserva se aplica à compra.

### 19.7 Transferir uma construção para a worksheet

A transferência requer uma corda física selecionada do projeto atual, especificação suportada e prévia válida. Use **Transfer to worksheet**:

1. Escolha a construção resultante em **Construction to transfer**.
2. Clique **Preview transfer to selected physical string**.
3. Confira todos os estados associados à corda, sua compatibilidade, geometria e propriedades.
4. Marque **Confirm replacement of the physical construction** e clique **Apply protected laboratory construction** somente se a proposta for admissível.

A construção aplicada torna-se protegida. Corda torcida, encapamento parcial e resultados incompatíveis ou sem dados necessários não podem ser tratados como transferências ordinárias aprovadas. Use **Export laboratory JSON** para conservar o experimento, mesmo quando não for apropriado aplicar a construção.

<a id="lab3"></a>
## 20. Laboratório 3 — String construction comparison

O laboratório compara cordas alternativas no mesmo estado sonoro (mesma mensura e frequência). É útil para estudar o efeito de substituir uma corda lisa por uma torcida ou encapada, sem confundir mudança de construção com mudança de escala.

### 20.1 Entradas comuns e independentes

Use a seleção de fonte e os parâmetros físicos descritos no Laboratório 2. A comparação exige uma construção encapada aberta ou fechada como alternativa à corda lisa. Defina L, f, material, densidade e diâmetro de referência, além da geometria da alternativa encapada.

Em **Advanced comparison options**, estão disponíveis hipóteses específicas:

| Campo | Finalidade |
| --- | --- |
| Twined equivalent-mass hypothesis | Seleciona um fator de diâmetro equivalente empírico ou personalizado para a corda torcida. |
| 70/30 · 1.40 | Hipótese de fator 1,40 associada ao latão amarelo no modelo. |
| 85/15 · 1.48 | Hipótese de fator 1,48 associada ao latão vermelho no modelo. |
| 90/10 · 1.50 | Hipótese de fator 1,50 associada ao latão vermelho no modelo. |
| Custom factor | Permite informar fator independente, respeitando os limites do modelo. |
| Twined equivalent diameter factor | Multiplicador de diâmetro equivalente associado à massa; não significa que a corda torcida seja um cilindro maciço daquele diâmetro. |
| Twined axial efficiency factor | Fator de eficiência axial, positivo e não superior a 1, para representar a redução hipotética de rigidez. |
| Twined constituent Ø (mm; blank = same) | Diâmetro individual dos constituintes da torcida; em branco, usa o diâmetro de referência. |
| Wound core Ø (mm; blank = same) | Permite comparar uma alma de diâmetro diferente na alternativa encapada. |

As hipóteses empíricas são associadas no programa a fatores de Bavington. Não verificam a composição química do arame nem certificam sua resistência. Se o material escolhido não for coerente com a hipótese de liga, a comparação pode ser bloqueada; não contorne a validação sem justificar uma hipótese personalizada.

### 20.2 Como interpretar a comparação

Para a construção torcida, o modelo usa um diâmetro equivalente de massa $d_{eq}=k d$, de modo que a massa linear corresponde a $k^2$ vezes a de um constituinte, sob a hipótese adotada. A rigidez axial considera dois constituintes e um fator de eficiência. A resistência composta e o comportamento de contato entre fios não são certificados.

Compare as alternativas quanto a:

- Tensão e massa linear: mostram como a massa adicional altera a força necessária no mesmo estado sonoro.
- Rigidez axial e complacência: orientam a investigação da sensibilidade a deslocamentos, incluindo o caso de tangentes.
- Stress de alma, diâmetro externo e equivalente: ajudam a distinguir seção resistente, envelope físico e massa equivalente.
- Desvios de parciais e hipóteses de encapamento parcial: não confundir com previsão completa de timbre.
- Corte e compra de alma/encapamento: compare a fabricação quando os parâmetros pertinentes forem conhecidos.

Ao variar diâmetros das alternativas, registre se a comparação usa o mesmo diâmetro de constituinte/alma ou tenta obter massa/tensão semelhante. São experimentos diferentes. O melhor compromisso depende do instrumento, estabilidade mecânica, elasticidade e espaço físico, e precisa de verificação acústica e construtiva.

### 20.3 Exportação e aplicação

**Export laboratory JSON** guarda os resultados. A transferência validada pode oferecer a alternativa lisa ou encapada suportada, mediante seleção e confirmação da corda física. A alternativa torcida permanece somente no laboratório. O fato de a interface permitir escolhê-la para análise de transferência não significa que possa ser aplicada; o modelo deve rejeitar construções não suportadas.

<a id="lab4"></a>
## 21. Laboratório 4 — Clavichord tangent analysis

A tangente de um clavicórdio define a extremidade vibrante e desloca a corda durante a execução. O laboratório investiga a resposta axial ideal e um diagnóstico geométrico aproximado de contato com encapamento. É uma ferramenta por corda; não calcula diretamente a força do dedo, o mecanismo completo da tecla ou a sensação de toque.

### 21.1 Escolher a fonte de análise

**Tangent analysis source** pode utilizar:

- **Current editable inputs:** os valores de corda introduzidos ou copiados.
- **Latest wound analysis:** a última análise encapada válida executada no laboratório.
- **Latest twined comparison:** a alternativa torcida da última comparação válida.

Execute primeiro o laboratório de origem quando escolher uma análise anterior. Se o projeto ou as entradas forem alterados, confira se a referência ainda corresponde ao estado desejado.

### 21.2 Geometria e parâmetros

| Campo | Como usar |
| --- | --- |
| Speaking length (mm) | Trecho sonoro à direita da tangente, no modelo de dois vãos. |
| Tangent left span (mm) | Distância inicial do lado não sonoro modelado. Deve ser positiva. |
| Tangent lift (mm) | Deslocamento transversal ideal da tangente, não deslocamento da frente da tecla. |
| Tangent axial geometry | **Specified free length** utiliza o comprimento livre total informado; **Fixed supports · sum of spans** adota a soma dos vãos como comprimento livre. |
| Total free length (mm) | No modo especificado, precisa comportar os dois vãos. |
| Young modulus / EA | Rigidez axial necessária para estimar a mudança de tensão. Sem propriedade suficiente, a resposta pode permanecer desconhecida. |
| Tangent width (mm) | Largura axial considerada no diagnóstico de contato. |
| Tangent contact location | **Unknown**, **On plain core** ou **On winding**; escolha segundo a posição real de contato. |

O deslocamento transversal h aumenta o percurso geométrico de dois vãos inicialmente de comprimento a e b:

$$\Delta l=\sqrt{a^2+h^2}+\sqrt{b^2+h^2}-a-b.$$

Com comprimento axial livre $l_0$ e rigidez EA, a aproximação elástica estima $\Delta T=EA\Delta l/l_0$. A força transversal ideal deriva da tensão e da inclinação dos vãos. No modelo de massa uniforme, a alteração de frequência considera a mudança de tensão e o novo comprimento vibrante; o resultado em cents é uma estimativa ideal. No encapamento parcial, o laboratório não estende automaticamente essa fórmula de altura ao modelo segmentado e pode omitir o desvio tonal.

### 21.3 Resposta de toque e contato

Clique **Run independent laboratory** e compare diferentes valores pequenos de levantamento, por exemplo 0,2, 0,5 e 1,0 mm, mantendo as demais hipóteses iguais. Observe extensão, aumento de tensão, força transversal e desvio tonal quando disponíveis. São resultados por corda e sob hipóteses elásticas ideais. O efeito mecânico real depende também de alavancas, geometria de tecla, movimento da tangente, apoios e atrito.

Em **Tangent contact with winding**, o diagnóstico utiliza uma aproximação do espaço axial entre espiras. Quando a tangente é mais estreita que o vão aproximado, existe um aviso de risco de contato. **Check contact** ou **Scan open-wound physical strings**, conforme a apresentação, permitem avaliar uma construção individual ou examinar as cordas abertas do projeto por identidade física. Uma ausência de aviso significa apenas que o critério geométrico simplificado não sinalizou aquele caso; não garante contato firme nem ausência de dano.

Não use o diagnóstico de contato quando desconhecer o local real de contato como se o programa o tivesse inferido. Confirme na oficina a posição da tangente, as espiras, diâmetro e estabilidade do encapamento, principalmente em instrumentos com cordas compartilhadas. O laboratório é analítico e não altera tangentes ou mensuras do projeto.

<a id="lab5"></a>
## 22. Laboratório 5 — Pitch & Scaling Adaptation

Este laboratório estuda como adaptar a geometria do instrumento para outro diapasão preservando a relação frequência–mensura e, por padrão, as construções físicas de referência. Distingue-se do Laboratório 6, que mantém as mensuras e recalcula encordoamentos.

### 22.1 Princípio geométrico

Se a frequência de referência do projeto é $A_r$ e o novo diapasão é $A_t$, o fator ideal de adaptação é:

$$k=A_r/A_t,\qquad L_t=kL_r,\qquad P_t=kP_r.$$

P representa a distância absoluta desde o apoio do lado do nut/capodastro até o ponto de pinçamento ou ataque, medida ao longo da corda vibrante; o laboratório também apresenta $L-P$ e $P/L$ quando L e P forem conhecidos e admissíveis. A transformação proporcional conjunta multiplica cada dimensão conhecida pelo mesmo fator k; a razão P/L permanece constante sob uma homotetia ideal. Isso é distinto da interpolação ou extrapolação de medidas ausentes, que usa somente P (mm).

Exemplo: de A415,3 para A440, $k=0,9438636...$. Uma mensura de 350 mm se torna aproximadamente 330,35 mm. Um ponto de pinçamento de 35 mm se torna 33,04 mm, conservando P/L = 10%. Se a construção física e a referência forem mantidas, fL e a tensão ideal permanecem invariantes entre o estado na referência e o estado adaptado. O estado na referência pode não coincidir com a tensão atual se A_r for escolhido de outra forma.

A redução ideal não equivale a uma planta completa. Não redimensiona automaticamente caixa, cavaletes reais, ação, tampo, teclado ou espaços de fabricação. O construtor precisa incorporar as mensuras e os pinçamentos propostos à geometria real.

### 22.2 Escolher Reference e Target pitch

Abra o laboratório e use **Refresh project** para capturar o projeto atual quando necessário. O cabeçalho apresenta o diapasão atual e o limite de trabalho calculável.

| Reference | Efeito e uso |
| --- | --- |
| **Current pitch** | Usa o A atual como referência. Apropriado para conservar a exigência mecânica ideal de um encordoamento existente ao mudar o diapasão. |
| **Working ceiling** | Usa o limite de trabalho calculado das construções atuais, condicionado ao SF e à cobertura necessária. Permite projetar uma escala a partir da capacidade mecânica considerada. Não representa uma frequência histórica. |
| **Custom pitch** | Permite informar um A de referência explícito, útil para hipóteses documentais ou comparações. A adequação mecânica desse estado deve ser avaliada. |
| **Extra margin (ST)** | Na referência de limite de trabalho, permite incluir uma margem adicional não negativa: a referência passa a ser o limite de trabalho multiplicado por $2^{-m/12}$, sendo m a margem em semitons (0–120). Zero não acrescenta margem. |
| **Target pitch (Hz)** | Diapasão a que se pretende adaptar a geometria. Deve ser positivo. |

Um limite de trabalho incompleto não deve ser empregado como se fosse um limite global do instrumento. O motor identifica os limites das construções fixadas, as cordas determinantes e dados faltantes. Referências práticas, ruptura nominal e critério de SF são distintos; não deduza um limite global por uma única nota favorável.

### 22.3 Plucking / striking points — perfil de pinçamento e ataque

Selecione a worksheet para visualização e informe **P (mm)** desde o nut/capodastro. P é positivo; quando L é conhecida, exige-se 0 < P < L. A falta de L não invalida, por si só, P conhecido: a razão e a distância complementar ficam indisponíveis. Pode-se preencher manualmente, colar uma coluna de valores ou colar pares nota/valor correspondentes às linhas da worksheet. O laboratório valida a correspondência musical, a extensão da colagem e a geometria; uma nota incompatível não deve ser ignorada. Dados canônicos da calculadora e suas proveniências são a base do perfil.

**Review documentary points** permite consultar as observações e revisar as que exigem atenção. Uma observação em conflito ou com datum/identidade incompatível não é aceita silenciosamente. Registre qualquer decisão ou hipótese.

| Controle | Finalidade |
| --- | --- |
| Worksheet to display | Seleciona as linhas exibidas; as operações do perfil abrangem as worksheets pertinentes. |
| Extrapolation limit (positions) | De 0 a 5 posições além da âncora terminal mais próxima; zero evita extrapolação. |
| Interpolate | Interpola lacunas interiores linearmente em P (mm); se o limite for positivo, extrapola por regressão linear das duas a cinco âncoras originais consecutivas mais próximas. |
| Clear estimates | Desativa/limpa as estimativas de perfil, preservando observações introduzidas. |
| Export / Import profile JSON | Salva e recupera um rascunho de edições, condicionado à mesma identidade, geometria e evidência canônicas. Não é o JSON integral do projeto. |

Não existe mais seletor de grandeza ou de método para a previsão do perfil: usa-se exclusivamente P em mm. A regressão usa todas as âncoras consecutivas úteis até cinco, inclusive quatro; com uma ou nenhuma, não extrapola. P/L (%) e L−P são resultados derivados, conservados para interpretação, comparações e exportações. A aplicação da adaptação proporcional continua escalando L e P por k, sem transformar P/L em método de preenchimento.

As origens podem ser documentado, medido, assumido, interpolado, extrapolado ou desconhecido. Não combine trechos separados por fronteiras geométricas. O programa pode adaptar L sem todos os pinçamentos, ou adaptar um P independente sem L; as dimensões não informadas permanecem desconhecidas quando não há previsão habilitada e admissível. Projetos antigos preservam valores e métodos registrados. Ao importar um rascunho de perfil antigo com opções de previsão retiradas, uma confirmação permite recuperar apenas as edições registradas, sem repetir nem limpar automaticamente estimativas; use **Interpolate** deliberadamente para gerar previsões sob o novo critério.

### 22.4 Comparações e prévia

Marque **Compare recalculated stringing** para confrontar a construção preservada com a seleção automática na nova geometria. **Compare original lengths at target** permite observar o efeito de mudar A sem adaptar mensuras. Clique **Preview adaptation** e leia:

| Estado | Interpretação |
| --- | --- |
| Current | Projeto atual, em sua altura atual. |
| At reference | Construções de referência avaliadas no diapasão de referência escolhido. |
| Adapted | Geometria proporcionalmente adaptada ao alvo, com construções preservadas. |
| Original at target | Geometria original submetida ao alvo, quando solicitado. |
| Recalculated | Encordoamento recalculado na nova geometria, quando solicitado. |

Compare a avaliação, carga em kgf, limite de trabalho, cobertura física e fator de escala. **Changed wires after recalculation** lista as diferenças de especificação física entre alternativas. Um encordoamento recalculado pode ser adequado mesmo que seja diferente do que se desejava preservar; a escolha é construtiva, não apenas numérica.

A tabela de perfil apresenta nota, L/P originais, novas L/P, L−P, P/L e origem. O gráfico sobrepõe mensuras e pinçamentos originais e adaptados. **Materials** utiliza as margens de fabricação existentes para estimar as novas compras, indicando omissões e encapamentos de geometria desconhecida.

### 22.5 Actual geometry check

Após uma prévia, abra **Actual geometry check**. Informe mensuras efetivamente obtidas e pinçamentos reais para as posições medidas. Quando L está em branco, o laboratório adota a mensura ideal para a conferência. Clique **Check measured geometry** para obter avaliação, carga, desvios ΔL, ΔP e Δq (pontos percentuais de P/L), além de eventuais estimativas que perderam validade.

Esta é uma conferência analítica, não uma aplicação automática das medidas reais ao projeto. Use-a antes de decidir se é necessário alterar a proposta de fabricação.

### 22.6 Aplicar e liberar proteções

**Apply to calculator** aplica a geometria adaptada com as construções preservadas, somente se a prévia for compatível. **Apply recalculated** aplica a alternativa recalculada quando foi solicitada e é compatível. O programa retorna à calculadora para revisão. **Undo last application** pode restaurar o projeto anterior enquanto a referência não tiver mudado.

O modo de preservação cria proteções de adaptação para impedir que as construções originais sejam trocadas inadvertidamente. **Release adaptation protections** libera apenas essas proteções, recalculando a seleção; não deve liberar indiscriminadamente outras especificações manuais. Uma proteção individual também pode ser liberada em **Automatic** na tabela.

**Export laboratory CSV** conserva a análise, geometria, identidade física e estado; **Export adapted JSON** conserva o candidato quando disponível. Uma proposta incompleta ou incompatível não é aplicável só porque pode ser exportada para estudo.

<a id="lab6"></a>
## 23. Laboratório 6 — Pitch & Stringing Exploration

O sexto laboratório investiga a viabilidade mecânica de encordoamentos em diferentes diapasões e bitolas de referência comerciais, mantendo a geometria do projeto. Seu objetivo é localizar transições de materiais e a região de perda de compatibilidade, e comparar cargas de encordoamentos admissíveis. Ele não tenta reconstruir o diapasão histórico verdadeiro nem ajustar a geometria para atender ao diapasão escolhido.

### 23.1 Preparar o projeto

Confirme as mensuras, registros, identidades, catálogos, SF e modelos de cálculo antes da varredura. O laboratório usa uma cópia isolada e conserva as travas e construções protegidas existentes. Não interpola mensuras, não confirma notas desconhecidas e não aplica H6 em cada hipótese. Se existir modulação H6 ativa, a sessão fica inalterada, mas a varredura utiliza a seleção de base.

### 23.2 Controles

| Campo / comando | Função |
| --- | --- |
| **Reference pitch R (Hz)** | Referência musical para os intervalos exibidos nos mapas. Inicialmente, o A atual do projeto. Mudar R por si só não recalcula a grade mecânica. |
| **Pitch from / to (Hz)** | Limites absolutos da investigação, em hertz inteiros positivos. Padrão: de `floor(R/2)` a `ceil(2R)`, respeitando o limite inferior positivo, abrangendo pelo menos uma oitava de cada lado. |
| **Gauge sweep scope** | Todas as worksheets ou uma worksheet específica. Define quais bitolas nominais variam; a frequência A varia globalmente e a carga continua sendo avaliada para o instrumento inteiro. |
| **Reference gauge from / to (mm)** | Intervalo discreto de bitolas comerciais do catálogo aplicável. Não utiliza incremento fixo de 0,01 mm. |
| **Full range** | Restaura a faixa de oitavas e todas as bitolas disponíveis para o escopo. |
| **Reload source** | Recupera o projeto atual; use depois de mudanças na calculadora. |
| **Calculate** | Inicia a busca por janela de interesse. |
| **Cancel** | Interrompe a operação e descarta a grade parcial daquela execução. |
| **Sweep progress** | Acompanha a evolução por bitola, células processadas e cálculos nativos realizados; o número de células da grade não é o número de cálculos efetivos. |

O catálogo inclui as séries aplicáveis ao motor integrado, inclusive catálogos personalizados. No modo de todas as worksheets, são usadas as bitolas comerciais comuns a elas. Se não houver nenhuma, selecione uma worksheet. As demais conservam seus parâmetros de referência e continuam contribuindo para a carga. O laboratório não troca o fabricante de todas as worksheets nem restringe artificialmente a seleção automática a latão ou ferro.

Para R = 415,3 Hz, a faixa padrão é 207–831 Hz. Um catálogo com 20 bitolas origina uma grade potencial de 12.500 combinações. Nem todas exigem cálculo nativo: o método concentra o processamento na região de interesse. Para reduzir o custo, restrinja apenas os limites que não interessam à investigação. O aplicativo rejeita grades excessivas (mais de 100.000 combinações ou 25 milhões de combinações × posições de nota) e solicita reduzir a faixa.

### 23.3 O método de otimização por janela de interesse

O laboratório oferece um único método. Para cada bitola:

1. Calcula o extremo inferior e reconhece a faixa em passos de aproximadamente 100 Hz, incluindo o limite superior quando necessário, até detectar mudança de material/estado em relação ao inicial ou incompatibilidade.
2. Busca para trás em passos de 10 Hz dentro do trecho onde detectou a primeira mudança e verifica localmente os pontos de 1 Hz para localizar a fronteira inferior observada.
3. A partir da mudança detectada, avança em passos de 10 Hz para encontrar uma incompatibilidade, refinando localmente a fronteira em 1 Hz.
4. Calcula a janela de 1 Hz, iniciada 20 Hz antes da primeira mudança e terminada 20 Hz após a primeira incompatibilidade localizada, limitada ao intervalo solicitado. Se não houver incompatibilidade detectada, a janela pode estender-se até o limite superior; se nenhuma mudança for detectada, permanece somente o reconhecimento esparso.
5. Reutiliza pontos já calculados. Fora da janela, conserva somente os pontos de reconhecimento efetivamente executados. Frequências acima do corte operacional que não foram amostradas ficam descartadas.

Se uma incompatibilidade for encontrada durante o refinamento antes da fronteira inicialmente localizada, o algoritmo pode encurtar a janela. Um ponto de reconhecimento acima do corte pode já ter sido calculado para localizar a fronteira; isso não implica que a região superior inteira foi investigada.

A busca é acionada por mudanças no **material/estado por nota** ou no estado global, não por toda mudança de diâmetro comercial que mantenha o mesmo material e compatibilidade. Assim, alterações de carga podem existir em regiões de reconhecimento esparso. Duas amostras iguais também não garantem que não tenha havido mudanças transitórias entre elas. O algoritmo não afirma exaustividade fora da janela.

O corte utiliza incompatibilidade com o critério mecânico selecionado, não exige chegar à ruptura física. Por exemplo, uma corda que ultrapasse SF = −2 ST já torna o encordoamento incompatível com esse critério, mesmo com SF ainda negativo. Frequências não investigadas acima do corte são **descartadas operacionalmente**, não uma demonstração matemática universal de que uma solução jamais poderia reaparecer.

### 23.4 Mapa de materiais — nota × diapasão

Acima do primeiro mapa, selecione a **Reference gauge (mm)** ou use o seletor deslizante de bitola comercial. Cada linha representa uma posição musical da worksheet, identificada por nome quando houver vários jogos. O eixo horizontal mostra o diapasão A em Hz; o eixo superior indica intervalos relativos a R.

| Estado visual | Interpretação |
| --- | --- |
| Red brass | Corda com núcleo de latão vermelho no resultado calculado. |
| Yellow brass | Núcleo de latão amarelo. |
| Iron | Núcleo de ferro. |
| Other core | Outro núcleo aplicável. |
| Incompatible / no solution | Estado efetivamente calculado e incompatível ou sem solução admissível. |
| Indeterminate | Estado avaliado, mas sem dados suficientes para estabelecer a compatibilidade. |
| Not calculated | Lacuna de reconhecimento; não se conhece o resultado exato daquele ponto. |
| Discarded · not calculated | Região além do corte operacional não calculada; padrão visual adicional distingue o descarte. |

Uma cor de núcleo não informa por si só se a corda é lisa ou encapada, nem seu diâmetro. Use a tabela selecionada para ver bitolas, T e SF e consulte a calculadora para uma análise completa da construção. A presença de material em uma nota não torna o encordoamento completo admissível se outra nota falhar.

### 23.5 Mapa de carga — bitola × diapasão

O segundo mapa utiliza no eixo vertical todas as bitolas comerciais investigadas, em ordem discreta, e no horizontal o mesmo A em Hz. O gradiente mostra a carga total em kgf somente em pontos calculados e compatíveis, com cobertura completa. Se houver uma faixa nativa de carga para cordas compartilhadas, utiliza o limite superior para a cor. A seleção exibe os limites pertinentes.

Pontos incompatíveis ou parciais são mascarados; lacunas de amostragem não são preenchidas com cargas fictícias. Não interprete a cor de uma lacuna como carga zero. A escala do gradiente depende dos valores compatíveis presentes na investigação; consulte os números ao comparar duas execuções diferentes.

É possível haver mudanças abruptas ou mesmo reduções de carga ao aumentar o diapasão, porque o motor pode escolher bitolas e materiais diferentes. Para um encordoamento fixo, $T\propto f^2$, mas essa regra não autoriza interpolar o mapa quando a construção escolhida pode mudar.

### 23.6 Selecionar e investigar pontos

Clique num dos mapas, utilize **Selected pitch (Hz)** ou o seletor de bitola. Ambos os mapas ficam sincronizados. Com foco no mapa, as setas esquerda/direita alteram frequência e cima/baixo alteram bitola; a rolagem horizontal permite examinar eixos densos.

Ao selecionar um ponto não calculado **abaixo do corte**, o programa calcula exatamente aquele encordoamento e atualiza a grade. Não refina automaticamente toda a vizinhança. Selecionar uma região acima do corte não dispara novos cálculos e informa que está além do limite operacional. O ponto selecionado permanece um estudo do laboratório: não há aplicação automática de diapasão, bitola ou encordoamento à calculadora.

**Selected stringing** apresenta o estado global, cordas físicas avaliadas/total, carga conhecida ou parcial, SF crítico e tabela por worksheet/nota com L, núcleo, diâmetro, T, SF e estado. Uma carga parcial pode ser útil para diagnóstico da primeira falha, mas não deve ser comparada como carga total de construção.

### 23.7 Intervalos musicais relativos a R

Os rótulos superiores dos mapas e a identificação da frequência selecionada utilizam razões intervalares puras convencionadas. Os intervalos descendentes usam a razão inversa e as oitavas são fatores de 2. Isso não altera o cálculo cromático de frequências das notas do encordoamento, nem representa uma seleção de temperamento.

| Intervalo ascendente | Razão | Abreviatura |
| --- | ---: | --- |
| Uníssono | 1/1 | R |
| Segunda menor | 16/15 | m2 |
| Segunda maior | 9/8 | M2 |
| Terça menor | 6/5 | m3 |
| Terça maior | 5/4 | M3 |
| Quarta justa | 4/3 | P4 |
| Trítono | 45/32 | TT |
| Quinta justa | 3/2 | P5 |
| Sexta menor | 8/5 | m6 |
| Sexta maior | 5/3 | M6 |
| Sétima menor | 9/5 | m7 |
| Sétima maior | 15/8 | M7 |
| Oitava | 2/1 | P8 |

O desvio é dado por $1200\log_2(f/f_{intervalo})$ em cents. Um valor positivo está acima da referência intervalar; negativo, abaixo. Com R = 415,3 Hz, a quinta justa ascendente é 622,95 Hz, e a oitava superior é 830,60 Hz. Um ponto inteiro de 623 Hz está aproximadamente 0,14 cent acima da quinta pura. O rótulo mais próximo não converte esse valor em prova histórica de transposição.

### 23.8 Exportar e documentar

**Export grid CSV** exporta a grade, incluindo a proveniência de cada célula: `calculated`, `not_sampled` ou `discarded`, com valores mecânicos apenas quando calculados. **Export selected CSV** exporta a tabela do ponto efetivamente avaliado. Mantenha as colunas de estado e proveniência em qualquer tratamento externo; não substitua células vazias por zero.

O custo depende do número de posições, da quantidade de bitolas, das transições e do motor integrado. Uma faixa extensa pode demorar. A estrutura de dados é compacta e o detalhe é calculado sob demanda; o gargalo principal observado é o processamento. Utilize **Cancel** ou reduza os limites quando apropriado. Não abra simultaneamente muitas varreduras num dispositivo limitado.

**Exemplo de investigação:** importe um virginal ou cravo de escala curta, confirme o registro e a geometria, selecione R = 415,3 Hz e examine uma faixa de pelo menos uma oitava de cada lado. Compare os pontos próximos de R, R + quarta e R + quinta; procure transições latão/ferro, mudança de bitola de referência, carga e a primeira falha. A plausibilidade mecânica de uma hipótese de transposição é apenas um elemento da pesquisa: confronte-a com fontes sobre diapasão, dimensões, proveniência, função do instrumento e arames históricos.

<a id="export"></a>
## 24. Exportação, documentação e reprodutibilidade

### 24.1 Escolher o arquivo apropriado

| Formato / comando | Para que serve | O que não substitui |
| --- | --- | --- |
| **Save** (JSON de projeto) | Reabrir e continuar o trabalho, conservando a estrutura das worksheets, identidades e configurações persistidas. | Documentação bibliográfica e arquivos originais de medições. |
| **Open → arquivo JSON** | Recuperar um projeto validado pelo aplicativo. | Importação de uma planilha CSV arbitrária. |
| **Export CSV · all worksheets** | Tabela de trabalho orientada ao construtor: notas, registros, mensuras, gauges/diâmetros históricos quando presentes, bitolas, materiais, tensão, SF, construção e origem. | JSON de projeto ou inventário de cordas físicas únicas. |
| CSV técnico | Investigação dos campos estruturados, identidades, estados, diagnósticos e proveniências de mensuras e gauges. | Uma lista de corte pronta para uso sem conferência. |
| **Physical metrics CSV** | Análise de grandezas físicas adicionais por estado de nota. | Medição física do instrumento. |
| CSV de gráfico | Dados da visualização, incluindo séries selecionadas conforme o gráfico. | Tabela global completa do projeto. |
| Imagem de gráfico | Registro visual para relatório, discussão e publicação. | Dados numéricos originais. |
| CSVs de materiais e corte | Aquisição e planejamento de fabricação por identidade física. | Avaliação estrutural ou mecânica de segurança. |
| **Export laboratory JSON** | Resultados e hipóteses de um experimento dos laboratórios individuais. | Projeto integral que pode ser aberto como uma worksheet. |
| Perfil JSON de pinçamento/ataque | Edições de perfil, identidade, geometria/evidência de origem, política linear em P (mm) e limite de extrapolação do Laboratório 5. | JSON de projeto. |
| CSV e JSON da adaptação | Registro do estudo de geometria e candidato adaptado, quando existente. | Aprovação automática de uma proposta incompatível. |
| **Export grid CSV / Export selected CSV** | Grade da exploração de diapasão/bitola e estado detalhado do ponto selecionado. | Encordoamento aplicado automaticamente ao projeto. |

Um campo histórico pode estar disponível numa exportação técnica mesmo se sua coluna não estiver visível no modo compacto da tabela. Algumas colunas opcionais são omitidas do CSV de trabalho quando não há valores aplicáveis. Isso não deve ser interpretado como inexistência de toda a documentação de origem.

### 24.2 Utilizar CSV em planilhas e programas de análise

Importe o arquivo com a codificação UTF-8, respeitando o delimitador e as aspas. O CSV usa números com ponto decimal. Em configurações regionais que usam vírgula decimal e ponto e vírgula como separador, utilize a função de importação de dados em vez de abrir o arquivo confiando na detecção automática. Preserve os rótulos das notas, materiais, estados, identidades físicas e campos documentais como texto quando necessário.

Alguns campos de exportações técnicas usam identificadores numéricos internos de notas, necessários à correspondência automatizada. Eles não representam frequências em Hz. Para trabalho de oficina, prefira os rótulos musicais da tabela de trabalho. Ao agrupar, use a identidade física para evitar contar uma corda compartilhada mais de uma vez; ao analisar estados de excitação, preserve todas as linhas pertinentes.

Nunca faça uma soma indiscriminada da coluna T de um CSV com estados compartilhados. Não complete campos desconhecidos com zero, nem converta `not_sampled` e `discarded` em `incompatible` num mapa exportado. Se criar uma interpolação externa para fins ilustrativos, identifique-a como estimativa e preserve os pontos originais calculados.

### 24.3 Registro mínimo de uma experiência científica

Para permitir que outra pessoa reproduza a análise, arquive:

1. O JSON do projeto e o identificador da revisão do software (por exemplo, o commit do repositório) e data de acesso.
2. Identificação do instrumento, variante, fonte, páginas, unidades originais e conversões.
3. Família, diapasão, registros, âmbito e mapa de teclas/cursos; distinção entre medidas, lacunas e estimativas.
4. Fabricante, catálogo, série, material, resistência/densidade e referências práticas utilizadas; inclua os dados personalizados e sua proveniência.
5. Modelo D²L, bitola e nota de referência, retenção de gauge, SF e políticas do motor integrado.
6. Construções protegidas e modificações manuais; condições de modulação H6, se aplicadas.
7. Entradas e hipóteses do laboratório, incluindo limites de geometria, alvos e convenções de pinçamento ou intervalos.
8. CSVs de resultados, tabela de estados, gráficos e descrição das omissões ou incompatibilidades.

Se publicar um valor de carga, explicite se representa um conjunto completo ou parcial, um limite inferior/superior de estados, uma reconstrução histórica ou um encordoamento atual. Se publicar um valor de SF, declare a base de resistência e se foi utilizado um critério prático adicional.

<a id="workflows"></a>
## 25. Exemplos de investigação e fluxos de trabalho

Os casos abaixo são roteiros metodológicos, não especificações universais de encordoamento. As bitolas, valores e mensuras ilustrativas devem ser substituídos pelos dados reais de cada instrumento.

### 25.1 Cravo novo com dois jogos de 8′ e um de 4′

Crie o projeto e as três worksheets. Meça ou projete as mensuras do primeiro 8′ e introduza as âncoras do segundo e do 4′ quando disponíveis. Se somente o primeiro 8′ tiver mensuras documentadas, use **Estimate lengths** para a hipótese complementar do segundo 8′, não para o 4′. Selecione o diapasão e os catálogos; compare perfis D²L. Verifique a distribuição de tensão de cada jogo e a carga agregada.

Quando se pretender um cavalete comum para os dois 8′ numa extensão, utilize o Laboratório 1 e o mapeamento de cavaletes físicos, conferindo depois a geometria real. Investigue o 4′ separadamente quanto a mensuras e encordoamento. Planeje materiais somente após confirmar todos os jogos. Em particular, não deduza que o segundo 8′ requer exatamente a mesma bitola do primeiro em todas as notas.

### 25.2 Reconstrução a partir de uma planta com poucas mensuras

Na biblioteca ou no projeto manual, identifique a escala, unidades e notas efetivamente medidas. Crie uma worksheet por jogo. Confirme a oitava curta, teclas divididas e cursos antes de interpolar. Defina as rupturas onde houver cavaletes separados. Use a interpolação automática como hipótese inicial e compare com log-linear e uma spline alternativa. Faça testes de retirada de medidas conhecidas. Registre a diferença entre medidas e estimativas no CSV técnico.

Somente depois defina hipóteses de diapasão, fabricante e bitola de referência; compare a mecânica. Evite o raciocínio circular de escolher mensuras interpoladas para reproduzir uma tensão desejada e então usar essa tensão como prova de que a mensura histórica estava correta.

### 25.3 Restauração com gauges antigos sem equivalência métrica segura

Importe a variante e conserve **Gauge hist.** em modo original. Leia o contexto da série documental. Quando possível, compare arames sobreviventes medidos e dados de catálogo modernos, sem presumir conversão universal. Se houver hipótese de conversão disponível, avalie-a em uma cópia, preservando a marcação original. Se não houver, registre os gauges e investigue bitolas modernas por modelos mecânicos independentes.

Utilize a edição física protegida para representar arames efetivamente medidos ou uma proposta deliberada. Não proteja uma bitola só porque a aproximação histórica parece conveniente: examine SF, carga prática, densidade e todas as posições compartilhadas. Guarde as observações originais junto do JSON e CSV.

### 25.4 Fortepiano de baixos curtos

Inicie com a geometria confirmada e compare o modo convencional e o integrado. Use a política automática da família como ponto de partida, examinando séries de ferro e referências práticas. Se houver encapamentos documentados, force ou especifique a região de baixos conforme a evidência, sem alterar as posições não documentadas.

Use o Laboratório 2 para uma nota crítica: copie a corda, investigue alma e encapamento com uma meta em newtons, compare passo aberto e fechado, stress da alma e comprimento de fio necessário. Transfira somente a alternativa suportada e compatível. Compare a progressão do baixo com o restante do instrumento; a tensão total não é o único critério. Se não houver dados de ruptura, conserve a qualificação condicional.

### 25.5 Clavicórdio ligado e escolha de corda torcida ou encapada

Confirme o mapa de cursos compartilhados, as mensuras de cada estado e a identidade das cordas. Compare as políticas de clavicórdio aplicáveis. Use o Laboratório 3 para avaliar alternativas com mesma L e f, anotando as hipóteses de massa equivalente e rigidez. Se investigar uma corda torcida, conserve o resultado como modelo experimental, sem transferi-la ao motor ordinário.

No Laboratório 4, compare a resposta ideal para diferentes levantamentos da tangente e comprimentos livres. Utilize a inspeção de contato de cordas abertas quando conhecer a geometria de contato. Na lista de compra, conte as identidades físicas, não as teclas. A avaliação da resposta de uma corda não equivale à força total da tecla ou à qualidade de *Bebung*.

### 25.6 Projeto de extensão grave sob limite de caixa

Com um projeto medido até AA, faça uma cópia para investigar a extensão até FF. No Laboratório 1, mantenha a mensura final abaixo do limite construtivo estabelecido. Compare progressões de encurtamento, extensão do cavalete existente e divisão. Escolha se pretende preservar o encordoamento original ou recalcular a distribuição. Use **Evaluate mechanical consequences** em cada candidata antes de aplicar.

Verifique a ordem física das novas cordas, carga, SF e viabilidade de instalação. Se duas candidatas forem mecanicamente compatíveis, compare as implicações práticas: comprimento de caixa, disposição dos cavaletes, ângulos, pinçamentos e acessibilidade para fabricação. O programa não escolhe esses compromissos em nome do construtor.

### 25.7 Adaptar um instrumento a outro diapasão sem alterar o encordoamento de referência

No Laboratório 5, escolha **Current pitch**, introduza o diapasão alvo e os pinçamentos conhecidos. Compare a geometria adaptada com a original no novo diapasão. Verifique a invariância esperada de fL e T da construção preservada. Marque a comparação recalculada para examinar quais bitolas o motor escolheria se as proteções fossem liberadas.

Exporte as mensuras adaptadas e o perfil de pinçamentos. Depois de projetar a disposição física, use **Actual geometry check** com as medidas efetivamente possíveis. Se precisar incorporar divergências reais, revise a geometria do projeto e gere uma nova proposta, em vez de usar apenas a conferência analítica como se tivesse sido aplicada.

### 25.8 Investigar um instrumento de diapasão histórico desconhecido

A partir das mensuras confirmadas, escolha uma referência musical R explicitamente hipotética. Execute o Laboratório 6 com todas as bitolas comerciais. Observe em que faixa os materiais mudam e o conjunto perde admissibilidade; examine pontos de carga selecionados próximos aos intervalos musicais relevantes. Compare SF e materiais para cada cenário.

Se uma hipótese histórica de R + quinta resultar mecanicamente compatível, isso demonstra compatibilidade dentro dos candidatos e do modelo, não a intenção do construtor original. Uma hipótese que não funcione deve ser confrontada com a possibilidade de outro catálogo, outro registro, erro de interpretação de mensura ou material historicamente diferente. Não altere os dados documentais para obter o resultado desejado.

### 25.9 Reduzir a carga mantendo a escala e os materiais

Com o encordoamento de base completo, abra H6, escolha uma referência histórica pertinente e um teto percentual justificado. Compare a estratégia de alteração mínima com a de distribuição regional. Examine os valores de carga e o número de cordas alteradas. Aplique somente após verificar a proposta.

Compare os gráficos do encordoamento original e modulado em projetos salvos separadamente. Preserve a distribuição de tensão como questão de projeto, não force a uniformidade. Um teto histórico não prova que a caixa atual tenha resistência correspondente; uma carga global menor também não elimina riscos locais.

<a id="troubleshooting"></a>
## 26. Resolução de problemas

| Sintoma | Possíveis causas | Procedimento |
| --- | --- | --- |
| A tabela tem mensuras, mas não calcula bitolas. | Diapasão, referência nominal, SF, nota D²L ou registro pendente; catálogo sem candidato. | Confira campos destacados, referência efetiva e **Worksheet diagnostics**. |
| Uma nota não é calculada. | Posição ausente/desconhecida, L faltante, construção incompleta, resistência insuficiente ou estado compartilhado inconsistente. | Abra **⋯**, examine a causa e revise **Keyboard**, mensura e especificação física. |
| O interpolador não preenche uma lacuna. | Âncoras insuficientes, geometria segmentada, curso/registro desconhecido. | Confirme os dados reais, marque fronteiras e use os diagnósticos para localizar o trecho; não crie uma âncora fictícia. |
| Algumas estimativas desapareceram. | Âncora, ordem física ou relação entre jogos mudou. | Gere novamente as estimativas após revisar a geometria; use o JSON anterior se precisar recuperar o estado de trabalho. |
| O segundo 8′ não pode ser estimado. | Jogos de registros distintos, ordem/multiplicidade incompatível, referência já estimada ou fronteira sem dado. | Selecione um jogo de referência independente, inclua os irmãos documentais e confirme a sequência. |
| A nota na tabela parece diferente da tecla. | Oitava curta, tecla dividida ou notação diferente. | Confira a nota nominal/sonora e a tecla aparente em **Keyboard**; não renomeie automaticamente a nota. |
| Gauge histórico existe, mas não aparece diâmetro convertido. | Conversão não estabelecida. | Utilize **Gauge hist.** original. Só escolha uma conversão sustentada pela fonte. |
| Não encontro uma bitola moderna histórica. | O catálogo não possui aquele diâmetro ou a série efetiva é outra. | Consulte **Wire catalogue**; use uma hipótese comercial próxima quando apropriada ou catálogo personalizado com dados reais. |
| Seleção de arame não muda automaticamente. | Construção protegida, ajuste/trava de material ou proteção de adaptação. | Confira a linha e use **Automatic** ou a liberação pertinente, somente se quiser remover a intervenção. |
| SF está em branco, mas existe tensão. | TS desconhecida ou resistência não verificável. | Consulte fonte e referência prática; a tensão não fornece, sozinha, resistência de ruptura. |
| Trocar para uma bitola mais grossa não melhora SF. | Em corda lisa, a tensão específica é independente do diâmetro para densidade e fL fixos; a TS varia pelo catálogo. | Compare TS, material e fL; considere outra mensura ou diapasão se necessário. |
| O encordoamento apresenta degraus de tensão. | Seleção discreta de bitolas, troca de material, transição de baixo ou intervenção manual. | Analise juntos os gráficos T, D²L, SF e diâmetro; não suavize matematicamente sem verificar a construção. |
| Carga total parece baixa demais. | Resultado parcial ou cordas compartilhadas. | Confira contagem física, avaliadas/total e limites de carga. Não some novamente notas da mesma identidade. |
| H6 não permite aplicar. | Teto abaixo da carga fixa/mínima, referência ou mapeamento incompatível, escopo não suportado, SF ou candidato indisponível. | Revise o diagnóstico e as opções de referência; mantenha o encordoamento de base se não houver solução. |
| A prévia de laboratório ficou desatualizada. | Alteração no projeto ou nas entradas. | Recarregue a fonte e gere nova prévia. |
| Projeto inverso de encapamento falha. | Meta de tensão fora da faixa da combinação de alma/encapamento, passo ou geometria inválida. | Reveja diâmetros, L, f, trechos não encapados e unidade N da tensão alvo. |
| A construção torcida ou parcialmente encapada não pode ser aplicada. | Modelo experimental sem transferência ao motor ordinário. | Exporte o estudo e utilize-o como análise independente. |
| Tangente não apresenta desvio tonal. | Dados insuficientes de geometria/elasticidade ou modelo de encapamento parcial. | Confira a fonte, os vãos, EA e comprimento livre; não invente um desvio. |
| Adaptação de diapasão não pode ser aplicada. | Limite de trabalho incompleto, construção incompatível, geometria ou estado de origem não resolvido. | Revise o projeto, referência, SF e a prévia; compare as alternativas. |
| Não há bitolas comerciais comuns na varredura. | Worksheets com catálogos/séries distintos. | Escolha uma única worksheet no escopo e avalie o instrumento inteiro com as demais fixas. |
| Mapa de materiais/carga tem lacunas. | Busca seletiva fora da janela, dado indeterminado ou corte operacional. | Leia a legenda; selecione um ponto não amostrado abaixo do corte para cálculo exato. Não trate lacunas como zeros. |
| Varredura está demorando. | Muitas bitolas, muitas notas ou motor integrado complexo. | Acompanhe progresso, cancele se necessário, reduza os limites e execute novamente. |
| Clique acima do corte não calcula. | Comportamento intencional da busca por janela. | Consulte a fronteira calculada; para investigar outra hipótese, altere explicitamente a faixa e/ou o projeto e execute uma nova busca, ciente da limitação de amostragem. |
| Planilha exportada abre com colunas ou números incorretos. | Configuração regional do importador CSV. | Importe como UTF-8, delimitador vírgula, aspas e decimal ponto; preserve texto documental. |
| O aplicativo não inicializa ou a interface não responde. | Arquivo incompleto, navegador incompatível, memória/processamento indisponível. | Salve o trabalho se possível; reabra o HTML íntegro em navegador moderno atualizado. Reproduza o problema com um JSON mínimo e informe o navegador ao reportá-lo. |

<a id="glossary"></a>
## 27. Glossário e critérios de revisão final

### 27.1 Glossário

| Termo | Definição |
| --- | --- |
| A / Pitch | Frequência de referência do lá do sistema de afinação. |
| R | Referência intervalar no Laboratório 6; pode diferir do A originalmente adotado. |
| Register | Registro sonoro relativo a 8′, como 16′, 4′ ou 2′. |
| Compass | Âmbito nominal de notas. |
| Worksheet | Jogo/unidade de encordoamento com configurações independentes. |
| Course / curso | Posição física de encordoamento na geometria. |
| Physical ID | Identificador de uma corda física, inclusive quando possui vários estados musicais. |
| Speaking length (L) | Mensura ou comprimento vibrante. |
| Plucking / striking point (P) | Distância desde o nut/capodastro até o ponto de pinçamento/ataque, medida ao longo da corda, em mm. |
| L−P | Distância do ponto de pinçamento/ataque ao cavalete, quando L e P são admissíveis. |
| P/L (%) | Posição relativa de pinçamento/ataque; grandeza derivada para análise e gráficos, não método de estimativa. |
| fL | Produto de frequência e mensura em m/s. |
| Gauge | Bitola ou marcação de bitola; depende do contexto histórico/comercial. |
| Ø theor. | Diâmetro teórico da progressão de encordoamento. |
| Ø wire | Diâmetro de arame/alma selecionado ou especificado. |
| D²L | Produto do quadrado do diâmetro pelo comprimento para a corda lisa. |
| Core | Alma ou núcleo resistente da corda. |
| Wrap / winding | Fio de encapamento e sua geometria de enrolamento. |
| Winding pitch | Passo axial do encapamento, em mm/volta; não é o diapasão em Hz. |
| μ | Massa linear da corda. |
| T | Força de tensão longitudinal. |
| Stress | Tensão mecânica específica, força por área, normalmente MPa. |
| TS | Resistência à tração nominal da alma ou arame. |
| SF | Distância assinada à ruptura nominal em semitons. |
| PBL | Referência de carga prática/baseline da série quando assim documentada; não presumir equivalência à ruptura. |
| Young modulus (E) | Módulo de elasticidade assumido ou medido. |
| EA | Rigidez axial ideal. |
| EI | Rigidez à flexão ideal. |
| B | Coeficiente de inarmonicidade por rigidez, no modelo de corda lisa. |
| Cents | Unidade logarítmica de intervalo: 1.200 cents por oitava. |
| Anchor | Observação de referência de uma interpolação ou normalização D²L, conforme contexto. |
| Protected construction | Especificação física preservada contra substituição automática. |
| Partial load | Carga contabilizada apenas para os estados/identidades avaliáveis. |
| Operational cutoff | Limite de exploração após a região de primeira falha detectada; não é prova universal de impossibilidade. |

### 27.2 Checklist antes de aceitar uma proposta de encordoamento

- [ ] As notas, registros, teclas e cursos físicos correspondem ao instrumento?
- [ ] Todas as mensuras de trabalho estão confirmadas ou identificadas como estimadas?
- [ ] As fontes e conversões documentais estão registradas?
- [ ] A referência de diapasão é explícita e suas qualificações são conhecidas?
- [ ] O fabricante, série, bitolas, densidades, TS e referências práticas correspondem aos arames pretendidos?
- [ ] O modelo D²L, sua nota de referência e a bitola nominal são apropriados e reproduzíveis?
- [ ] O SF escolhido é negativo e justificado, e cada corda atende aos critérios aplicáveis?
- [ ] As construções manuais e proteções foram revisadas?
- [ ] A carga é completa, com contagem de cordas físicas correta?
- [ ] As transições de material, diâmetro e construção foram verificadas quanto à coerência mecânica e fabricação?
- [ ] As quantidades de compra incluem margens reais, não pressupostos desconhecidos tratados como zero?
- [ ] As mensuras e a distribuição física cabem na geometria real, inclusive cavaletes, pinçamentos, terminais e espaços de instalação?
- [ ] Os limites estruturais, conservação, ensaios de materiais e avaliação sonora foram examinados independentemente?
- [ ] O JSON de projeto, as exportações e as decisões experimentais foram arquivados?

<a id="limitations"></a>
## 28. Limitações, fontes, contribuição e licença

### 28.1 Escopo científico

O Stringing Calculator combina modelos ideais de cordas, catálogos discretos, regras heurísticas de seleção, modelos geométricos e dados histórico-documentais. A validação numérica e funcional não elimina incertezas de entrada. O aplicativo não substitui:

- Ensaios de resistência e propriedades dos lotes efetivamente adquiridos.
- Análise estrutural da caixa, cavaletes, tampo e apoios, incluindo ângulos e componentes de força.
- Modelagem completa do timbre, amortecimento, radiação sonora, ação mecânica e comportamento dinâmico.
- Julgamento organológico sobre fontes conflitantes, datação, tradição, originalidade e restauração.
- Verificação física de cortes, enrolamentos, pinçamentos, tangentes e espaço disponível.

Não existe um único encordoamento universalmente ótimo para toda escala histórica. Os métodos de D²L, políticas de baixos, modulação, encapamento e adaptação são ferramentas para investigar hipóteses. Resultados experimentais devem manter suas qualificações. O laboratório de diapasão utiliza amostragem seletiva: não prova inexistência de transições não amostradas nem deriva o diapasão absoluto histórico de uma tradição geométrica. Os resultados dos modelos de corda torcida e de encapamento parcial permanecem exclusivos dos laboratórios correspondentes.

### 28.2 Privacidade e ambiente técnico

O aplicativo é um HTML autônomo com cálculos locais no navegador. Não depende de um servidor dedicado de cálculo; não é necessário enviar as mensuras a um serviço externo para executar a análise. Salve os projetos nos seus próprios arquivos; as preferências locais do navegador não são uma estratégia de backup. A validação de interface foi conduzida em Chromium, em desktop e resoluções emuladas de tablet e mobile; não constitui certificação universal em todos os navegadores e leitores de tela. Se houver dificuldade, utilize um navegador moderno atualizado e informe as condições de reprodução.

### 28.3 Fontes e citação

A biblioteca e os catálogos conservam informações de fontes e qualificações disponíveis. As obras originais devem ser consultadas quando seus dados forem utilizados em estudos, restaurações ou publicações. Os nomes de modelos, como Donahue, Bavington, Barnes e os casos de referências históricas, identificam a base ou hipótese pertinente; não substituem uma referência bibliográfica completa. Consulte as informações documentais junto à variante, catálogo ou caso de laboratório específico.

Para citar a aplicação, inclua o título **Stringing Calculator**, URL do repositório ou da aplicação, data de acesso e, quando possível, o commit utilizado. Cite separadamente os dados históricos e mecânicos das respectivas fontes originais. Registre as hipóteses de trabalho de modo que possam ser distinguidas das observações publicadas.

### 28.4 Contribuições e problemas

Correções documentais, novos dados com procedência, ensaios de arame, sugestões de modelos e relatos reproduzíveis são bem-vindos pelo [registro de issues do GitHub](https://github.com/mv-pereira/Stringing-Calculator/issues). Em um relato técnico, indique navegador, comportamento esperado e observado, configurações, projeto mínimo reproduzível, mensagem de diagnóstico e, se pertinente, arquivo CSV ou captura de tela. Não inclua dados particulares desnecessários.

### 28.5 Licença

O software original é distribuído sob a [licença MIT](LICENSE). Materiais documentais, publicações e outros conteúdos de terceiros sujeitos a direitos próprios permanecem regidos por suas respectivas condições. A licença do software não concede automaticamente direitos de reprodução de conteúdo de terceiros.

[Voltar ao índice](#indice) · [Abrir Stringing Calculator](https://mv-pereira.github.io/Stringing-Calculator/) · [README](README.md)
