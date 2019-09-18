Vamos procurar seguir o estilo de código definido pelas seguintes fontes (caso eles conflitem, seguiremos o do Material):

1. [Angular Material Coding Style](https://github.com/angular/material2/blob/master/CODING_STANDARDS.md)
2. [Google Javascript Coding Style](https://angular.io/guide/styleguide)

## Imports

Agrupar os imports (separando os grupos por uma linha em branco) seguindo a seguinte especificação

1. Grupo de imports do Angular
2. Grupo de imports do Material
3. Grupo de imports do rxjs
4. Grupo de imports de _third parties_
5. Grupo de imports de serviços
6. Grupo de imports de Componentes do projeto
7. Grupo de imports de Classes do projeto (Entity)
8. Grupo de imports de Demais classes auxiliares que forem criadas

## Comentários

### Métodos e funções

Usamos comentários _multi line_ (`/** */`)

```ts
  /**
   * Calcula isso e aquilo e faz mais um monte de coisas legais assim como também deixa as pessoas
   *     ricas e famosas
   * @param tempo tempo, em segundos, para a riqueza
   * @param nome nome da pessoa que deverá ficar famosa
   * @returns o resultado do cálculo em m/s
   */
   deixaAsPessoasRicasEFamosas(tempo: number, nome: string): number {
     ...
   }
```

Ou, pode ser também um comentário _multi line_ de uma linha somente (observe os espaçamentos antes e depois do comentário):

```ts
  /** Arredonda o cálculo do tempo de retorno */
  arredonda(): void {
    ...
  }
```

### Propriedades das classes

  Seguem as mesmas regras dos métodos, dando preferência aos comentários de uma única linha:

```ts
  /** tempo de retorno do investimento */
  tRetorno = 0;
```

### Comentários dentro dos métodos e funções

Usamos sempre comentários _single line_ (com `//`)

```ts
  metodoQualquer() {
    // esse trecho de código faz o cálculo do imposto de renda da pessoa, mas o interessante mesmo
    // é que ele nunca retorna o mesmo valor para a ...

    ... 
  }
```

## Blocos do código

Ao longo do código teremos a seguinte distribuição de blocos (na ordem abaixo especificada):

1. Propriedades da classe

    1.1. `@Inputs`

    1.2. `@Outputs`

    1.2. `@ViewChild/@ViewChildren` etc

    1.3. Propriedades `public`

    1.4. Propriedades `public` com _underscore_

    1.5. Propriedades `private`

2. Métodos da classe

    2.1. Construtor

    2.2. Métodos do _lifecycle_ do angular

        2.2.1. ngOnInit

        2.2.2. ngAfterViewInit

        2.2.3. Outros métodos (ngOnChange, ngAfterContentInit etc, menos o ngOnDestroy) 
               em qualquer ordem

        2.2.4. ngOnDestroy

    2.3. Métodos `public`

    2.4. Métodos `public` com _underscore_

    2.5. Métodos `get` que não tem relação com propriedades da classe

    2.6. Método `private`