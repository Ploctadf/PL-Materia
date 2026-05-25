#### Processamento de Linguagens e Compiladores — LCC (3<sup>o</sup> ano)

#### Exame de Recurso

Data: 24 de Janeiro de 2018 Hora: 09:00

Disp˜oe de 2 horas para realizar este exame

# Quest˜ao 1: Express˜oes Regulares e Aut´omatos (4v )

Responda, ent˜ao, `as seguintes quest˜oes:

a) Qual a express˜ao regular correspondente ao seguinte aut´omato:

![](_page_0_Picture_7.jpeg)

b) Em l´ıngua portuguesa uma lista [ana rui eva] ´e expressa por ana, rui e eva. Escreva uma express˜ao regular que usando grep -oP expreg permita extrair todas as listas de duas ou mais palavras de 3 ou mais letras, contidas num texto.

Qual a sa´ıda de grep -oP expreg quando aplicada ao texto:

T´ıtulo: Actividades gerais dos insectos e aranhas

Por: Sicrano, Beltrano e Fagundes

Os mosquitos picam gatos, salamandras, ratos e crocodilos.

N~ao picam, por´em, os outros insectos, aves e peixes.

c) O comando sed, dispon´ıvel em Linux, permite (entre outras coisas) fazer substitui¸c˜oes de uma express˜ao regular, expReg, por uma string em todas as ocorrˆencias desse padr˜ao num dado ficheiro de texto file, sendo usado do seguinte modo

sed -re 's/expReg/string/g' file

Construa um comando sed que, usando uma ´unica substitui¸c˜ao esconda os autores de tum texto LaTeX (ex: \author{Rui da Silva}) substituindo-o por \author{anonimous}.

d) Desenhe um aut´omato determin´ıstico correspondente a: y(cb|aa) <sup>+</sup>a

# Quest˜ao 2: Filtros de Texto em Flex e GAWK (4v)

Para ajudar a estudos sobre a l´ıngua portuguesa, foram disponibizados grandes quantidades de textos anotados linguisticamente, seguindo o sequinte formado:

```
<meta>
jornal publico
</meta>
<s>
Estes este DET 0 P M >N 0
temas tema N 0 00 0 SUBJ> 0
ser~ao ser V FUT 3P 0 FS-STA 0
retomados retomar V PCP P M ICL-AUX< 0
na em+o PRP+DET 0 S F <ADVL+>N 0
pr´oxima pr´oximo ADJ 0 S F >N 0
reuni~ao reuni~ao N 0 00 0 P< 0
de de PRP 0 0 0 N< 0
de de PRP 0 0 0 N< 0
C^amara c^amara N 0 00 0 P< 0
do de+o PRP 0 S M N< +>N 0
distrito distrito N 0 00 0 P< 0
de de PRP 0 0 0 N< 0
Leiria Leiria PROP 0 00 0 P< 0
, , PU 0 0 0 PONT 0
a a PRP 0 0 0 <ADVL 0
realizar realizar V INF 3 0 ICL-P< 0
no em+o PRP+DET 0 S M <ADVL+>N 0
dia dia N 0 00 0 P< 0
de de PRP 0 0 0 N< 0
Abril abril N 0 00 0 P< 0
, , PU 0 0 0 PONT 0
nas em+o PRP+DET 0 P F <ADVL+>N 0
Caldas Caldas=da=Rainha PROP 0 00 0 P< 0
da Caldas=da=Rainha PROP 0 00 0 P< 0
Rainha Caldas=da=Rainha PROP 0 00 0 P< 0
. . PU 0 0 0 PONT 0
</s>
<s>
...
```

Onde as colunas est˜ao separadas por um tab (\t) e contˆem respectivamente: palavra, lema, categoria gramatical, (ignore as outras colunas).

a) Escreva uma script GAWK que calcule quantas vezes ocorreu cada par (lema-categoria) num texto. Exemplo de sa´ıda esperada:

```
este-DET 83
tema-N 23
...
```

b) Desenvolva um Filtro recorrendo ao sistema Flex que reconstrua o texto original, imprimindo apenas o conteudo do meta e a primeira coluna das s de acordo com o seguinte formato:

```
==jornal publico
1. Estes temas ser~ao retomados na ...... , nas Caldas da Rainha .
2. A c^amara de .....
```

### Quest˜ao 3: Desenho/especifica¸c˜ao de uma Linguagem (4v=3+1)

A linguagem JSON ´e muito usada para intercˆambio de informa¸c˜ao, ligada ao JavaScript, e presentemente h´a bibliotecas Json para quase todas as linguagens e ambientes. Genericamente expressa listas generalizadas, sendo as listas expressas entre [ ... ], os mapeamentos { "a" : "b" , ... }.

Considere o seguinte exemplo da linguagem

```
["a", {"bbb": "cc", "d": ["eee"]}]
```

- a) Escreva ent˜ao, usando a nota¸c˜ao do Yacc, uma Gram´atica Independente de Contexto, GIC, que especifique a Linguagem pretendida
- b) Especifique em Flex um Analisador L´exico para reconhecer todos os s´ımbolos terminais da sua linguagem e devolver os respetivos c´odigos.

## Quest˜ao 4: Gram´aticas, Tradu¸c˜ao e Parsing Bottom-Up (8v)

Considere a seguinte gram´atica

```
registoParoquial → registo registoParoquial
                |
registo → "#" data batismo
           | "#" data nascimento
batismo → "batismo-de:" nome
nascimento → "nascimento:" nome "m~ae:" nome "pai:" nome
nome → ID
```

Neste contexto e ap´os analisar a GIC dada, responda `as al´ıneas seguintes.

- a) Apresente uma frase t´ıpica desta linguagem e apresente tamb´em a frase mais curta.
- b) Desenhe o aut´omato LR0 (apenas o estado inicial e mais 4) e indique se h´a conflitos LR0.
- c) Diga porque ´e que esta gram´atica n˜ao ´e LL1 e escreva uma que, definindo exatamente a mesma linguagem, seja LL1.
- d) Usando a estrat´egia de parsing recursivo descendente, escreva as fun¸c˜oes para reconhecer o s´ımbolo registoParoquial, batismo e qualquer s´ımbolo terminal.
- f) Se num dado momento do parsing a stack de parsing contiver os seguintes s´ımbolos

```
data | batismo | registoParoquial | $
```

e o pr´oximo s´ımbolo da entrada a ser lido e aceite for data, diga justificando claramente qual ´e o m´etodo de parsing que est´a a ser usado?

- g) Usando a nota¸c˜ao do Yacc, estenda a GIC com a¸c˜oes semˆanticas para calcular o n´umero de registos de batismo.
- h) Usando a nota¸c˜ao do Yacc, estenda a GIC com a¸c˜oes semˆanticas para verificar se todos os nascidos foram batisados (o nome ser´a o identificador de cada pessoa).
- i) Usando a nota¸c˜ao do Yacc, estenda a GIC com a¸c˜oes semˆanticas para garantir que a mesma pessoa nunca ´e batisado antes de nascer.