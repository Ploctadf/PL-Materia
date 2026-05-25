#### Processamento de Linguagens e Compiladores — MiEFis (3<sup>o</sup> ano)

#### Exame de Recurso

Data: 31 de Janeiro de 2019 Hora: 09:00

Disp˜oe de 2 horas para realizar este exame

# Quest˜ao 1: Express˜oes Regulares e Aut´omatos (4v )

Responda, ent˜ao, `as seguintes quest˜oes:

a) Usando as regras standard de transforma¸c˜ao, desenhe um aut´omato n˜ao-determinista correspondente a:

$$c (d \mid (ab)^* e)$$

b) Construa a express˜ao regular correspondente ao seguinte aut´omato e prove a corre¸c˜ao da sua transforma¸c˜ao mostranndo que as frases geradas a partir do aut´omato e da express˜ao regular s˜ao as mesmas.

![](_page_0_Figure_9.jpeg)

c) Supondo que pretende percorrer um ficheiro de texto 'multas.txt' com o comando

grep -oP expreg multas.txt

Escreva uma express˜ao regular 'expreg' que permita extrair todas as linhas que tenham matriculas portuguesas.

d) Usando cadeias de deriva¸c˜ao (ou aut´omatos deterministas equivalentes, se preferir), mostre que as duas ERs seguintes (e1 e e2, escritas em nota¸c˜ao do FLex) n˜ao s˜ao equivalentes (n˜ao geram a mesma linguagem).

e1 = [EeLlEe] e2 = \[\/?(E|e)(L|l)(E|e)\]

### Quest˜ao 2: Filtros de Texto em Flex e GAWK (4v)

- a) Usando o gerador de filtros de texto, baseado em ERs, FLex, escreva filtros distintos para resolver as al´ıneas seguintes.
  - Pretende-se um cifrador de texto que, sempre que encontra um substantivo pr´oprio (sequˆencia de Letras sempre come¸cada por uma mai´uscula) o retira da sa´ıda e escreve no seu lugar um n´umero inteiro que ter´a de ser o mesmo sempre que apare¸ca a mesma palavra e diferente para palavras diferentes. Por exemplo, se for dado o texto

aqui esta um rapaz Diogo e uma rapariga Ana. no primeiro encontro a Ana disse ao Rui que.... sair´a assim

```
aqui esta um rapaz 1 e uma rapariga 2. no primeiro encontro a 2 disse ao 3 que....
```

• Pretende-se um cifrador de texto diferente que retira o primeiro n´umero que encontra no texto e o usa como offset. Depois sempre que encontra um algarismo o escreve adicionado desse offset (use um incremento circular para voltar ao in´ıcio quando chega a 9). Por exemplo, se for dado o texto

```
aqui esta uma frase a codificar com base 4: se 1 e menor que 3 e 3 e menor 6....
sair´a assim
  aqui esta uma frase a codificar com base : se 5 e menor que 7 e 7 e menor 0....
```

b) Observe com aten¸c˜ao a script GAWK abaixo apresentada.

```
BEGIN {FS="/"}
$1 == "Ana" && $2 > "40" { print "a" }
$3 > 40 { print "b" }
$1 ~ /Maria/ { print "c" }
```

e ent˜ao diga, justificando, o resultado de aplicar essa script ao texto fonte que se segue.

Ana Maria Silva/200/20 Ana/200/20 Ana/8/50 Maria Silva/90/200 MariaAna/400/9

## Quest˜ao 3: Desenho/especifica¸c˜ao de uma Linguagem (3v)

Pretende-se uma linguagem para descrever um arquivo fotogr´afico (cole¸c˜ao de uma ou mais fotos) que ter´a como t´ıtulo o nome do propriet´ario. Por cada foto deve dar-se um nome (pessoa ou local fotografado), indicar o tipo (preto-branco ou cores), data em que foi tirada (pode n˜ao se saber), posi¸c˜ao (vertical ou horizontal), nome do fotografo (caso seja conhecido) e uma lista de etiquetas para classificar a foto. Essas etiquetas, s˜ao de escolha livre mas ter´a de existir pelo menos 1 (por exemplo: pessoa, grupo/individual, paisagem, monumento, etc.).

Escreva ent˜ao, usando a nota¸c˜ao do Yacc, uma Gram´atica Independente de Contexto, GIC, que especifique a Linguagem pretendida.

## Quest˜ao 4: Gram´aticas, Parsing e Tradu¸c˜ao (9v)

Considere a seguinte gram´atica que define uma linguagem para descrever as prendas trocadas num jantar de Natal entre v´arios amigos (os s´ımbolos terminais est˜ao escritos em min´usculas ou entre apostrofes).

```
p01: Prg → Func
p02: | Prg ';' Func
p03: Func → Ident
p04: | Functor
p05: Ident → id
p06: | num
p07: Functor → fid '(' Args ')'
p08: Args → &
p09: | Args Func
```

Neste contexto e ap´os analisar a GIC dada, responda `as al´ıneas seguintes.

- a) Sabendo que um identificador (s´ımbolo id) ´e formado por letras maisculas ou minisculas, digitos, h´ıfens ou underscores desde que come¸cado por uma min´uscula, que um n´umero (s´ımbolo num) ´e formado por digitos podendo come¸car por um sinal opcional e pode conter um ponto a separar a parte inteira e decimal, e que um identificador de fun¸c˜ao (s´ımbolo fid) ´e um identificador come¸cado por #, Especifique em Flex um Analisador L´exico para reconhecer todos os s´ımbolos terminais da sua linguagem e
- devolver os respetivos c´odigos. b) Usando a constru¸c˜ao de uma Arvore de Deriva¸c˜ao ´ , verifique se a frase abaiixo ´e um programa v´alido de acordo com a linguagem dada.

```
#f1( #mul( 12 x_1) y_2)
```

- c) Desenhe o estado inicial do aut´omato LR0 da gram´atica extendida e os estados que dele derivam.
- d) Diga porque ´e que esta gram´atica n˜ao ´e LL1 e escreva uma que, definindo exatamente a mesma linguagem, seja LL1.
- e) Usando a estrat´egia de parsing recursivo descendente, escreva as fun¸c˜oes para reconhecer os s´ımbolos Functor e Args.
- f) Se quiser implementar um parser Top-Down iterativo e table-driven, diga qual dever´a ser o conte´udo da stack de parsing LL(1) ao encontrar o fim de ficheiro '\$' para que o processo termine em reconhecimento.
- g) Usando a nota¸c˜ao do Yacc, estenda a GIC com a¸c˜oes semˆanticas para calcular o n´umero de fun¸c˜oes n˜ao-identidade que comp˜oem o programa.
- h) Usando a nota¸c˜ao do Yacc, estenda a GIC com a¸c˜oes semˆanticas para converter esta escrita prefix em postfix escrevendo os argumentos um por linha e o nome da fun¸c˜ao no fim, em outra linha.
- i) Usando a nota¸c˜ao do Yacc, estenda a GIC com a¸c˜oes semˆanticas para criar no fim uma lista alfab´etica de todos os identificadores usados, sem repeti¸c˜oes.