This was inspired by ideas to help translators, but it could be effectively used by any writer.

## What it is
Main idea: Conveniently display useful information about words or phrases in a text being written.

This would be web-based (and could also be used on phones).

Possible ideas:
* Show how many search results the selected term has.
* Show dictionary definitions.
* Show synonyms or alternative terms.
* Show information (such as number of search results) about alternative terms.
* Convenient comparison of alternative words and their definitions.
* As an user-selected option, color code the text to show which terms don't have many search results, and which do.
  * Start with a default, but let users choose what quantities to use for each color.
* Allow users to upload a limited amount of text to search through to determine the frequency numbers instead of, or in addition to, using search results. This can be very significant for translators and others who want to write for a certain domain or in a certain style.
* Have all this happen when the user highlights a word or multiple words.
* The interface should display these things well (ambiguity++).
* Have an option to show another text at the left (such as a source text for translators).
* (If we want to go this route) Use a machine translation service to show and compare alternative translations of phrases.
* There are many more possibilities for this. Also, it only has to be as complicated as we make it be.

## Why it's useful
Translators: One of the main things I do as a translator, or even for other communicative purposes, is search for words or phrases on Google to see how common they are compared to other words or phrases. See [here](http://corpus.byu.edu/) for a list of other text analytics tools used for such purposes, such as the Google Books corpora. We want to quickly compare different terms, how common they are, their definitions, and synonyms, without going to another screen and copying and pasting (or typing) over and over. There are already professional translation tools that do a pretty good job of letting you see such information on one screen. Our task is to make this automatic, web-based, and _simple_.

Writers, students, poets: See previous paragraph.

## How it will be done
Use a free web search API, such as [FAROO] (http://www.faroo.com/hp/api/api.html).

To make it a better translation tool, we could use the [Microsoft Translator API] (https://www.microsoft.com/en-us/translator/translatorapi.aspx), also free, which offers a list of alternative translations, with rankings for how accurate each alternative is considered to be.

APIs can be used for dictionary definitions and synonyms as well (aka outsourcing). Which APIs are used now isn't particularly important.

## So?
Time is money for translators (and students writing essays), and a lot of money goes into translation. If this is done well, this could become a very popular tool, by many types of users.

## Interested individuals
1. Joshua Mathias
* Ken Reese
* Paul Soderquist
* Scott Hampton