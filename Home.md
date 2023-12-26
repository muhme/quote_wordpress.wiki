# WordPress Plugin zitat-service, version 1.2.0 🇬🇧

The WordPress plugin displays a random quote from the collection of the user community [www.zitat-service.de/en/](https://www.zitat-service.de/en/). The selection of quotes comes from the five languages Deutsch 🇩🇪, English 🇬🇧, Español 🇪🇸, 日本語 🇯🇵 and Українська 🇺🇦. We have been online since 2007, free of charge and without advertising.

## Installation

* Download the plugin zip file from https://github.com/muhme/quote_wordpress/raw/main/dist/zitat_service_widget_1.2.0.zip
* Upload the plugin zip file by using WordPress backend | `Add Plugins` | `Upload Plugin`
* Install and activate the plugin `Zitat Service`

![plugin](https://github.com/muhme/quote_wordpress/assets/25269712/90528de6-bc90-43e8-8e82-6e3ad743f17f)

## Usage

You can insert a random quote into a post, page or your other website elements as the footer by using `+ add block`, using `[/] Shortcode` and type `[zitat_service]`:

![shortcode](https://github.com/muhme/quote_wordpress/assets/25269712/297a4f46-93c3-426f-bab3-419f51d53ad4)

The language for the quotes is taken from the frontend user locale. If no user is logged in, the site language is used. If the language is not supported, English is used.

You can explicit set the language with attribute parameter. E.g. to see quotes in German language use `[zitat_service language="de"]`. Available are: `"de"` – Deutsch 🇩🇪, `"en"` – English 🇬🇧, `"es"` – Español  🇪🇸, `"ja"` – 日本語 🇯🇵 and `"uk"` – Українська 🇺🇦.

## Styling

The displayed quote can be styled using Cascading Style Sheets (CSS). The DIV element of the `quote` class encloses the entire quote, where, for example, a border can be set. It contains two DIV elements of the classes `quotation` for the quote and `source` for author and source. In the following example, the standard decoration of the link (blue and underlined) is removed and the quote is displayed in black. The source (whether with or without a link) is then displayed in gray. Overall we have a lightgray background and 1 pixel rounded border:

![styled](https://github.com/muhme/quote_wordpress/assets/25269712/7d694cd3-035a-4e9c-b432-a23c6bedbf7a)

To do this, in the WordPress backend: `Appearance` | `Editor` | `🔍` | type `CSS` | and choose `Customize CSS`

Add and save the following lines:

```CSS
div.quote {
  border: 1px solid black;
  border-radius: 1em;
  padding: 1em;
  background: #eee;
  text-align: justify;
}
div.quote * a {
  text-decoration: none;
  color: black;
}
div.quote div.source, div.quote div.source a {
  color: gray;
}
```

## Limitations

This is an early version. Limiting the selection of quotations from a category, from an author or by an entering user is not yet possible. It will be implemented soon.

## Tickets

Is there a bug or is an improvement needed? Please create a GitHub [Issue](https://github.com/muhme/quote_wordpress/issues). 👍

