## Introdução

O estilo utilizado para refatoração do código-fonte será baseado inteiramente no [PEP8](http://legacy.python.org/dev/peps/pep-0008/) que se trata do style guide oficial do Python 8. Demais padronizações particulares a este projeto serão descritas nesta página wiki, bem como uma versão resumida do PEP8.

## Identação

* Utilize 4 espaços por nível de identação.
* Em casos de linhas longas que precisem continuar na linha abaixo:
   * Alinhe com o delimitador de abertura;
   * Inclua mais espaços para diferenciar do restante do conteúdo:

```python
foo = long_function_name(var_one, var_two,
                         var_three, var_four)
```

* Em multilinha condicional utilize alinhamento vertical bem como dê preferência por quebrar a linha depois do operador binário:

```python
if (this_is_one_thing and
    that_is_another_thing):
    do_something()
```
* O fechamento de parêntesis, chaves e colchetes em multilinhas deve ocorrer na linha abaixo do último elemento:

```python
my_list = [
    1, 2, 3,
    4, 5, 6,
    ]
```

## Tamanho da linha

* O tamanho máximo de uma linha deve ser de 79 caracteres.

## Linhas em branco

* Entre uma função e outra deve ser inserida uma linha em branco;
* Entre funções de alto-nível e as definições de uma classe devem ser inseridas duas linhas em branco.

## Imports

* Cada import deve estar separado por linhas:

```python
#correto
import pyunit
import user

#incorreto
import pyunit, user
```

* Imports devem ser agrupados na seguinte ordem:
   1. Imports de bibliotecas padrão;
   2. Imports de terceiros relacionados;
   3. Imports de biblioteca/aplicação local específicas.

* Deve-se colocar uma linha em branco entre cada grupo de imports.

## Espaços em branco

* Evite colocar espaços em branco desnecessários;
* Coloque espaços em branco em torno de operadores binários (==, <, >, !=, <>, <=, >=, in, not in, is, is not, and, or, not, =, +=, -=);
* Se houverem operadores com diferentes prioridades, adicione espaço em branco em torno do operador de menos prioridade:

```python
#correto
i = i + 1
submitted += 1
x = x*2 - 1
hypot2 = x*x + y*y
c = (a+b) * (a-b)

#incorreto
i=i+1
submitted +=1
x = x * 2 - 1
hypot2 = x * x + y * y
c = (a + b) * (a - b)
```

* Não utilize espaço em branco em torno to sinal `=` quando este for utilizado para indicar um argumento ou valor parâmetro default:

```python
#correto
def complex(real, imag=0.0):
    return magic(r=real, i=imag)

#incorreto
def complex(real, imag = 0.0):
    return magic(r = real, i = imag)
```

* Annotations de funções devem utilizar espaço em branco em torno do  `->` se presente:

```python
#correto
def munge(input: AnyStr): ...
def munge() -> AnyStr: ...

#incorreto
def munge(input:AnyStr): ...
def munge()->PosInt: ...
```

* Não coloque uma instrução na mesma linha em que se declara a estrutura condicional:

```python
#correto
if foo == 'blah':
    do_blah_thing()

#incorreto
if foo == 'blah': do_blah_thing()
```

##Comentários

* Devem ser em inglês;
* Comentário de bloco ou de linha devem começar com `#` acrescido de um espaço em branco. A primeira letra da frase deve ser maiúscula;
* Comentário de bloco deve ser identado no mesmo nível que o código.

##Convenção de nomes

* Variáveis e métodos: no python, o padrão é utilizar _snake case_, ou seja, cada palavra deve ser separada por um `_` (underscore) e todas as letras devem ser minúsculas:

```python
def calculate_area (side_a, side_b):
    return side_a * side_b
```

* Classes: deve ser utilizado _camel case_:

```python
class PoliticalParty(models.Model)

class AlternativeLegislatorName(models.Model)
```

* Exceções: exceções devem ser classes, logo, a convenção para classes se aplica igualmente aqui. Para exceções que são erros deve ser inserido o sufixo `Error` no nome da exceção;

* Constantes: devem ser escritas com letras em maiúsculo e com `_` (underscore) entre as palavras;


