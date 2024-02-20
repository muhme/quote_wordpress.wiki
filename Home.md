# Zitat-Service WordPress Plugin, version 1.3.0 🇬🇧

The WordPress plugin `Zitat-Service Random Quote` displays a random quote from the collection of the user community [zitat-service.de](https://www.zitat-service.de/en/). The selection of quotes can be limited to one of the five languages, one of the over 500 authors, one of the over 500 categories, or the quotes set by the users themselves. We have been online since 2007, free of charge and without advertising.

> [!NOTE]
> There is a WordPress 6.4 demo site using the plugin: [wp-demo.zitat-service.de](https://wp-demo.zitat-service.de/index.php)

## Installation

The review of the plugin has not yet been completed and it is therefore not yet available in the WordPress Plugin Directory, but you can download and install it from file:
* Download the plugin zip file from https://github.com/muhme/quote_wordpress/releases/download/1.3.0/zitat-service-random-quote.zip
* Upload the plugin zip file by using WordPress backend | `Add Plugins` | `Upload Plugin`
* Install and activate the plugin `Zitat-Service Random Quote`

![plugin_en](https://github.com/muhme/quote_wordpress/assets/25269712/d287c0e6-fdc4-4e3e-9de0-c55817b76da8)

## Usage

You can insert a random quote into a post, page or other elements of your website, such as the footer, by adding a `Random Quote` block:

![add_en](https://github.com/muhme/quote_wordpress/assets/25269712/fcc9f8db-00f0-47b3-bcc8-9cc859844f70)

You can configure the selection of quotes according to language, category, author of the quote and user who entered the quote. An asterisk `*` is available for all selections, which means that everything is used. For the languages you can also choose `Fontend`, this means the language is taken from user frontend. If the language is not supported is falls back to English. The following sample shows quotes from the categoy `Dance` in the English language.

<img width="750" alt="select_de" src="https://github.com/muhme/quote_wordpress/assets/25269712/889a5392-cd81-4d6b-9854-0d304085b735">

## Styling

You can design the quote in many different ways. Firstly, you can use the standard functions of the block editor for style such as colour, typography and dimensions. The following example uses the background colour RGB `AAFF0033` and inner spacing `1`:

![styling_1](https://github.com/muhme/quote_wordpress/assets/25269712/58f5d31d-1c3a-49ec-b763-fc4708c77f0d)

Secondly, you can also use the formatting of the WordPress `Quote` block. First insert a `Quote` block and then a `Random Quote` block inside it. With the `Twenty Twenty-Four` theme, the outer `Quote` block uses italic text and rounded corners. The following example also has the background colour RGB `00FFFF33` and `Align text center` set:

![styling_2](https://github.com/muhme/quote_wordpress/assets/25269712/92a4e955-1d20-4652-8738-c14f4c241c71)

Thirdly, you can use Cascading Style Sheets (CSS). The DIV element of the `quote` class encloses the entire quote, for example to set a margin. It contains the DIV elements `quotation` for the actual quote and `source` for the author and source. In the following example, the standard decoration of the link (blue and underlined) is removed and the quote is displayed in black. The source (whether with or without a link) is then displayed in grey. Overall, we have a light grey background and a 1 pixel wide border with round corners:

![styling_3](https://github.com/muhme/quote_wordpress/assets/25269712/7d694cd3-035a-4e9c-b432-a23c6bedbf7a)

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

## API zitat-service.de

The Joomla module fetches all data from [api.zitat-service.de](https://api.zitat-service.de/). Terms of use and privacy statement can be found in the [Imprint](https://www.zitat-service.de/en/start/contact).

The random quotes on the frontend of the WordPress website are fetched by PHP code that runs on the WordPress server. This means that the process of retrieving quotes does not involve tracking or recording any user-specific data. Instead, it operates within the server environment, ensuring user privacy and compliance with guidelines that prohibit tracking users without their consent.

The displayed quotes, along with their respective authors and sources, are linked externally to websites such as zitat-service.de and Wikipedia to provide users with additional context and information. It's important to note that all external links are activated only after manual verification by the admin team at zitat-service.de, ensuring the reliability and accuracy of the linked content.

## Error Situations

<details>
  <summary>Error fetching quote</summary>

***

If fetching the quote from [api-zitat-service.de](https://api-zitat-service.de) on the frontend website has a problem, this error is displayed. By example in [playground.wordpress.net](https://playground.wordpress.net) environment where the PHP server backend does not support network connections:

``` 
Error fetching quote
```

:point_right: Check network connectivity on server side.

***

</details>





<details>
  <summary>404 – No quote found for given parameters</summary>

***

The parameters are AND-combined. If you combination result in no quote there is an error. 

The parameters are combined in such a way that all conditions must be met. If your combination of parameters does not find any quotes, this error is shown. For example there are no quotes from Douglas adams in the Agriculture category:

``` 
Error: 404 – No quote found for given parameters: categoryId=151 (Agriculture), authorId=345 (Douglas Adams).
```

:point_right: Choose asterix `*` for `Category` to show quotes from Douglas Adams.

***

</details>

## Tickets

Is there a bug or is an improvement needed? Please create a GitHub [Issue](https://github.com/muhme/quote_wordpress/issues). 👍

