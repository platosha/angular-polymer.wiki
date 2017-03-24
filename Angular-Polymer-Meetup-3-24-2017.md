# 3/24/2017

#### Attended:
Anton, Marc

# Topics:

- CircleCI works properly now
- Angular 2 / Polymer 2 integration
  - Swapping out polymer for polymer 2 does not work out of the box
  - DOM alone should work fine
- ShadowDOM Renderer
  - `paper-avatar` issue persists. If a direct attribute is assigned in the DOM: `<paper-avatar directAttr>` then the Shadow DOM support breaks
- iOS support
  - Works fine if `enableProductionMode` is called
  - If web app is run in dev mode then safar/chrome crashes after a couple of minutes (out of RAM)

# Next steps

- @platosha paper-avatar issue (https://github.com/platosha/angular-polymer/issues/141)
- @platosha Release ShadowDOM renderer
- @BorntraegerMarc Document renderer
- @BorntraegerMarc test out angular 4 when rederer is ready

# Roadmap

  - After ShadowDOM Renderer is released focus on AoT capabilities
  - Stop Polymer 1 integration and focus on Polymer 2
  - Start redesign library for polymer 2 integration
  - Considering replacing asci docs with normal Markdown