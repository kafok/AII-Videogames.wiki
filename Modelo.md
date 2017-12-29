Para generar la imagen desde [aquí](https://yuml.me/diagram/scruffy/class/draw)
```
[User|+username: String;+password: String],
[Game|+title: String;+description: String;+media: List(URL)],
[Category|+name: String],
[Plataform|+name: String;+image: URL],
[Valoration|+isPositive: Boolean],
[GamePlataform|+page: URL;+price: Integer],
[User]1-0..*[Valoration],[Valoration]0..*-1[Game],
[Game]1-0..*[GamePlataform],[GamePlataform]0..*-1[Plataform],
[Game]0..*-0..*[Category]
```

![](http://yuml.me/4d58e763.png)