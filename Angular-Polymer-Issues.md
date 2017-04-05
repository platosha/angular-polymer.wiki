Using Polymer in Angular
========================

# Issues and workarounds

1. [Event mismatch in two-way binding](#event-mismatch-in-two-way-binding)
2. [`<style is="custom-style">` loses `is` attribute](#style-iscustom-style-loses-is-attribute)
3. [Shady DOM Issues](#shady-dom-issues)
4. [`<template>` elements](#template-elements)
3. [Deep change detection for Arrays and Objects](#deep-change-detection)

## Event mismatch in two-way binding

Angular's [two-way data binding](https://angular.io/docs/ts/latest/guide/template-syntax.html#!#two-way) does not work with the majority of Polymer's properties, primarily due to mismatch in event names.

Angular's two-way "banana in a box" data binding syntax only works for property/event pairs that follow a particular naming convention: for a property named `x` it expects event named `xChange`. Polymer's property change notification events follow [its own convention](https://www.polymer-project.org/1.0/docs/devguide/data-system#change-events) - `x-changed`. Consequently, Angular's two-way data binding does not work with the majority of Polymer's properties (including those in Paper elements). For example, for [`<paper-checkbox>`](https://www.webcomponents.org/element/PolymerElements/paper-checkbox/paper-checkbox), two-way binding to `[(checked)]` does not work, as the event Angular is listening to (`checkedChange`) doesn't match any of the events that `<paper-checkbox>` produces (`checked-change`, `iron-change`, `change`). Note that the shape of the event object is another potential issue: two-way binding (it it were to observe the event), would assign the event object directly to the property, while in case of e.g. `checked-changed` the value of interest is actually in `$event.detail.value`.

Note that this is not really specific to Polymer: any element (or web component) that does not issue `xChange` events won't work with Angular two-way data binding. More generally, conventions for event names and shapes are likely to break down at technology boundaries. The best approach - especially at technology boundaries - would be to avoid relying on convention for event names (and shapes) to begin with, and use explicit property and event binding instead. (Incidentally, Polymer's own two-way binding - which faces similar dilemma - provides a way to specify a [custom change event name](https://www.polymer-project.org/1.0/docs/devguide/data-binding#two-way-native) for exactly this reason; does not seem to fully address the shape issue, though ...)

Applies to: Angular 2+ and Polymer 1.x & 2.x. Neither Angular two-way data binding nor Polymer are likely to change their event naming (and shaping) conventions.

### Workarounds
- Don't use Angular's two-way data binding, which relies on event naming convention, and use explicit property and event binding instead. For example, for paper-checkbox, use `[checked]="v" (checked-changed)="v = $event.detail.value"` (could also listen to `iron-change` or `change`; note that their event shape is different) ([plunker](https://plnkr.co/edit/1sUkMO?p=preview))
- Or, use `angular-polymer`: it listens to property`-changed` events and emits appropriate property`Change` events. Note that it uses `EventEmitter` and sets payload to `event.detail.value`. (changeEventsAdapterDirective [doc](https://github.com/platosha/angular-polymer/blob/master/docs/api.adoc#features), [source](https://github.com/platosha/angular-polymer/blob/master/src/polymer-element.ts#L112))

## `<style is="custom-style">` loses `is` attribute

When `<style is="custom-style">` ([documentation](https://www.polymer-project.org/1.0/docs/devguide/styling#custom-style), [API](https://www.polymer-project.org/1.0/docs/api/custom-style)) is used within Angular component styles, `is` attribute gets lost. Angular, by default, runs its style processing for component template, inserting `<style>` without any attributes into the main document. As a result of this some special features of Polymer's styling system won't be available for these styles, namely:

- These styles will leak into local DOM of other elements
- Global custom CSS properties and mixins defined in these styles won't get applied

Applies to: Angular 2+ and Polymer 1.x (and probably 2.0)

### Workarounds

- Don't use `<style is="custom-style">` in Angular component styles. Instead, keep them in the main document (possibly via a [style module](https://www.polymer-project.org/1.0/docs/devguide/styling#style-modules)), where they won't be subject to Angular style processing.
- In browsers that support CSS properties [natively](http://caniuse.com/#feat=css-variables), one can use that instead (set `lazyRegister` and `useNativeCSSProperties` to `true` in [Polymer settings](https://www.polymer-project.org/1.0/docs/devguide/settings)). This won't help with custom CSS mixins, which are supported by the Polymer’s custom properties shim.
- Or, use `angular-polymer`: it adds the missing `is="custom-style"` to styles inserted by Angular ([source](https://github.com/platosha/angular-polymer/blob/master/src/polymer-element.ts#L21)).

## Shady DOM Issues

Polymer v1’s shady DOM issues, for example, paper-dropdown-menu in Angular component template does not display `.dropdown-content`.

## `<template>` elements

`<template>` elements are not available inside Angular component templates: iron-list requires wrapping itself with template into another Web Component, otherwise Angular eats up the template. (This issue was not solved in this project).

## Deep Change Detection

When using data binding to Array or Object, deep changes are not detected and not propagated to Polymer elements. Deep changes are those that don't affect the reference (of Array or Object), e.g. adding an item to an Array with Array.push, or changing a key within an Object. For example, when using `iron-list` in Angular to display an Array of items, the Array and item changes from Angular are not automatically reflected in `iron-list`.

Both Angular change detection and Polymer's dirty checking rely on references, and won't detect deep changes, which makes binding to arrays and objects a little tricky. Note that this issue is bigger that Angular or Polymer: How can any web component know when a subproperty of an object or array has changed, unless you give it an explicit signal?

Applies to: Angular 2+ and Polymer 1.x & 2.x

### Solutions

- The easiest way to make it work is to ensure the reference itself changes, one way or another, for example by creating a new copy of the array, e.g. `myList = myList.slice()`. This change will be detected by Angular (causing it to set the property on the element) and recognized as a change by Polymer.
- If the the original mutation is under one's control, one could use Polymer's [array mutation methods](https://www.polymer-project.org/1.0/docs/devguide/model-data#array-mutation) directly, after getting a reference to the Polymer element (using template variables and `@ViewChild`). For example, if you have a reference to `iron-list` in `myList`, `this.myList.nativeElement.push('items', newItem)` will work.
- Alternatively, one can notify Polymer of [array mutations](https://www.polymer-project.org/1.0/docs/devguide/model-data#notifysplices) or [subproperty changes](https://www.polymer-project.org/1.0/docs/devguide/model-data#notify-path) after the fact.
- For Polymer 2.0, instead of passing a copy of an object, another option is just to call the setter again. For example: 
`myElement.someArray.push('foo'); myElement.someArray = myElement.someArray;` That will poke Polymer's data binding system and make it detect the change. Note that Angular won't call the setter for you, since it won't detect the reference change.
- `angular-polymer` automates much of this by setting up custom change detection (via [`ngDoCheck` lifecycle hook](https://angular.io/docs/ts/latest/api/core/index/DoCheck-class.html)) that checks whether Arrays or Objects have changed and notifies Polymer property paths as needed. ([notifyForDiffersDirective documentation](https://github.com/platosha/angular-polymer/blob/master/docs/api.adoc#features), [source](https://github.com/platosha/angular-polymer/blob/master/src/polymer-element.ts#L183))
