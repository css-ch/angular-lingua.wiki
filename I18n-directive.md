Usage
======

listed below are some basic usages of the i18n Directive.
For you to have the LOCALES variable available in your template you have to import it into object scope. You can see how it is done in the Getting started section.

Basic Example
------
```html
<p [i18n]="LOCALES.TITLE"></p>
```

Example with Parameters
------
```html
<p [i18n]="LOCALES.GREETING_MALE" [i18nParams]="{NAME: 'Hans Peter'}"></p>

```

Example with fixed language
------
```html
<p [i18n]="LOCALES.TITLE" i18nLanguage="ita"></p>
```

