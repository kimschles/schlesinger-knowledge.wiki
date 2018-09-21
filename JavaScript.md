## Tips to Reduce the Amount of JS in your App

* Hardware acclerated CSS 
* Use newer CSS features
    * [You can make a modal with just HTML and CSS](https://codepen.io/chicagoing/pen/EedGMz) 
    * Scroll snap 
    * From [Google Developers Scroll Snap](https://developers.google.com/web/updates/2018/07/css-scroll-snap)

```<style>
#gallery {
  scroll-snap-type: x mandatory;
  overflow-x: scroll;
  display: flex;
}

#gallery img {
   scroll-snap-align: center;
}
</style>

<div id="gallery">
  <img src="cat.jpg">
  <img src="dog.jpg">
  <img src="another_cute_animal.jpg">
</div>``` 

* Server-rendered apps