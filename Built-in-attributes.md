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