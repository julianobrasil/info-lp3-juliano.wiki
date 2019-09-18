Esta é uma das formas (não a única) de se conseguir a comunicação entre componentes, neste caso, pai (que chamaremos de host) e filho (que chamaremos de child). O host, entre outros componentes, abriga um `<child></child>` em sua template.

Supondo que eu tenha a seguinte situação:

## Definição do host

```html
@Component({
  selector: 'host',
  template: `
    <div [style.border]="'1px solid'" [style.padding]="'10px'">
      <h1>Olá, eu sou o host!</h1>
      <p>
        Estou pronto para mandar uma mensagem para o child. 
      </p>
      <div>
        <input placeholder="Mensagem para o child" #input>
        <button (click)="enviarMensagemAoChild(input.value)">Enviar mensagem ao child</button>
      </div>
      <p *ngIf="!!mensagemVindaDoChild">
        O child respondeu: {{mensagemVindaDoChild}}
      </p>
    </div>
    <div [style.padding-top]="'50px'">
      <child (mensagemParaOHost)="mensagemVindaDoChild=$event" [mensagemVindaDoHost]="mensagemParaOChild"></child>
    </div>
  `,
})
export class HostComponent  {
  mensagemVindaDoChild = '';
  mensagemParaOChild = '';

  enviarMensagemAoChild(mensagem: string) {
    this.mensagemParaOChild = mensagem;
  }
}
```

Repare acima que o host contem uma instância do child com alguns parâmetros. Aqui acontece toda a comunicaçao entre host e child. Observe, especialmente, como o host envia uma mensagem ao child. Poderia ser qualquer objeto, mas aqui estamos usando uma string vinda do `input`.

## Definição do Child

```html
@Component({
  selector: 'child',
  template: `
    <div [style.border]="'1px solid'" [style.padding]="'10px'">
      <h1>Olá, eu sou o child!</h1>

      <p *ngIf="!!mensagemVindaDoHost">
        O componente host acabou de me dizer: {{mensagemVindaDoHost}}
      </p>
      <input placeholder="Mensagem de saída" #input>
      <button (click)="enviarMensagemParaOHost(input.value)">Clique para enviar a mensagem para o host</button>
    </div>
  `
})
export class ChildComponent  {
  @Input() mensagemVindaDoHost: string;
  @Output() mensagemParaOHost: EventEmitter<string> = new EventEmitter<string>();

  enviarMensagemParaOHost(mensagem: string) {
    this.mensagemParaOHost.emit(mensagem);
  }
}
```

Note que, no Child temos propriedades marcadas como `@Input` e `@Output`.

### `@Input`: valores vindos de fora do componente child, passados para ele assim:

```html
<child [mensagemVindaDoHost]="'Olá, tudo bem?'"></child>
```

ou 

```html
<child mensagemVindaDoHost="Olá, tudo bem?"></child>
```

. **Cuidado com dores de cabeça!** Repare que as duas formas de se **passar um objeto** para o `child` são parecidas... mas funcionam completamente diferentes.
    . A **segunda** forma espera receber uma string simples, nunca uma expressão ou variável.
    . A **primeira** forma espera receber uma expressão ou variável, nunca uma string simples. Observe que, para passarmos uma string simples, o fazemos usando "apóstrofos ao redor da string, além das aspas".

### `@Output`: valores enviados fora do componente child, assim:

```ts
this.mensagemParaOHost.emit(mensagem);
```

A variável `mensagemParaOHost` é do tipo `EventEmitter`. Basicamente ela possui, entre outras coisas, o método `emit()` que nos permite enviar um valor para fora do componente para quem estiver esperando. Se ninugém estiver esperando, nada acontecerá quando o método `emit` for chamado.

Para receber a mensagem enviada pelo child, o host fará:

```html
<child (mensagemParaOHost)="mensagemVindaDoChild=$event"></child>
```

Na template do host, qualquer objeto emitido pelo child pode ser capturado pela palavra reservada `$event`. Assim ele apenas atribui esse valor à propriedade `mensagemVindaDoChild`. Mas poderia ter chamado algum método existente, como:

```html
<child (mensagemParaOHost)="_trataMensagemRecebida($event)"></child>
```

Tudo o que foi falado aqui pode ser visto em: https://stackblitz.com/edit/angular-comunicacao-input-output