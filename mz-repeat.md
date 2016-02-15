# `<mz-repeat>` component

The mz-repat component instantiates it's content once per item in a collection. Each template instance has its own `scope`, which is a reference to the collection's object.

Inside the template you can use the `scope` accessor to read the state and generate the view.

Changes on scope item are not observed directly, you should tell the collection that the item was updated via `collection.update(collection Item)` though.

## User events

Every user event (click, keypress, etc) inside a instantiated template emits a event of kind `IMZComponentEvent`, and the `scope` reference is stored on `event.data`

## Search example

```typescript
interface IFoundElement {
  Name: string;
  ID: number;
}

@mz.Widget.Template(`
    <div>
      <div>
        <input onchange="{this.search}" placeholder="Search..."/>
      </div>
      <mz-repeat list="{this.list}" tag="ul">
        <li>
          #{scope.ID} - {scope.Name}
          <button onclick="{this.deleteItem}">Delete</button>
        </li>
      </mz-repeat>
    </div>
`)
class Searcher extends mz.widgets.BasePagelet {

  @mz.MVCObject.proxy
  list = new mz.Collection<IFoundElement>();

  search(evt: mz.IMZComponentEvent){
     // evt.element stores the HTMLElement which triggered the event, in our case <input ... />
     let searchTerm = evt.element.value;

     // we clear the list
     this.list.clear();

     // perform the search on a store
     DataBase.search(searchTerm, (results) => {
       // inject the results on this.list
       this.list.addRange(results);
     });
  }

  deleteItem(evt: mz.IMZComponentEvent){
    // In evt.data we have the object reference to the instantiated template's scope
    let clickedElement : IFoundElement = evt.data;
    this.list.remove(clickedElement);
    DataBase.delete(clickedElement.ID);
  }

/**

Expected result:

    <div>
      <div>
        <input placeholder="Search..."/>
      </div>
      <ul>
        <li>
          #1 - Aaaaaaa
          <button>Delete</button>
        </li>
        <li>
          #2 - Bbbbbbb
          <button>Delete</button>
        </li>
        <li>
          #3 - Ccccccc
          <button>Delete</button>
        </li>
        <li>
          #4 - Ddddddd
          <button>Delete</button>
        </li>
      </ul>
    </div>
*/

}
```