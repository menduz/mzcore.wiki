Para crear un template en linea como si fuese uno hecho en jQuery basta con crear una instancia de esta forma `new mz.widgets.InlineTemplate('<div></div>')` dentro tenemos todos los métodos y propiedades de los Widgets. A este template lo podemos incluir dentro de otros como contenido o apendearlo a jQuerys o HTMLElements.
Esta técnica se utiliza para crear templates de **vista**, sólo se les puede actualizar el modelo.

```typescript
  var vista = new mz.widget.InlineTemplate(`
    <div class="{
      texto-rojo: Precio > 50, 
      texto-verde: Precio <= 50
    }">
      {NombreProducto} <b>$ {Precio.toFixed(2)}</b>
    </div>
  `);

  vista.appendTo("body");

  vista.setValues({
    NombreProducto: 'Bananas',
    Precio: 66
  }); 
  // --> <div class="texto-rojo">Bananas <b>$ 66.00</b></div>


  vista.set('Precio', 13);
  // --> <div class="texto-verde">Bananas <b>$ 13.00</b></div>
  //                       ^^^^^               ^^



```

Si en cambio queremos hacer uno con eventos tenemos que instanciar `mz.Widget` o `mz.widgets.BasePagelet`
La diferencia entre `Widget` y `BasePagelet` es que uno puede ser utilizado como componente para otros templates.

### BasePagelet

```typescript
class Profile extends mz.widgets.BasePagelet {
  constructor(){
    this.startComponent `
      <div>
        <span>{NombreUsuario}</span>
        <button onclick="{this.clickEditarPerfil}">Editar perfil</button>
      </div>
    `;
  }
  click_editar_perfil(e: mz.IMZComponentEvent){
     // document.location = 'profile/edit';
  }
}

let profileWidget = new Profile();
profileWidget.appendTo("body");

```

## Actualizar contenido con variables locales


```typescript
class Counter extends mz.widgets.BasePagelet {

  // declaramos la propiedad 'Segundos' de la clase y la adornamos con @mz.MVCObject.proxy, 
  // esto permite escuchar los cambios que se le hacen a la prop reemplazando la por getters y setters
  @mz.MVCObject.proxy
  Segundos: number;

  constructor(){
    this.startComponent `<span>Segundos: {Segundos}</span>`;
    this.Segundos = 0;
    setInterval(() => this.Segundos++, 1000);
  }
}

let theCounter = new Counter();
theCounter.appendTo("body");

```

# Crear un componente

```typescript

@mz.Widget.RegisterComponent("back-button")
export class BackButton extends mz.Widget {

    constructor(
      rootNode: HTMLElement, 
      attr: mz.Dictionary<any>, 
      children: mz.IChildWidget[], 
      extraTemplateParams: any, 
      parentComponent: any, 
      scope: any
    ) {
      super(rootNode, attr, children, extraTemplateParams, parentComponent, scope);
      this.setUnwrapedComponent(true);
      this.startComponent `
        <button onclick="{this.click}" class="btn">Atrás</button>
      `;
    }

    click() {
      if (app.routeHistory.length > 1)
        history.back();
      else
        app.navigate('index');
    }
};

var vista = new mz.widget.InlineTemplate(`
  <div> 
    <h1>Sección 2</h1>
    <back-button />
  </div>
`);

vista.appendTo("body");
```


Se utiliza el decorador `@mz.Widget.RegisterComponent(nombreDelTag: string)` para definir el nombre del tag para este widget. Luego en otros lugares donde se utilicen templates y aparezca el tag `<back-button>` se iniciará ese componente.

### Método setUnwrapedComponent(unwrap: boolean = false) 
Se llama al método `this.setUnwrapedComponent(true)` para decirle al Widget que no tiene que envolver al elemento DOM en un tag del tipo `<back-button>`, en cambio deja al elemento que definimos en el template. En este caso `<button class="btn">Atrás</button>`. 
Dandonos como resultado este HTML:

this.setUnwrapedComponent(**`true`**):

```html
  <div> 
    <h1>Sección 2</h1>
<!-- inicio del widget -->
    <button class="btn">Atrás</button>
<!-- fin del widget -->
  </div>
````
_* Los comentarios HTML son sólo informativos_

this.setUnwrapedComponent(**`false`**) (también es el valor por defecto)
```html
  <div> 
    <h1>Sección 2</h1>
    <back-button>
      <button class="btn">Atrás</button>
    </back-button>
  </div>
````
