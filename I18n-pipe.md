Usage
======

listed below are some basic usages of the i18n Pipe.
For you to have the LOCALES variable available in your template you have to import it into object scope. You can see how it is done in the Getting started section.

Basic Example
------
```html
<p>
  {{ LOCALES.TITLE | i18n }}
</p>
```

Example with Parameters
------
```html
<p>
  {{ LOCALES.GREETING_MALE | i18n: {NAME: "Hans Peter"} }}
</p>
```

Example with fixed language
------
```html
<p>
  {{ LOCALES.TITLE | i18n: {} : 'ita' }}
</p>
```

