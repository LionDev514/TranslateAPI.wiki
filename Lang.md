Language List:
```java
        ENGLISH("English", "en"),
        RUSSIAN("Russian", "ru"),
        DUTCH("Dutch", "nl"),
        FRENCH("French", "fr"),
        GERMAN("German", "de"),
        ITALIAN("Italian", "it"),
        SWEEDISH("Sweedish", "sv"),
        SPANISH("Spanish", "es"),
        DANISH("Danish", "da"),
        PORTUGUESE("Portuguese", "pt"),
        HEBREW("Hebrew", "he"),
        FINNISH("Finnish", "fi"),
        GREEK("Greek", "el"),
        ICELANDIC("Icelandic", "is"),
        MALTESE("Maltese", "mt"),
        CROATIAN("Croatian", "hr"),
        CHINESE("Chinese", "zh"),
        THAI("Thai", "th"),
        LITHUANIAN("Lithuanian", "lt"),
        POLISH("Polish", "pl"),
        HUNAGRIAN("Hungarian", "hu"),
        ESTONIAN("Estonian", "et"),
        LATVIAN("Latvian", "lv"),
        ROMANIAN("Romanian", "ro"),
        CZECH("Czech", "cs"),
        SLOVAK("Slovak", "sk"),
        SLOVENIAN("Slovenian", "sl"),
        SERBIAN("Serbian", "sr"),
        MACEDONIAN("Macedonian", "mk"),
        BULGARIAN("Bulgarian", "bg"),
        UKRANIAN("Ukrainian", "uk"),
        GEORGIAN("Georgian", "ka"),
        VIETNAMESE("Vietnamese", "vi"),
        INDONESIAN("Indonesian", "id"),
        AFRIKAANS("Afrikaans","ar"),
        ALBANIAN("Albanian", "sq"),
        ARABIC("Arabic", "ar"),
        ARMENIAN("Armenian", "hy"),
        AZERBAIJANI("Azerbaijani","az"),
        BASHKIR("Bashkir","ba"),
        BASQUE("Basque","eu"),
        BELARUSIAN("Belarusian","be"),
        BENGALI("Bengali","bn"),
        BOSNIAN("Bosnian","bs"),
        CATALAN("Catalan","ca"),
        CEBUANO("Cebuano","ceb"),
        ELVIShSINDARIN("Elvish(Sindarin)","snj"),
        ESPERANTO("Esperanto","eo"),
        GALICIAN("Galician","gl"),
        GUJARATI("Gujarati","gu"),
        JAPANESE("Japanese","ja"),
        TURKISH("Turkish","tr");
```
shortName():
return the language short name, for example:
```java
String s=Lang.hortName(Lang.SPANISH);
```
forLangName():
return Lang, example:
```java
Lang l = Lang.forLangName("Spanish");
```
forShortString():
return Lang, example:
```java
Lang l = Lang.forShortString("es");
```

All methods throws YandexUnsupportedLanguageException 