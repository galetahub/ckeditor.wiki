### Steps to add new skin to your `Ckeditor`:
 * Download the skin from [Here][1].
 * Place it under **`ckeditor/skins`** folder, if you dont have **`skins`** folder then you need create one.
 * Add below line to **`ckeditor/config.js`** file.

    `CKEDITOR.editorConfig = function (config) {
      config.skin = 'bootstrapck';
}`

   _Note: `bootstrapck` is the name of the skin._

 * Add `//= require_tree ./ckeditor` to your **`application.js`** file.
Also, you have to write `//= require_tree .` before `//= require_tree ./ckeditor` in order to complie and load other **`js`** files in the directory.

  [1]: http://ckeditor.com/addons/skins/all

