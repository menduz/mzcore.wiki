# Built in attributes

## `visible`
```html
<div visible="{Math.random() > 0.5}">foo</div>
```
Defines if a element is hidden or not, appends or removes `hidden` prop to the target element, also `aria-hidden` and a custom class, by default `mz-hidden`. You are able to customize the custom hidden class by 
```typescript
MzVisibleDirective.vendorHiddenClass = 'hidden-css-class'
```

### Final result
visible=`true`
> ```html
<div>foo</div>
```

visible=`false`
> ```html
<div hidden="hidden" aria-hidden="true" class="mz-hidden">foo</div>
```

## `mz-model`
Described in [Forms -> mz-model](https://github.com/menduz/mzcore/wiki/Forms#mz-model-attribute)

## `tag`
Replaces the name of a widget with the provided value.
Example: 

```xml
<mz-repeat tag="ul" list="{ ['one', 'two'] }">
  <li>{scope}</li>
</mz-repeat>
```
Would be rendered as
```xml
<ul>
  <li>one</li>
  <li>two</li>
</ul>
```

## `mz-raw`
The content of the widget would be replaced by the value of the attr

```typescript

@Example.Template(`
  <div mz-raw="{this.response}">
  </div>
`)
class Example extends mz.widgets.BasePagelet {
  @Example.proxy
  response: string = '<b>Hello world!</b>'
}

```
Would be rendered as
```xml
<div>
  <b>Hello world!</b>
</div>
```

If you use this template without `mz-raw` instead:
```typescript

@Example.Template(`
  <div>
    {this.response}
  </div>
`)
class Example extends mz.widgets.BasePagelet {
  @Example.proxy
  response: string = '<b>Hello world!</b>'
}

```
It would be rendered as
```html
<div>
  &lt;b&gt;Hello world!&lt;/b&gt;
</div>
```