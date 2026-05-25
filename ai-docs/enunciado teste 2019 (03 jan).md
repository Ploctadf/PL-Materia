#### Processamento de Linguagens e Compiladores — LCC (3<sup>o</sup> ano)

1 <sup>o</sup> Teste

Data: 03 de Janeiro de 2019 Hora: 09:00

Disp˜oe de 2 horas para realizar este exame

## Quest˜ao 1: Express˜oes Regulares e Aut´omatos (4v )

Responda, ent˜ao, `as seguintes quest˜oes:

- a) Desenhe um aut´omato determin´ıstico correspondente a: (aab) <sup>+</sup> c (d | abf) ∗ j
- b) Qual a express˜ao regular correspondente ao seguinte aut´omato:

![](_page_0_Picture_8.jpeg)

c) Sabendo que em LATEX um comando se escreve seguindo sempre o formato que se mostra nos dois exemplos a seguir

```
\textbf{bla bla bla}
\chapter{Inicio do Documento}
```

Escreva uma express˜ao regular 'expreg' que usando o comando do Linux

```
grep -oP expreg
```

permita extrair de um texto '.tex' todas as linhas que tenham comandos LATEX.

d) Considere com aten¸c˜ao a especifica¸c˜ao FLex baseada em express˜oes regulares

```
%%
"<Bb>" { acc1(yytext); }
"<"[Bb]">" { acc2(yytext); }
\<\/?(B|b)\> { acc3(yytext); }
[<Bb>] { acc4(yytext); }
%%
```

e diga se h´a um ou mais pares de ERs equivalentes, ou se s˜ao todas diferentes; justifique corretamente a sua resposta.

Considerando o texto abaixo, digam que a¸c˜oes semˆanticas seriam executadas e porque ordem

```
<HTML>
aqui vai um exemplo <B>aparentemente</b> simples mas bem complexo.
```

## Quest˜ao 2: Filtros de Texto em Flex e GAWK (4v)

- a) Especifique em FLex um normalizador de espa¸co branco: tabs, mudan¸cas de linha e espa¸cos. O texto de entrada dever´a ser passado para a sa´ıda com as seguintes transforma¸c˜oes:
  - Caracteres brancos no in´ıcio da linha s˜ao retirados;
  - Caracteres brancos no fim da linha s˜ao reduzidos apenas `a mudan¸ca de linha;
  - Qualquer sequˆencia de um ou mais caracteres brancos no meio de uma linha (tabs e espa¸cos) ´e reduzida a um ´unico espa¸co.
  - Qualquer palavra ap´os um sinal de pontua¸c˜ao deve come¸car com uma mai´uscula.
- b) Explique o que faz a script GAWK abaixo apresentada.

```
BEGIN {FS=";|:"}
$1 ~ /bd/ {alunos[$2]=$3; n++}
$1 ~ /aa/ {for (i=4; i<=NF; i++) { split($i,nuc,"="); s+=nuc[2] }
           notas[$2][$3]=s/(i-3.0)}
END {print "Alunos registados: " n;
     for(a in alunos)
        {print "Registo acad´emico de " a " -- " alunos[a];
         for (ano in notas[a])
             { print ano " : " notas[a][ano] }
        }
     }
recorrendo ao exemplo de texto fonte que se segue.
bd:a11234:Ana Silva;cc1111;morada1;contactos1
aa:a11234:16-17:uc1=10;uc2=11;uc3=12
aa:a11234:17-18:uc4=14;uc5=16;
bd:a22234:Rui Sousa;cc2222;morada2;contactos2
aa:a22234:16-17:uc1=12;uc2=12;uc3=12;uc4=12
```

# Quest˜ao 3: Desenho/especifica¸c˜ao de uma Linguagem (4v=3+1)

Pretende-se descrever um leil˜ao online em que est´a `a venda um conjunto de pe¸cas (cada pe¸ca identificada por uma referˆencia ´unica, acrescida de uma descri¸c˜ao e fotografia). Esse conjunto est´a dividido por categorias: mobili´ario; lou¸ca; e pintura. A cada pe¸ca descrita inicialmente ´e associado um valor base e uma lista de lances, sendo cada lance constitu´ıdo por um valor de licita¸c˜ao e um c´odigo que representa o licitador.

- a) Escreva ent˜ao, usando a nota¸c˜ao do Yacc, uma Gram´atica Independente de Contexto, GIC, que especifique a Linguagem pretendida
- b) Especifique em Flex um Analisador L´exico para reconhecer todos os s´ımbolos terminais da sua linguagem e devolver os respetivos c´odigos.

#### Quest˜ao 4: Gram´aticas, Parsing e Tradu¸c˜ao (8v)

Considere a seguinte gram´atica que define uma linguagem para descrever as prendas trocadas num jantar de Natal entre v´arios amigos (os s´ımbolos terminais est˜ao escritos em min´usculas ou entre apostrofes).

```
p01: Amigos → Cabec Ofertas
p02: Cabec → &
p03: | data local
p04: Ofertas → Amigo
p05: | Ofertas ';' Amigo
p06: Amigo → id ':' Oferece ',' Recebe
p07: Oferece → id Descric
p08: Recebe → id Descric
p09: Descric → string
```

Neste contexto e ap´os analisar a GIC dada, responda `as al´ıneas seguintes.

- a) Apresente uma frase desta linguagem e a respetiva ´arvore de deriva¸c˜ao.
- b) Desenhe o aut´omato LR0.
- c) Diga porque ´e que esta gram´atica n˜ao ´e LL1 e escreva uma que, definindo exatamente a mesma linguagem, seja LL1.
- d) Usando a estrat´egia de parsing recursivo descendente, escreva as fun¸c˜oes para reconhecer os s´ımbolos Amigos e Cabec.
- e) Usando a nota¸c˜ao do Yacc, estenda a GIC com a¸c˜oes semˆanticas para calcular o n´umero de amigos distintos que estava no jantar.
- f) Usando a nota¸c˜ao do Yacc, estenda a GIC com a¸c˜oes semˆanticas para verificar que nenhum amigo oferece nem recebe de si pr´oprio
- g) Usando a nota¸c˜ao do Yacc, estenda a GIC com a¸c˜oes semˆanticas para garantir que se A oferece a B, ent˜ao B recebe de A.
- h) Se quiser implementar um parser Top-Down iterativo e table-driven, diga qual o conte´udo da stack de parsing LL(1) antes de iniciar o ciclo de reconhecimento.