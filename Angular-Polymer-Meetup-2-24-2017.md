# 2/17/2017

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

- Custom property support in Angular 2+
  - Style isEqualsCustom needs to be added otherwise inline `<style>` things get lost

- Databind Object or Array to Polymer (it checks to see if it's different)
  - Rob suggested passed a new Object or copy of an object

# Current Major pain-points between Angular-Polymer integration:

  @platosha / Anton can you list some here as well?
  - 
  - Paper checkbox example, bi-directional binding in Angular2 `[(checked)]` doesn't match paper-checkbox events.

# Summary:

- Missing links: **Event Mapping, Styling, ShadyDOM issues**
- Test out Angular2/Polymer2 together to see if it helps the integration
- Meet up sometime to look through some Angular2-Polymer2 examples and roadblocks we're facing.