# Widget mz-repeat

Es un componente que se usa para observar cambios en colecciones y generar los templates para cada uno.

Requiere utilizar colecciones como listas para observar los cambios.

```typescript
interface IElementoEncontrado {
  Nombre: string;
  ID: number;
}

class Buscador extends mz.widgets.BasePagelet {

  list = new mz.collection<IElementoEncontrado>();

  constructor(){
    this.super();
    this.startComponent `
    <div>
      <div>
        <input onchange="{this.buscar}" placeholder="Search..."/>
      </div>
      <mz-repeat list="{this.list}" tag="ul">
        <li>
          #{scope.ID} - {scope.Nombre}
          <button onclick="{this.eliminarElemento}">Eliminar</button>
        </li>
      </mz-repeat>
    </div>
    `;


  }

  buscar(evt: mz.IMZComponentEvent){
     // En evt.$element esta el elemento jQuery que originó el evento, en nuestro caso <input ... />
     let searchTerm = evt.$element.val();

     // limpiamos la lista. 
     this.list.clear();

     // buscamos en la base de datos
     DataBase.search(searchTerm, (results) => {
       // cuando recibimos los resultados de búsqueda, los guardamos en la colección
       this.list.addRange(results);
     });
  }

  eliminarElemento(evt: mz.IMZComponentEvent){
    // en evt.data nos llega el scope del elemento que generó el evento
    let elementoClickeado : IElementoEncontrado = evt.data;
    DataBase.delete(elementoClickeado.ID);
  }

/**

Resultado esperado:

    <div>
      <div>
        <input oplaceholder="Search..."/>
      </div>
      <ul>
        <li>
          #1 - Aaaaaaa
          <button>Eliminar</button>
        </li>
        <li>
          #2 - Bbbbbbb
          <button>Eliminar</button>
        </li>
        <li>
          #3 - Ccccccc
          <button>Eliminar</button>
        </li>
        <li>
          #4 - Ddddddd
          <button>Eliminar</button>
        </li>
      </ul>
    </div>
*/

}
```

En los templates, dentro de los `<mz-repeat>` **`{scope}`** es una referencia al elemento iterado de la colección.

Cuando dentro de un `<mz-repeat>` se dispara un evento, el elemento iterado se envia junto con los eventos en el campo `event.data`.