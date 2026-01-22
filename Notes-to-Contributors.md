<p align="right"><em>… die Nachweisung des Schriftstellers, <br>
der ein jedes Wort gebraucht hat, eine <br>
chronologische Bestimmung enthalten müsse: <br>
es folgt also, dass nicht der erste, der beste; <br>
sondern der älteste als erste Auctorität <br>
für das Wort, das zur Sprache <br>
kommt, angeführt werden muss</em> <br>
<br>
<strong>—F. Passow</strong></p>

&nbsp;  
&nbsp;  
You are encouraged to start by picking an [open issue](https://github.com/t18d/HuangSupplement/issues) and request that it be assigned to you, or try your hand at one of the [draft entries](https://github.com/t18d/HuangSupplement/blob/main/scratch/wip.csv).

For things not covered here or in the Conventions, follow the _New Hart’s Rules_.

## Calendars

### year to year
Use Fang and Fang (2013) to convert years from the Chinese calendar. 

- Fang and Fang, 中國歷史紀年表 (Shanghai, 2013).

> [!WARNING]
> Do not confuse it with the similarly titled Wan, Wan and Ch’en (1978 and repr.), which is deliberately inaccurate, or Ch’en (2019), a mere compendium of monarchs.

### day to day
- [兩千年中西曆轉換](https://sinocal.sinica.edu.tw/) 

> [!TIP]
> See further Chang, ‘古代紀時考述’, 儒家典籍與思想研究, 9 (2017), 221–301.

## Diacritics

1. Check the code in https://www.unicode.org/charts/PDF/U0300.pdf
2. Convert to character using https://r12a.github.io/app-conversion/

**Example:**

1. ĕ̇
2. e + breve + dot
3. e 0306 0307
4. Convert as Hex/UTF-32

## Japanese lexicography, early

[_Genkai_](https://catalog.hathitrust.org/Record/008399961) | [Web _Genkai_](https://www.babelbible.net/genkai/genkai.cgi?mode=help&no=1)

[Japanese language studies in the Shōwa period: a guide to Japanese reference and research materials](https://quod.lib.umich.edu/c/cjs/ahc4455.0001.001/--japanese-language-studies-in-the-showa-period-a-guide)

[_Daijiten_](https://catalog.hathitrust.org/Record/007169330)

> Heibonsha, US access only

## editions of dictionary

If a word is first attested in a later edition of a dictionary, try and trace it to the earliest edition you can lay hands on.

Use [Uchida (2013)](http://hdl.handle.net/10112/7597) as a guide.

## joint authorship

Use an en-dash between names of joint authors:
```
…,汪榮寶–葉瀾『新爾雅·釋法』33,
```

## numerals

[On the “Hangzhou-style” Numerals in ISO/IEC 10646-1](https://unicode.org/L2/L2000/Hangzhou.pdf)

## periodicals

With byline:
```
…,"A. Williamson in『六合叢談』1/3, 7",…
```

* Year to be omitted because it’ll be in the Year column anyway.
* Cell to be quoted when it contains a comma.

Unsigned item:
```
…,"『六合叢談』1/8, 9",…
```

## pre-modern Chinese

Make sure you don’t [reinvent the wheel](https://t18d.github.io/HuangSupplement/pitfalls/#reinventing-the-wheel):

- Herforth, [Basic references for pre-Han and Han Chinese](https://github.com/t18d/HuangSupplement/blob/main/assets/Basic%20references%20for%20pre-Han%20and%20Han%20Chinese.pdf)†

- Karlgren, [Compendium of Phonetics in Ancient and Archaic Chinese](https://archive.org/details/Bulletin26/page/n250)

&nbsp;  
† These _supplement_ the grammars by Chou, Yang–He and Pulleyblank.

## punctuation

For Unicode lookalikes, use Latin punctuation in mixed contexts but [CJK punctuation](https://www.unicode.org/charts/PDF/U3000.pdf) in Chinese/Japanese-only contexts.

Use corner brackets instead of italics to cite Chinese titles.

## typography, transcribing

Scan:

![](https://github.com/user-attachments/assets/e97a5876-71a8-49c9-80d1-a0663a67d237)

CSV:
```
批判,/,verb,1916,批判<sup>新</sup> … 評騭,赫美玲『官話』s.v. Criticize,
```

### small caps

Scan:

<img src="https://github.com/user-attachments/assets/f1e3f177-b2b3-47ba-a818-34f270201fae" width=50%>

&nbsp;  
CSV:

```
Chorus, join
```

## western authors

Give the surname for books:
```
Ruggieri『天主聖教實錄』
```

Otherwise, add the initial(s):
```
…,"A. Williamson in『六合叢談』1/3, 7",…
```

## year of publication

Always record the year in which a source was first published. Periodical contributions, in particular, were sometimes republished in a book.

Where the year of composition is known to be different from that of eventual publication, record the former in parentheses after the latter.