## 🎵 Adding A Song To `library-data.js`

Songs are organized in alphabetical order in `library-data.js`.

* A new song can be added to the `songs` array in `library-data.js` with this template:

```javascript
{
    title: "song name",
    composer: "composer name",
    arranger: "arranger name"
},
```
* The name of the song can be put in place of the `"song name"`.
* The composer of the song can be put in place of the `"composer name"`, or `"n/a"` if there is no composer.
* The arranger of the song can be put in place of the `"arranger name"`, or `"n/a"` if there is no arranger.
* Don't forget the quotes around each string and the commas after the `title` and `composer`.
* If the new song has a song before it, remember to add commas after the closing curly brackets.