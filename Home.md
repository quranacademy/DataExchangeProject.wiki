# Content of QuranDataExchange standards and definitions

- [**Translation distribution standards**](/quranacademy/QuranDataExchange/wiki/Translation-distribution-standards)
- [**Quran meta data**](/quranacademy/QuranDataExchange/wiki/Quran-meta-data)
- [**Style Guide**](/quranacademy/QuranDataExchange/wiki/Style-Guide)

# TODO

- [ ] Ayat, word by word standard description
- [x] Delimiter for csv-files
> Actually any delimiter can be used because a text containing the delimiter can be putted into double quotes, i.e. like `a,b,"some,text,with,comma"`. See more [here](https://en.wikipedia.org/wiki/Comma-separated_values#Basic_rules). But it is better to use Tab, since it's the less probable to appear in a text and hence less confusing.
- [x] 'Merge' symbol for word by word translation
> For sequence of words sharing one translation, first word(s) in the sequence must have `+` as a translation. This symbol (`+`) indicates that translation of the word is merged with the next word. `+` is chosen by analogy with http://corpus.quran.com data. The common translation must be written in the last word in the sequence. That is because it is easier to handle programmatically, rather than conversely: first word with translation and the others with `+`. 
- [ ] footnotes coding and symbol
> For footnotes, one popular format is double brackets E.g. [[ <FOOTNOTETEXT> ]], or we can use what markdown uses ^[footnote]
- [ ] Metadata for mushafs
- [ ] Riwayah, since some translations will likely be based on a riwayah other than Hafs (e.g. the Berber translation is likely based on Warsh or Qaloon). If this is not set then Hafs is assumed.
- [ ] Suwar, an array of the translated surah names, since each translation usually has its own translation of them.
