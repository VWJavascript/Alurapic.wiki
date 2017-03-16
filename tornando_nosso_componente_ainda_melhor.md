# Tornando nosso componente ainda melhor

Podemos tornar nosso botão ainda melhor ativando ou não a lógica de confirmação:

```js
// alurapic/client/app/botao/botao.component.ts 

import { Component, Input, Output, EventEmitter } from '@angular/core';

@Component({
    moduleId: module.id,
    selector: 'botao',
    templateUrl: './botao.component.html'
})
export class BotaoComponent {

    @Input() nome: string = 'Ok';
    @Input() estilo: string = 'btn-default';
    @Input() tipo: string = 'button';
    @Input() desabilitado: boolean = false;
    @Output() acao = new EventEmitter();
    @Input() confirmacao: boolean = false;

    executaAcao() {

        if(this.confirmacao) {
            if(confirm('Tem certeza?')) {
                this.acao.emit(null); 
            }
            return; 
        }          
        this.acao.emit(null);
    }
}
```

Por fim, que tal usarmos nosso botão em CadastroComponent? Vamos substituir nosso botão Salvar pelo nosso novo botão:

```html
<! -- alurapic/client/app/cadastro/cadastro.component.html -->

<!-- código anterior omitido -->

<botao 
    nome="Salvar" 
    tipo="submit" 
    estilo="btn-primary" 
    [desabilitado]="!meuForm.valid">
</botao>
```

Agora temos um botão genérico que podemos usar em vários lugares da nossa aplicação.

### Obs: Dado do evento

```js
import { Component, Output, EventEmitter } from '@angular/core';

@Component({
  selector: 'meuComponente',
  templateUrl: './meu-component.html'
})
class MeuComponent { 

   @Output meuEvento = new EventEmitter();

   executaAcao() {
       // como dispara o evento aqui?
   }
}
```

No método executaAcao, como disparamos o evento meuEvento? Ele não receberá nenhum parâmetro ou null.

Quando um evento é disparado, podemos transferir com o evento um dado. Que tal vermos esse processo para sabermos ainda mais sobre eventos customizado?

Primeiro, vamos definir o tipo do nosso EventEmitter. Ele será do tipo number. É o tipo que definimos no generic do EventEmitter que define o tipo aceito pelo seu método emit:

```js
import { Component, Output, EventEmitter } from '@angular/core';

@Component({
  selector: 'meuComponente',
  templateUrl: './meu-component.html'
})
class MeuComponent { 

   @Output meuEvento = new EventEmitter<number>(); // tipando o EventEmitter

   executaAcao() {
       this.meuEvento.emit(10); // como nosso EventEmitter é do tipo number, podemos passar um número. Qualquer outra coisa geraria um erro de compilação.
   }
}
```

O template do nosso componente.

```html
<!-- meu-component.html -->
<button click="executaAcao()">Meu botão</button>
```

Dentro do template de outro componente qualquer, usamos nosso componente através do seu selector:

```html
<meuComponent meuEvento="metodoQualquerdoComponent($event)"></meuComponent>
```

Veja que o método recebe $event. Sendo assim, no método do componente se fizermos:

```js
metodoQualquerDoComponent(event) {

    alert(event); // exibe 10!
}
```
