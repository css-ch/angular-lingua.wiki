 The Translation Service makes it easy to translate Text at Runtime.

first, you have to inject it into your Component.

```typescript
constructor(private translationService: TranslationService) {}
```

Like with the other components you can give it variables that should be replaced and a fixed language.

```typescript
  basicExample() {
    const result = this.translationService.get(LOCALES.TITLE);
    console.log(result);
  }

  exampleWithParameters() {
    const result = this.translationService.get(LOCALES.GREETING_MALE, {NAME: 'Hans Peter'});
    console.log(result);
  }

  examplesWithFixedLanguage() {
    const result = this.translationService.get(LOCALES.TITLE, {}, 'ita');
    console.log(result);
  }
```