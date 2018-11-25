# Custom Task1
Научиться работать с внешними api, директивами и разбивать все на компоненты
Видео как должно работать все приложение
https://vimeo.com/302554404

## level 1
* Добавить bootstrap

#### Полезные ссылки:
(Чтобы выполнить задания нужно их смотреть, иначе сложно будет)
https://loiane.com/2017/08/how-to-add-bootstrap-to-an-angular-cli-project/

* Добавить input автозаполнение аддресов и карту

Должно получиться так как на картинке.
![](https://image.ibb.co/hPbsVV/autocomplete-google.png)

![](https://image.ibb.co/cdZXxA/autocomplete-in-action.png)
#### Полезные ссылки: 
https://weburoki.pro/angular-google-maps
#### Примечание:
Может не появиться карта, тогда пропишите стили agm-map `widht: 100%` `height:400px`

*api key для гугла*: `AIzaSyBP7-l4zKw-h45i2fUnBtC5GePrakCa7X4`

* Добавить директиву и события прокрутки мыши вверх/вниз на гугл мап

Видео как должно работать
https://vimeo.com/302554279

#### Полезные ссылки: 
http://blog.sodhanalibrary.com/2016/10/angular-2-directive-for-mouse-wheel.html#.W_kJmnUzZCU

## Level 2
* Разбить на компоненты страницу

![](https://i.ibb.co/D5CXCDX/lesson2-1.jpg)

1 - это компонент гугл инпут.
2 - гугл мапс

* Построить взаимодействия через @Input() @Output() параметы, можно использовать как пример:
![](https://i.ibb.co/89WG4bp/level2-code.png)


## Level 3
Конечный вид, после выполнение level 3 должен выглядить, как на следующим видео: https://vimeo.com/302706506

* Добавить навбар в проект

![](https://i.ibb.co/ysFcHrt/navbar-description.jpg)

при нажатии на maps - происходит переход в адресной строке на /maps, а на /weather - weather,
Для этого нужно добавить routing в ваш проект.

* Добавить Сервис, который будет взаимодействовать с апи погоды

Сайт апи:  https://openweathermap.org/forecast5

А именно взять один запрос который получает, прогнозы погоды в течении недели в промежутке 3 часов.
(api.openweathermap.org/data/2.5/forecast?lat=35&lon=139&APPID=d46c1e8f5133268566fbfc7c2415d5ac&units=metric)

appId: `d46c1e8f5133268566fbfc7c2415d5ac`, вам нужно заменять в этом запросе параметры lat и lon

* Добавить angular/material в проект 

Добавить с помощью команды: `ng add @angular/material`

* Добавить классы WeatherForecastResponse и WeatherForecast

WeatherForecast:
```
{
    "coord": {
        "lon": -0.13,
        "lat": 51.51
    },
    "weather": [
        {
            "id": 721,
            "main": "Haze",
            "description": "haze",
            "icon": "50n"
        }
    ],
    "base": "stations",
    "main": {
        "temp": 7.18,
        "pressure": 1010,
        "humidity": 81,
        "temp_min": 6,
        "temp_max": 8
    },
    "visibility": 10000,
    "wind": {
        "speed": 5.1,
        "deg": 60
    },
    "clouds": {
        "all": 90
    },
    "dt": 1543083600,
    "sys": {
        "type": 1,
        "id": 5091,
        "message": 0.0036,
        "country": "GB",
        "sunrise": 1543044866,
        "sunset": 1543075197
    },
    "id": 2643743,
    "name": "London",
    "cod": 200
}
```

WeatherForecastResponse


```
{
    "cod": "200",
    "message": 0.0492,
    "cnt": 40,
    "list": //Массив WeatherForecast
    "city": {
        "id": 1851632,
        "name": "Shuzenji",
        "coord": {
            "lat": 34.9667,
            "lon": 138.9333
        },
        "country": "JP"
    }
}
```

* Отобразить список прогнозов с помощью mat-card и mat-table, как показано на видео. 
https://stackblitz.com/angular/dnbermjydavk?file=app%2Ftable-overview-example.html