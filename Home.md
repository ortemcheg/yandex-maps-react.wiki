## TODO
* Destroy the map when the YandexComponent gets unmounted
* Figure out a more efficient way to determine whether the ymaps API is ready. Should save some resources when rendering multiple maps on a single page. Although may not be necessary for two reasons: 
1. this.ymaps is just a reference to window.ymaps and don't consume as much memory as window.ymaps itself 
2. call to ymaps.ready() method is the only way to find out whether the API is ready
