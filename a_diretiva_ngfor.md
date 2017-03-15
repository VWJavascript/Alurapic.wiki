# A diretiva ngFor

Agora, para que possamos criar um **FotoComponent** para cada item da nossa lista de fotos, usamos a diretiva **ngFor** do Angular. Atenção, veja que ela começa com *:

```html
<div class="jumbotron">
    <h1 class="text-center">Alurapic</h1>
</div>
<div class="container">
   <foto *ngFor="let foto of fotos" url="{{foto.url}}" titulo="{{foto.titulo}}"></foto>
</div>
```

Excelente. Agora é praticar para fixar tudo o que foi aprendido neste capítulo.