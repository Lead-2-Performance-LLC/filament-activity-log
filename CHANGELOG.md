# Changelog

All notable changes to `ralphjsmit/laravel-filament-activitylog` will be documented in this file.

## 1.7.1 - 2024-08-27

- Fix: sort inline batch links to be first to link to parent activity

## 1.7.0 - 2024-07-10

- Feat: add support for item badges.
- Feat: add ability to modify activities callback without overriding entire logic.
- Fix: event descriptions html.

## 1.6.5 - 2024-07-04

- Feat: optimize timeline items for deleted records

## 1.6.4 - 2024-07-02

- Fix: potential error when using timeline action within custom Livewire component.

## 1.6.3 - 2024-07-01

- Feat: add ability to provide callbacks for custom causer names.
- Fix: usage of timeline action within custom Livewire components.

## 1.6.2 - 2024-06-11

- Fix: use policy to check for related record url permissions.

## 1.6.0 - 2024-06-05

- Feat: show related record title, automatic resource links.
- Feat: allow hiding attribute values in changes summary.

## 1.5.14 - 2024-05-17

- Feat: update search bar input component

## 1.5.13 - 2024-05-17

- Fix: improve design of searchable input where focus ring sometimes partially got cut off.
- Fix: add fallback for when causer does not have a name.
- Fix: accessing wrong translation key for a relationship.

## 1.5.12 - 2024-05-15

- Fix: edge case with subject scopes and deleted subjects.

## 1.5.11 - 2024-05-13

- Apply fix for duplicate batch groups also to timelines with a custom activity query.

## 1.5.10 - 2024-05-13

- Fix: sometimes only latest items showing in timeline.

## 1.5.8 - 2024-04-29

- Fix: make subject calls nullable.

## 1.5.6 - 2024-04-19

- Fix: activity items can assume labels

## 1.5.4 - 2024-04-17

- Fix: date/datetime casts with arguments.

## 1.5.3 - 2024-04-13

- Feat: add support for items/attributes changed to `null`.

## 0.1.5 - 2024-04-09

- Fix: improve native handling of JSON/array/collection casts.

## 1.5.2 - 2024-04-09

- Fix: improve native handling of JSON/array/collection casts.

## 1.5.1 - 2024-04-03

- Fix: call to getModel() on infolist timelines.

## 1.5.0 - 2024-03-29

- Feat: add support for related models.

## 1.4.1 - 2024-03-29

- Feat: improve auto-formatting of date/time.

## 1.4.0 - 2024-03-21

- Laravel 11.x Compatibility.

## 1.3.2 - 2024-03-02

- Fix: styling of custom empty state icons.

## 0.1.4 - 2024-02-12

- Feat: update styling voor empty state & secondary color.

## 0.1.3 - 2024-02-12

- Fix: modelLabel port.

## 0.1.2 - 2024-02-12

- Fix: Heroicon name not available in V3.

## 0.1.1 - 2024-02-12

- Fix: access unavailable form attribute.

## 1.3.1 - 2024-02-12

- Fix: issue with model label on empty state.

## 0.1.0 - 2024-02-10

- Feat: initial Filament V2 support.

## 1.3.0 - 2024-02-10

- Feature: allow full attribute casting!
- Feature: add support for custom model labels.
- Fix: causer with only first name or last name.
- Fix: error arguments for infolists.
