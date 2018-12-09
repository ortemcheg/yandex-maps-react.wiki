## TODO
* Destroy the map when the YandexMap component gets unmounted
* Figure out a more efficient way to determine whether the ymaps API is ready. Should save some resources when rendering multiple maps on a single page. Although may not be necessary for two reasons: 
1. this.ymaps is just a reference to window.ymaps and don't consume as much memory as window.ymaps itself 
2. call to ymaps.ready() method is the only way to find out whether the API is ready
* Throw an error when the API key the user provides is not valid
* Destroy the map every time the YandexMap component gets updated
* Enable users to chose between map, satellite and hybrid views [see](https://tech.yandex.ru/maps/doc/jsapi/2.1/dg/concepts/map-docpage/#map__parameters)
