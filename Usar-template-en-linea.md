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
  }); // --> <div class="texto-rojo">Bananas <b>$ 66.00</b></div>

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
```