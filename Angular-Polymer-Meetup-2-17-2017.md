# 2/17/2017

#### Attended:
Alex, Anton, Wassim, Mark, Michael, Jai

# Topics:

- Currently held back at Polymer 1.(?) & Angular 2.2
  - Polymer 2 still only in preview (apis could drastically changed)
- Angular-Polymer-Renderer (was just a test repo) works with latest Angular (2.4.7)
  - Will be *merged* into 1 repo: Angular-Polymer

- **PolymerElement** might be removed temporarily until we can get it working
- [PolymerElement](https://github.com/platosha/angular-polymer/blob/master/src/polymer-element.ts#L68) currently doesn't work with AoT
- Anton walked through PolymerElement function
  - ~4 Directives (validation/form/change-detection)
  - Need to figure out a way to re-create these without being a Function (returning Directives)
    - We can't generate them at run-time, must be generated ahead of time. Must be static for AoT
    - Might need a tool to build-out all of them
    - JSON file where you register PolymerElements and then we generate them from there?
    - PolymerTeam uses some kind of tool to generate documentation?

- **Universal/Web-worker** compatibility
  - Have the library be ignored when rendering in those environments
  - `const Polymer: any = (<any>window).Polymer; // <-- will break Universal/web-workers`


- **(?)** Current/older implementation breaks Augury (due to `ng.probe`), does the new PolymerRenderer fix this?
  - [comment here on why](https://github.com/platosha/angular-polymer/issues/136#issuecomment-280680948)

# Summary:

- [`PolymerRenderer`](https://github.com/platosha/angular-polymer-renderer) merging to this repo here `angular-polymer`
  - PolymerRenderer itself is AoT compatible, if you don't use PolymerElement you'll be AoT compatible.
- Build-tool potentially needed to generate PolymerElement
- Try to get Rob Dodson to give insight on how we can proceed.
- Draft up a Design Doc.

