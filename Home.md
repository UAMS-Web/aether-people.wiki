Written against v0.5.4.

`uams-web/aether-people` is a Statamic add-on for UAMS sites. It holds the `people` collection and its blueprints, the lenses that render one canonical person differently on each site, the fieldtypes for names and role titles, the tools editors use to keep the collection clean, and the clinical provider layer behind the Find a Doc API.

This wiki holds the documentation: a walkthrough, guides by task, the reference and troubleshooting. The [README](https://github.com/UAMS-Web/aether-people#readme) keeps the requirements and installation.

## Getting started

*   [Installation (README)](https://github.com/UAMS-Web/aether-people#installation): add the package to a Statamic install.
*   [Walkthrough](Walkthrough): publish a researcher profile and see the checks behind it.

## Guides

*   [Merging duplicate people](Merging-duplicate-people): retire duplicates and redirect them to one entry.
*   [Reviewing gender overrides](Reviewing-gender-overrides): decide whether an editor's gender value stands against Workday's.
*   [Limiting an editor to their organizations](Limiting-an-editor-to-their-organizations): scope a user group to the people in certain organizations.

## Troubleshooting

*   [Troubleshooting](Troubleshooting): one entry per symptom, with its cause and fix.

## Reference

*   [Reference](Reference): the map of the reference pages below.
*   [Configuration](Configuration): every config key and environment variable.
*   [Lenses](Lenses): routes, gates and templates.
*   [Fieldtypes](Fieldtypes): the five fieldtypes.
*   [Tags and modifiers](Tags-and-modifiers): the Antlers tag, modifiers and query scope.
*   [Computed fields](Computed-fields): the derived people fields.
*   [Control Panel tools](Control-Panel-tools): merge, widgets, permissions, editing scope and Workday locks.
*   [Find a Doc API](Find-a-Doc-API): the provider endpoints and eligibility rules.
*   [Blueprints and fieldsets](Blueprints-and-fieldsets): the blueprints, tabs, fieldsets and views.
*   [Host bindings](Host-bindings): what the host application supplies.

## Project

*   [Project](Project): where the add-on is developed and how to report a problem.
