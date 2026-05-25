# Processamento de Linguagens e Compiladores — LCC (3ºano)

1º Teste

Data: 13 de Janeiro de 2017 Hora: 09:00

Dispõe de 2 horas para realizar este exame

## Questão 1: Expressões Regulares e Autómatos (4v)

Responda às seguintes alíneas:

a) Considere as linguagens L1 e L2 definidas pelas seguintes Expressões Regulares:

$$e1 = a^+c \mid c b^+$$

$$e2 = a^+c b^+$$

Usando cadeias de derivação para construir frases de cada linguagem, mostre que L1 e L2 não são equivalentes.

b) Qual a expressão regular correspondente ao seguinte autómato:

![](_page_0_Figure_11.jpeg)

c) Diga, justificando apropriadamente, se as expressões regulares abaixo, escritas em notação do Flex, são equivalentes:

$$(a \mid b)^{+} (1 \mid 2^{+} \mid 3)$$
  
 $[ab]^{+} [123]^{+}$ 

d) Desenhe um autómato determinístico correspondente a:

$$(ba)^+ c^+ (d \mid ab)^* e$$

### Quest˜ao 2: Filtros de Texto em Flex e GAWK (4v)

Especifique filtros de texto com base em express˜oes regulares e regras de produ¸c˜ao (padr˜ao–a¸c˜ao) para resolver as seguintes al´ıneas:

a) Considere que um soci´ologo pretende analisar uma vasta cole¸c˜ao de pagelas religiosas (vulgarmente chamadas de "santinhos")—t˜ao em voga antigamente para marcar eventos religiosos de tipos tais como batisado (Bat), 1<sup>a</sup> comunh˜ao (1Com), comunh˜ao solene (SCom), casamento (Casa) e funeral (Fun)—para perceber os per´ıodos de maior uso, os eventos mais marcados, se eram oferecidos pelo festejado para assinalar o momento (OferPor), ou oferecidos pelos convidados ao festejado (OferA), ou o local desses eventos.

Para o efeito, o soci´ologo registou a informa¸c˜ao de cada pagela num ficheiro de texto, um registo por linha, usando o seguinte esquema:

identicador!ano:mes!tipoEvento!tipoOferta:nomeFestejado!templo/cidade!fichFoto

sendo que o ´ultimo campo ´e opcional (pode aparecer ou n˜ao). Por exemplo:

```
s1!1932:maio!1Com!OferA:Serafim Dias!igreja das antas/porto!"fff.jpg"
s2!1932:maio!SCom!OferPor:Maria Rita!igreja do carmo/braga
ss100!1934:agosto!Bat!OferA:Ezequiel Campos!igreja das antas/porto!"ffa.jpg"
```

Escreva ent˜ao uma script Gawk para:

- calcular o n´umero de santinhos registados em cada ano e em cada mˆes
- contar os santinhos oferecidos `a Maria Rita e identificar os eventos religiosos que originaram essas ofertas
- identificar a cidade onde foram oferecidos mais santinhos por o festejado.
- b) Escreva um filtro usando o Flex para ler um texto anotado em XML e transferir esse texto para a sa´ıda capitalizando todos os nomes de elementos (tags) usados nas marcas.

Al´em disso, se as marcas de abertura contiverem atributos depois do nome do elemento, esses pares atributo-valor devem ser retirados; pretendendo-se que no fim indique quantas dessas situa¸c˜oes oocorreram.

## Quest˜ao 3: Desenho/especifica¸c˜ao de uma Linguagem (4v)

Pretende-se uma linguagem de Dom´ınio Espec´ıfico que permita descrever um processo de partilhas. Para tal deve-se descrever inicialmente o lote de bens a partilhar; cada objeto tem um identificador pr´oprio, um tipo (ou classe de bem a que pertence), uma descri¸c˜ao e um valor em euros. Depois descrevem-se os herdeiros envolvidos, sendo que cada um tem um c´odigo, nome, parentesco com o propriet´ario desse lote, e email. Finalmente (o objetivo principal da linguagem) ´e indicar, por cada herdeiro (identificado pelo c´odigo), a lista de bens escolhidos (referidos pelo respetivo identificador). Por cada objeto da lista deve ser indicada a ordem de preferˆencia (entre 1 e 3).

Escreva ent˜ao uma Gram´atica Independente de Contexto, GIC, que especifique a Linguagem pretendida (note que o estilo da linguagem (mais ou menos verbosa) e o seu desenho s˜ao da sua responsabilidade).

Especifique em Flex um Analisador L´exico para reconhecer todos os s´ımbolos terminais da sua linguagem e devolver os respetivos c´odigos.

## Quest˜ao 4: Gram´aticas e Parsing Top-Down (3v)

O parser RD para uma dada linguagem L ´e mostrado na listagem abaixo.

A partir desse parser, e sabendo que os s´ımbolos terminais s˜ao representados por letras min´usculas e os n˜ao-terminais s˜ao representados por palavras come¸cadas por uma mai´uscula, escreva a respetiva gram´atica independente de contexto (GIC).

Construa a respetiva tabela LL(1).

```
RecL(s: simbT)
  INICIO
    recTerm(i,s); recEs(s); recTerm(f,s)
  FIM
