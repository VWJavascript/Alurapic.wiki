# O menu da aplicação

Independente do escopo de uma aplicação elas devem ter um menu para auxiliar o usuário em sua navegação. Com nossa aplicação não será diferente. No entanto, onde adicionaremos esse menu? Que tal no template de App, antes da diretiva <router-outlet>? Dessa forma, o menu será exibido para todos os componentes carregados pelo sistema de rotas do Angular:

Agora, o template alurapic/client/app/app.component.html:

```html
<!-- alurapic/client/app/app.component.html -->

<nav class="navbar navbar-default">
    <ul class="nav navbar-nav">
      <li><a [routerLink]="['/cadastro']">Nova</a></li>
      <li><a [routerLink]="['']">Home</a></li>
    </ul>
</nav>
<router-outlet></router-outlet>
```

Agora nossa aplicação tem um menu!