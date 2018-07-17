This page is a step-by-step for contributors to add a new definition source from scratch.
# Table of Contents
* [Language](#language)
* [DictionaryType](#dictionarytype)
* [Vocabulary](#Vocabulary)
* [Search Result](#search-result)
* [Match Type](#match-type)
* [Web Page](#web-page)
* [Search Provider](#search-provider)
* [Settings](#settings)

## Language
* First, add a value to the enum class Language for the primary language of the definition source.
* For example, Sanseido.biz is focused on Japanese, so there is a "JAPANESE" enum.
* Add a switch case for the enum, returning the related dictionary type's class, if it did not already exist.

## Dictionary Type
* Create a folder for the primary language of the definition source, ideally as a two letter code (eg. Japanese => jp) in the app/java/data/vocab/ folder.
* Create a enum class named ($PRIMARYLANAGUAGE)DictionaryType.java, and add the options newly available from the source, if they do not already exist.
* Implement the DictionaryType class under app/java/data/models. This includes two methods, toDisplayText, and toKey. Display text will be used on the UI, and toKey will be used in the database.
* If it is a new Dictionary Type, add it to the final static field the DictionaryTypes.java class (note the s).

## Match Type
* If it does not exist, create a sub folder named search under app/java/data/vocab/($PRIMARYLANGUAGE)/ (eg. app/java/data/vocab/jp/search).
* Create a new subfolder under the search subfolder for the new provider.
* Follow the same steps of DictionaryType, name and place it under the new provider's folder.

## Vocabulary
* In the correct language folder under app/java/data/vocab, create a ($PRIMARYLANGUAGE)Vocabulary.java file.
* This class should implement the Vocabulary class (app/java/data/models/Vocabulary.java).
* The fields should be self-explanatory. If some of the fields are not relevant to the primary language of the class, simply return an empty string or something else as desired.

## Search Result
* Create a ($PROVIDER)SearchResult.java file.
* Implement the SearchResult interface, which consists of only two methods: getVocabulary and getRelatedWords.
* getVocabulary should return a Vocabulary object, created earlier.
* getRelatedWords should return a list of RelatedWordEntry (See RelatedWordEntry under app/java/data/vocab/RelatedWordEntry.java). This is only relevant if the provider displays related words, so an empty list is also fine if it is not applicable.

## Web Page
* Add a new class under the provider's folder. Extend WebView and implement DictionaryWebPage (under models).
* This class should take a parameter of OnJavaScriptComplete, and call onJavaScriptCompleted when the page has finished loading.

## Search Provider
* Create a class by the name of the provider, and extend SearchProvider.
* Look at app/java/data/models/search/sanseido/Sanseido.java as an example.

## Settings
* Edit app/res/values/arrays, making sure that the index of the entry added corresponds correctly to each other.
* Add the name of the search provider to pref_search_provider_entries
* Add the class name to pref_search_provider_values
* Add the entries and values for dictionary type and match type

## Test everything and make sure new bugs weren't introduced
* There will be because I haven't discretized the dictionary and match type arrays. SoonTM