RecEs(s: simbT)
  INICIO
    recE(s); recC(s)
  FIM
RecE(s: simbT)
  INICIO
    SE (s==id) ENTAO recTerm(id,s); recTerm(a,s); recNs(s); recTerm(b,s)
    SENAO erro()
  FIM
RecNs(s: simbT)
  INICIO
    SE (s==b) ENTAO ;
    SENAO SE (s==n) ENTAO recTerm(n,s); recNs(s)
          SENAO erro()
  FIM
RecC(s: simbT)
  INICIO
    SE (s==f) ENTAO ;
    SENAO SE (s==v) ENTAO recTerm(v,s); recEs(s)
          SENAO erro()
  FIM
RecTerm(t: simbT,s: simbT)
  INICIO
    SE (s==t) ENTAO s = daSimb() //analisador l´exico
    SENAO erro()
  FIM
```

## Quest˜ao 5: Gram´aticas, Tradu¸c˜ao e Parsing Bottom-Up (5v)

Considere a gram´atica independente de contexto, GIC, abaixo apresentada, que permite declarar uma ou mais vari´aveis definindo o seu tipo e permite executar isntru¸c˜oes de dois tipos sobre essas vari´aveis. Note ainda que os s´ımbolos terminais T e n˜ao-terminais NT est˜ao definidos antes do conjunto de produ¸c˜oes P, sendo S o seu axioma (ou s´ımbolo inicial).

```
T = { '.', ';', ':', id, i1, i2 }
NT = { S, Ds, Is, As, I, R, Tip, Var }
P = {
p1: S -> Ds ':' Is
p2: Ds -> &
p3: | Tip Var As
p4: As -> ';' Tip Var As
p5: | &
p6: Is -> I R
p7: I -> i1 Var
p8: | i2 Var
p9: R -> '.'
p10: | ';' Is
p11: Tip -> id
p12: Var -> id
}
```

Neste contexto e ap´os analisar a GIC dada, responda `as al´ıneas seguintes.

- a) Verifique se a frase Ta varA; Tb varB : i1 ; i2 . pertence `a linguagem, construindo a respectiva Arvore ´ de Deriva¸c˜ao.
- b) Mostre que esta GIC ´e LL(1).
- c) Ap´os estender a GIC dada, construa o respetivo aut´omato LR(0) e identifique todas as situa¸c˜oes de conflito que eventualmente ocorram.
- d) Usando nota¸c˜ao do Yacc (e todas as facilidades oferecidas pelo par de ferramenta Lex/Yacc) transforme a GIC dada numa gram´atica tradutora (GT) (juntando-lhe a¸c˜oes semˆanticas) para:
  - d1) contar o n´umero de instru¸c˜oes de cada tipo.
  - d2) sinalizar erro se for usado nas instru¸c˜oes uma vari´avel n˜ao-declarada.
  - d3) sinalizar erro se for declarada uma vari´avel repetida.