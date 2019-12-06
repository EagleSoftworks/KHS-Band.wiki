## 🎵 Adding A Song To `library-data.js`

Songs are organized in alphabetical order by title in `library-data.csv`.

* A new song can be added to the file by following this template on a `new line`:

```
number,title,composer,arranger,band
```
* The number of the song stored in the physical library can be put in place of `number`.
* The name of the song can be put in place of the `title`.
* The composer of the song can be put in place of the `composer`, or `n/a` if there is no composer.
* The arranger of the song can be put in place of the `arranger`, or `n/a` if there is no arranger.
* The 'band' is used to sort which library the music is stored in, so it must be `Concert`, `Marching`, or `Drumline`
   * This is case-sensitive, so remember the capital letter at the beginning!
---
* Don't forget to remove any extra commas that are in the title, as these will mess up the `.csv` file's storage!
* Leave no spaces after each comma (especially on the `band`!), as this will also mess up the `.csv` file's storage!