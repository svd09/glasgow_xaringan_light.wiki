* Users are advised to create a new project for each slide deck

* After creating a new project, users can select the lightTheme template from the list of templates available in Rmarkdown.

* Apart from the skeleton.Rmd file, the package also contains images and .css files for styling. Therefore, users will be directed to create a named folder.

* In this folder, the following files should be available to users:
  - skeleton.Rmd
  - glasgow_light.css
  - image_title.css
  - plain_title.css
  - blockquote.css
  - outline.css
  - logos.jpg
  - timage.jpg
  - UoG_keyline.jpg


* Users not familiar with the xaringan package should review the following useful links:

   - [This is a link to the chapter on the **xaringan** library.](https://bookdown.org/yihui/rmarkdown/xaringan.html) 

   - [This is a link to the official documentation on **xaringan**.](https://slides.yihui.org/xaringan/#1)
 
   - [This is a link to the **xaringan** wiki page. It provides tips regarding use as well as further customisation](https://github.com/yihui/xaringan/wiki) 

   - [This a link to the **remark.js** wiki. Xaringan uses the framework of **remark.js**, so that users can work in R and use Rmarkdown syntax with **remark.js** working _under the hood_. However, if users want a more in-depth understanding, they can puruse this link.](https://github.com/gnab/remark/wiki) 

   - [This is a template created by Garth Tarr for the University of Sydney. Some of the customisation used in this package have been picked up from his package.](https://garthtarr.github.io/sydney_xaringan/#1) 

* Knitting the template will create the slide deck in html format 

* Users should at least use the **glasgow_light.css** as that contains the font, colors and other specifications like images, logo etc. Depending upon the title slide format, users should include either the **image_title** or the **plain_title**. _Blockquotes.css_ and _outline.css_ are optional. 

* Blockquotes allow for inserting bullet points or quotes into a colored box like this:



* Outline.css creates a colored tag with some text like this:


Both .css code is obtained from the excellent [sydney_xaringan package](https://github.com/garthtarr/sydney_xaringan)
