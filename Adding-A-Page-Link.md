## 🔗 Changing / Adding A Page Link

Links to each page can be found in `index-buttons.html` and in `navigation.js`.

* Start with this template code for an index link in `index-buttons.html`:

```html
<div class="index">
    <a href="#" onclick="loadPage('page.html')">
        <h2>title</h2>
    </a>
</div>
```
* Pick a title for the page and enter it into the the `<h2>` tag
* Put the `HTML` file name into the `<a>` tag.
---
* In `navigation.js`, put the selected title into the `navTitles` array.
* Put the `HTML` file name into the `navLinks` array in the same index as the title in the `navTitles` array.
* In `styles.css`, calculate the height of `#navBtn:hover #navigation` by multiplying `41px` by the number of total links.
   * This needs to be calculated without `calc()` because Edge doesn't transition well with that function.