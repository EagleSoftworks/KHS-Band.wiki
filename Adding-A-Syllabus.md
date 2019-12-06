## 📚 Changing / Editing / Adding A Syllabus

* All of the syllabi `.html` files are stored in the `/syllabi/` folder
* They are viewable with the `syllabus.html` page

### Adding a Syllabus
* The best way to add a syllabus is to first start in a google doc
* Once finished, the google doc can be downloaded as a messy `.html` file (this will need to be unzipped from the downloaded files)
* To clean this file, go to a `.html` file cleaner like [html-cleaner](https://html-cleaner.com/)
* Now cleaned, this code can be put into a `.html` file in the `/syllabi/` folder
   * This might need extra styling afterwards, such as: 
       * Adding `<ol>` and `<ul>`
       * Centering, italicizing, or bold text 
       * Adding header tags (as they don't carry over from the google doc)
       * Adding `<div>`s with the `.outline` class to emphasize certain sections
* To show this file, add an `<option>` in the `#syllabusInput` `<select>` in the `sylabus.html` file
   * The `value` attribute of the option must be the `.html` file name