## Introdução

O estilo utilizado para refatoração do código-fonte será baseado inteiramente no [PEP8](http://legacy.python.org/dev/peps/pep-0008/) que se trata do style guide oficial do Python 8. Demais padronizações particulares a este projeto serão descritas nesta página wiki, bem como uma versão resumida do PEP8.

## Identação

* Utilize 4 espaços por nível de identação.
* Em casos de linhas longas que precisem continuar na linha abaixo:
   * Alinhe com o delimitador de abertura;
   * Inclua mais espaços para diferenciar do restante do conteúdo;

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

* O tamanho máximo de uma linha deve ser de 79 caracteres;

## Linhas em branco

* Entre uma função e outra deve ser inserida uma linha em branco;
* Entre funções de alto-nível e as definições de uma classe devem ser inseridas duas linhas em branco;
* 
