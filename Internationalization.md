The Internationalization (i18n) system is one of the more complex elements on the system. The ultimate difficulty is balancing developer experience against future extensibility. I hope the architecture resulted in an uncompromising solution.

It has to solve the following text challenges:

# Dynamic Content
Dynamic content is content which is directly related to raw data such as labels and numbers. Working with it is easy in general as the only thing which has to be done is retrieve it from the database. Some of the text does however put forward an extra challenge as occasionally, there are multiple versions of the same text. For example the source is sometimes an acronym; other times not. Adding a new field for each case like this is ridiculously tedious and adds a needless amount of database work.

The solution was to add an extra column to the unified translations table called "type" which describes the type of the text, whether it is an acronym or not, if it is meant for the index page or the measure page and so on. It can be infinity extended without any addition work.

<table>
<tr><th colspan="4">Translation</th></tr>
<tr><th>TranslationId</th><th>Language Code</th><th>Type</th><th>Text</th></tr>
<tr><td>1</th><th>EN</th><th>Datatool</th><th>Hello World</th></tr>
</table>

Any time a source is requested by the system, all variants are returned. It is up to the consumer to figure out which language and type it wants.

On the back-end, it may be accessed using the `.Get((Language Code, Type))` notation. If the `Type` is left to be null, it returns the first match for the language.

```cs
string text = translatable.Get(("EN", "Datatool"));
```

On the front-end, specifying the language is not necessary as it is always informed of the current language code through Redux. Usage is similar:

```js
let text = i18n(translatable, "Datatool");
```

# Static Content
Static content is content which is either plain text or plain HTML with no dynamic content. It is however not devoid of logic as it still needs to output content in the correct language.

This is done at the razor templating level:

```c#
@if (Model.LanguageCode == "FR")
{
  <p>Centre de la surveillance et de la recherche appliquée, Agence de la santé publique du Canada.Cadre d'indicateurs des maladies chroniques et des blessures : édition @edition. Ottawa (Ont.), @edition.</p>
}
else
{
  <p>Centre for Surveillance and Applied Research, Public Health Agency of Canada. Canadian Chronic Disease Indicators, @edition Edition. Ottawa (ON), @edition.</p>
}
```

# Mixed Content
Mixed content is content which is mostly static, but has dynamic content mixed in. It cannot be generated in the razor templates and the mixed-in content has to dynamically update and cannot be embedded into the React front-end as it varies between pages.

The decided approach was to allow translatable objects to have substitutions.

```js
let translatable = { "(EN, )": "My name is {name}"};
i18(translatable, undefined, {name: "John Doe"}) // My name is John Doe
```

# Markup Content
Putting HTML into the database is a no-no. It does not belong. Outputting HTML strings is at best a formatting issue and at worst a security vulnerability.

The solution is using a lightweight regex to convert a small and extensible markup language into HTML.

```tex
<MiniTex>
Hello\superscript{world}
</MiniTex>
```

```html
<span>Hello<sup>world</sup></span>
```

While it is conceptually inspired by LaTeX, it does not attempt to implement the spec. Nothing similar has been needed on the front-end.

Behind the scenes, it escapes the HTML, inserts new HTML and prints out raw HTML where all previously included symbols were escaped.