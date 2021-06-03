## Slide conversion from html to pdf

* To convert slides to pdf, the slide deck can be opened in google chrome and then save them as PDF.

![Saving html slides as PDF using Google Chrome](https://github.com/svd09/glasgow_xaringan_light/blob/main/save.png)

* Another easy option is to use the **pagedown** library and _pagedown::print_chrome() function_. The input should be the html file and if output is left blank, the PDF is saved to the same folder location.

* If users incorporate customisation using the **xaringanExtra** package by _Garrick Aden‑Buie_, then, the Google chrome method may not work. In that case, _Garrick Aden-Buie_ provides a function [here](https://www.garrickadenbuie.com/blog/print-xaringan-chromote/) that can be used to save slides as PDF.