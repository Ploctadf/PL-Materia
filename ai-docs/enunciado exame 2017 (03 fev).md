# Processamento de Linguagens e Compiladores — LCC (3ºano)

#### Exame de Recurso

Data: 03 de Fevereiro de 2017 Hora: 09:00

Dispõe de 2 horas para realizar este exame

## Questão 1: Expressões Regulares e Autómatos (5v )

Considere as seguintes ERs:

$$e1 = a b + (c d e^*)$$

$$e2 = a (b + c d) e^*$$

$$e3 = (a b + c d)^* e^+$$

Responda, então, às seguintes questões:

- a) explique a linguagem gerada por e1 e, usando a respectiva  $cadeia\ de\ derivação$ , diga se a frase "cdee" pertence a essa linguagem.
- b) construa informalmente o Autómato Determinista equivalente a e2.
- c) construa formalmente (aplicando as regras dadas nas aulas) o Autómato Não-Determinista equivalente e3.
- d) Escreva uma expressão regular para definir o caminho para um ficheiro num sistema de diretorias. Seguem-se alguns exemplos de caminhos válidos: "/", "/dir1", "dirA/dirB/", "/dir1/dir1/dirA/fich.ext", etc;
- e) Qual a expressão regular correspondente ao seguinte autómato:

![](_page_0_Figure_15.jpeg)

## Questão 2: Filtros de Texto em Flex e GAWK (4v)

Especifique filtros de texto com base em expressões regulares e regras de produção (padrão–ação) para resolver as seguintes alíneas:

a) Supondo que lhe é fornecido um ficheiro de triplos de uma ontologia muito grande (com mais de 10000 linhas) com o formato seguinte por cada linha:

```
(Sujeito,Relacao,Predicado)
```

desenvolva em GAWK um filtro que conte (e imprima no fim) as ocorrˆencias de cada conceito distinto (note que os conceitos s˜ao o Sujeito e o Predicado de cada triplo) e fa¸ca uma lista de todas as rela¸c˜oes mencionadas.

b) Considere a seguinte script GAWK:

```
#!/usr/bin/gawk -f
BEGIN { RS="href=[\"']"; FS="[\"']"; }
NR > 1 { print $1}
```

Indique o que ela faz quando aplicada a um ficheiro HTML. Para ilustrar a sua resposta, escreva um pequeno exemplo HTML e a respetiva sa´ıda.

