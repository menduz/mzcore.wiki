# mz-model attribute

The `mz-model` attribute binds the `@mz.MVCObject.proxy value: any` property of a widget to a main component's property by name.

Example:

```typescript

@mz.Widget.Template(`
<div>
  <input mz-model="name" /> 
  <div>Hi: {this.name}</div>
</div>
`)
class Example extends mz.widgets.BasePagelet {
  @mz.MVCObject.proxy
  name: string;

  constructor(){
    super();
    this.name = 'Your name';
  }
}

```

You can also set the model as a property of an object:
```html
<input mz-model="user.name" />
```

```typescript

interface IUser { name: string; surname: string; }

@mz.Widget.Template(`
<div>
  <input mz-model="user.name" />
  <input mz-model="user.surname" /> 
  <div>Hi: {this.user.name} {this.user.surname}</div>
</div>
`)
class Example extends mz.widgets.BasePagelet {
  @Example.proxy
  user: IUser;
}
```

The behaviour of mz-model in this case is: 

```
IF !this.user THEN 
   SET this.user = {}

SET this.user.name = (input's value)

NOTIFY THAT this.user HAS CHANGED
```

# `MzInput` component
`mz.widgets.MzInput`


```typescript
export class MzInput extends mz.Widget {
  value: any;
  disabled: boolean;
  required: boolean;
  focus(): void;
  isValid(): boolean;
}
```
This base component allows you create custom inputs less or more complex, like a person selector with a popup-filter, then notify the custom value to a controller.

The only thing you have to do is change the `value` property of the instance. `mz-model`attribute does the rest.

```typescript

interface IPerson { name: string; surname: string; }

@UserSelector.Template(`
   <div class="{has-error: this.isInvalid()}">
    <input mz-model="value.name" />
    <input mz-model="value.surname" /> 
  </div>
`)
@UserSelector.RegisterComponent('user-selector')
class UserSelector extends mz.widgets.MzInput {
  @UserSelector.proxy
  value: IPerson;

  value_changed(newValue: IPerson, prevValue: IPerson){
    if(!newValue) return null;

    if( // if all values are null, then the value of this input should be null
      (typeof newValue.name != 'string' || newValue.name.length == 0)
      && 
      (typeof newValue.surname != 'string' || newValue.surname.length == 0)
    ) return null;

    return newValue;
  }

  isValid(){
    return !this.isInvalid();
  }

  private isInvalid() {
    return 
      (this.required && !this.value) 
      || 
      (this.value && (!this.value.name || !this.value.surname));
  }
}




@mz.Widget.Template(`
<div>
  <user-selector mz-model="user" /> 
  <div>Hi: {this.user.name} {this.user.surname}</div>
</div>
`)
class Example extends mz.widgets.BasePagelet {
  @Example.proxy
  user: IPerson;
}
```
