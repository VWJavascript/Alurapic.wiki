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