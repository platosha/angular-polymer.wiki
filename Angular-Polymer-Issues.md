Using Polymer in Angular
========================

# Issues and workarounds

1. [Event mismatch in two-way binding](#event-mismatch-in-two-way-binding)
2. [Custom CSS properties and mixins](#custom-css-properties-and-mixins)
3. [Shady DOM Issues](#shady-dom-issues)
4. [`<template>` elements](#template-elements)
3. [Change detection](#change-detection)

## Event mismatch in two-way binding

Angular's [two-way data binding](https://angular.io/docs/ts/latest/guide/template-syntax.html#!#two-way) does not work with the majority of Polymer's properties, primarily due to mismatch in event names.

Angular's two-way "banana in a box" data binding syntax only works for property/event pairs that follow a particular naming convention: for a property named `x` it expects event named `x`<b>`Change`</b>. Polymer's property change notification events follow [its own convention](https://www.polymer-project.org/1.0/docs/devguide/data-system#change-events) - `x`<b>`-changed`</b>. Consequently, Angular's two-way data binding does not work with the majority of Polymer's properties (including those in Paper elements). For example, for [`<paper-checkbox>`](https://www.webcomponents.org/element/PolymerElements/paper-checkbox/paper-checkbox), two-way binding to `[(checked)]` does not work, as the event Angular is listening to (`checkedChange`) doesn't match any of the events that `<paper-checkbox>` produces (`checked-change`, `iron-change`, `change`). Note that the shape of the event object is another potential issue: two-way binding (it it were to observe the event), would assign the event object directly to the property, while in case of e.g. `checked-changed` the value of interest is actually in `$event.detail.value`.

Note that this is not really specific to Polymer: any element (or web component) that does not issue `xChange` events won't work with Angular two-way data binding. More generally, conventions for event names and shapes are likely to break down at technology boundaries. The best approach - especially at technology boundaries - would be to avoid relying on convention for event names (and shapes) to begin with, and use explicit property and event binding instead. (Incidentally, Polymer's own two-way binding - which faces similar dilemma - provides a way to specify a [custom change event name](https://www.polymer-project.org/1.0/docs/devguide/data-binding#two-way-native) for exactly this reason; does not seem to fully address the shape issue, though ...)

Applies to: Angular 2.x + Polymer 1.x & 2.x. Neither Angular two-way data binding nor Polymer are likely to change their event naming (and shaping) conventions.

### Workarounds
- Don't use Angular's two-way data binding, which relies on event naming convention, and use explicit property and event binding instead. For example, for paper-checkbox, use `[checked]="v" (checked-changed)="v = $event.detail.value"` (could also listen to `iron-change` or `change`; note that their event shape is different) ([plunker](https://plnkr.co/edit/1sUkMO?p=preview))
- Or, use `angular-polymer`: it listens to property`-changed` events and emits appropriate property`Change` events. Note that it uses `EventEmitter` and sets payload to `event.detail.value`. (changeEventsAdapterDirective [doc](https://github.com/platosha/angular-polymer/blob/master/docs/api.adoc#features), [source](https://github.com/platosha/angular-polymer/blob/master/src/polymer-element.ts#L112))

## Custom CSS properties and mixins

Global custom CSS properties and mixins - that can be used for styling Polymer elements - don't get applied when defined within Angular component styles, even if defined within `<style is="custom-style">`.

Polymer’s custom properties shim (in use unless native support for CSS Properties is switched on) will only recognize globally defined custom properties and mixins if they are defined under `custom-style` element (`<style is="custom-style">`), as desribed [here](https://www.polymer-project.org/1.0/docs/devguide/styling#custom-style). The `'is'` attribute gets lost when Angular, by default, runs its style processing for component template; what gets inserted in the document is `<style>` without any attributes.

Applies to: Angular 2.x + Polymer 1.x (and probably 2.0)

### Workarounds

- Put these settings where they would not be subject to Angular style processing, e.g. in `<style is="custom-style">` in global HTML (possibly via a [style module](https://www.polymer-project.org/1.0/docs/devguide/styling#style-modules)). This way they will be recognized and respected by Polymer's custom properties shim.
- In browsers that support CSS properties [natively](http://caniuse.com/#feat=css-variables), one can use that instead (set `lazyRegister` and `useNativeCSSProperties` to `true` in [Polymer settings](https://www.polymer-project.org/1.0/docs/devguide/settings)). This won't help with custom CSS mixins, which are implemented in the shim.
- Or, use `angular-polymer`: it adds the missing `is="custom-style"` to styles inserted by Angular ([source](https://github.com/platosha/angular-polymer/blob/master/src/polymer-element.ts#L21)).

## Shady DOM Issues

Polymer v1’s shady DOM issues, for example, paper-dropdown-menu in Angular 2 component template does not display `.dropdown-content`.

## `<template>` elements

`<template>` elements are not available inside Angular 2 component templates: iron-list requires wrapping itself with template into another Web Component, otherwise Angular eats up the template. (This issue was not solved in this project).

## Change detection

Angular => Polymer propagation for deep changes of Object and Array properties: using iron-list in Angular 2 to display an Array of items, the Array and item changes from Angular 2 are not automatically displayed in iron-list, calls like `ironList.notifyPath('items')` are required.
