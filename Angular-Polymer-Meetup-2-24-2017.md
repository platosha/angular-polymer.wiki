# 2/24/2017

#### Attended:
Alex, Anton, Marc, Wassim, Mark, Michael, Rob, Stephen

# Topics:

- Adding CircleCI 
- Wassim showed injecting Polymer elements within Component creating <link> tags
- Come up with Design Doc
  - Everyone try to come up with an experiment, meet next week to see how they're working
- Gave breakdown to Rob Dodson & Stephen Fluin about the project, goals, problems we're facing.
  - Stephen & Rob suggested a single Directive that potentially patches these events?
  - Also that we should try to **integrate with Polymer2 instead of Polymer1** with this.
    - Polymer2 should fix some of the issues we're facing.
    - Polymer2 releasing in March.
- Discussed Style & ShadyDOM things Angular-Polymer tries to patch

- Custom CSS property support in Angular 2+
  - Style "is=custom-style" needs to be preserved to work with Polymer

- Databind Object or Array to Polymer (it checks to see if it's different)
  - Rob suggested passed a new Object or copy of an object

# Current Major pain-points between Angular-Polymer integration:

The following concerns using Polymer elements inside Angular components. Using Angular inside Polymer was not considered yet.

  - Paper checkbox example, bi-directional binding in Angular2 `[(checked)]` doesn't match paper-checkbox events. ([plunker](https://plnkr.co/edit/1sUkMO?p=preview))
  - Polymer v1’s shady DOM issues, for example, paper-dropdown-menu in Angular 2 component template does not display `.dropdown-content`.
  - `<template>` elements are not available inside Angular 2 component templates: iron-list requires wrapping itself with template into another Web Component, otherwise Angular eats up the template. (This issue was not solved in this project).
  - Angular => Polymer propagation for deep changes of Object and Array properties: using iron-list in Angular 2 to display an Array of items, the Array and item changes from Angular 2 are not automatically displayed in iron-list, calls like `ironList.notifyPath('items')` are required.
  - Styling Polymer elements from Angular 2 component styles:
    - Polymer v1, by default, requires `<style is="custom-style">` for using custom CSS properties and mixins.
    - Angular 2, by default, runs its style processing for component template, the 'is' attribute gets lost.

# Summary:

- Missing links: **Event Mapping, Styling, ShadyDOM issues**
- Test out Angular2/Polymer2 together to see if it helps the integration
- Meet up sometime to look through some Angular2-Polymer2 examples and roadblocks we're facing.