- c) Especifique em FLex um normalizador de espa¸co branco: tabs, mudan¸cas de linha e espa¸cos. O texto de entrada dever´a ser passado para a sa´ıda com as seguintes transforma¸c˜oes:
  - Caracteres brancos no in´ıcio da linha s˜ao retirados;
  - Caracteres brancos no fim da linha s˜ao reduzidos apenas `a mudan¸ca de linha;
  - Qualquer sequˆencia de um ou mais caracteres brancos no meio de uma linha (tabs e espa¸cos) ´e reduzida a um ´unico espa¸co.
  - Qualquer palavra ap´os um sinal de pontua¸c˜ao deve come¸car com uma mai´uscula.
- d) Escreva um filtro FLex que, dada receba como entrada uma GIC escrita em nota¸c˜ao Yacc, e na sa´ıda imprima uma lista com todos os s´ımbolos terminais dessa gram´atica – tanto os expressamente definidos como tokens (%token ...), como os terminais que aparecem protegidos nas produ¸c˜oes da gram´atica (exemplo ',').

#### Quest˜ao 3: Desenho/especifica¸c˜ao de uma Linguagem (3v)

Pretende-se uma linguagem de Dom´ınio Espec´ıfico que permita descrever os Achados de uma Escava¸c˜ao no ˆambito de um processo Arqueol´ogico. Para tal deve-se come¸car por identificar a escava¸c˜ao (nome, local). Depois descrevem-se os arque´ologos intervenientes (c´odigo, nome, unidade a que pertence, fun¸c˜ao na equipa (diretor, investigador, ajudante), e opcionalmente a ´area de especialidade (vidros, moedas, edif´ıcios, metais)). Deve a seguir ser poss´ıvel descrever os objetos encontrados (os ditos Achados) identificados atrav´es de um c´odigo, um tipo (vidro, moeda, edif´ıcio, metal), uma descri¸c˜ao (texto livre), o arque´ologo que o achou, o arque´ologo que o identificou, as coordenadas geogr´aficas da local de descoberta. Por cada objeto deve ser ainda indicado o seu estado (mau, razo´avel, bom).

Escreva ent˜ao uma Gram´atica Independente de Contexto, GIC, que especifique a Linguagem pretendida (note que o estilo da linguagem (mais ou menos verbosa) e o seu desenho s˜ao da sua responsabilidade).

## Quest˜ao 4: Gram´aticas, Tradu¸c˜ao e Parsing Bottom-Up (8v)

Considere a gram´atica independente de contexto, GIC, abaixo apresentada, que permite descrever um processo de partilha dos bens herdados. A GIC abaixo permite descrever inicialmente o lote de bens (objetos) a partilhar; depois descrevem-se os herdeiros envolvidos e por fim indica-se, por cada herdeiro, a lista de bens escolhidos.

Note ainda que os s´ımbolos terminais T est˜ao definidos antes do conjunto de produ¸c˜oes P, e os s´ımbolos n˜ao-terminais NT s˜ao os que est˜ao no lado esquerdo das produ¸c˜oes. o s´ımbolo Partilhas ´e o axioma da gram´atica (ou s´ımbolo inicial).

```
T = { '.', ';', ':', '(', ')', '>', ',', cod, str, num, A, B, C }
P = {
p1: Partilhas -> Bens ':' Herds ':' Escolhas
p2: Bens -> Bem OBens
p3: OBens -> ';' Bens
p4: | &
p5: Herds -> '(' Herd ')' OHerds
p6: OHerds -> Herds
p7: | &
p8: Escolhas -> Esc Escolhas
p9: | '.'
p10:Esc -> cod '>' Lst
p11:Lst -> cod '-' Pref RLst
p12:RLst -> &
p13: | ',' cod '-' Pref RLst
p14:Pref -> A
p15: | B
p16: | C
p17:Bem -> cod '-' Desc '-' Valor
p18:Valor -> num
p19:Desc -> str
p20:Herd -> cod ',' Nome ',' Contacto
p21:Nome -> str
p22:Contacto -> str
}
```

Neste contexto e ap´os analisar a GIC dada, responda `as al´ıneas seguintes.

- a) Construindo a respectiva Arvore de Deriva¸c˜ao, dˆe exemplo de uma frase concreta que perten¸ca a esta linguagem. ´
- b) Mostre que esta GIC ´e LL(1) provando que n˜ao h´a conflitos em nenhuma das alternativas.
- c) Escreva as fun¸c˜oes de um Parser RD para reconhecer qualquer Terminal e para Reconhecer os s´ımbolos Herds e OHerds.
- d) Ap´os estender a GIC dada, construa o respetivo aut´omato LR(0) limite o seu desenho ao estado inicial, aos estados que dele saem e aos estados a seguir a cada um desses.
- e) Se num dados momento do Parsing Bottom-Up (BU) a stack de parsing contiver os s´ımbolos (topo `a esquerda)

```
Herds | ':' | Escolhas | $ |
```

diga o que significa esse estado, isto ´e, o que ´e que j´a foi reconhecido e qual pode ser o pr´oximo s´ımbolo do ficheiro de entrada para o parsing continuar sem erros.

- f) Usando nota¸c˜ao do Flex escreva um Analisador L´exico para a GIC dada, passando atrav´es de yylval o valor dos s´ımbolos que representam classes de terminais.
- g) Usando nota¸c˜ao do Yacc (e todas as facilidades oferecidas pelo par de ferramenta Lex/Yacc) transforme a GIC dada numa gram´atica tradutora (GT) (juntando-lhe a¸c˜oes semˆanticas) para:
  - g1) contar o n´umero de objetos a partilhar e o valor total desses bens e o valor que cabe a cada herdeiro (se todos receberem o mesmo).
  - g2) sinalizar erro se algum herdeiro escolher um objeto n˜ao-declarado.

Note que basta escrever as produ¸c˜oes que tiver de completar com a¸c˜oes semˆanticas.