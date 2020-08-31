Используется для осуществления перехода между страницами.

```c++
PAGES::Init(Page** getPages); // Принимает массив страниц из PagesList.h
```
```c++
PAGES::Awake(); // Вызывает функцию Awake() у всех страниц
```
```c++
PAGES::ChangePageFormName(const char* name); // Смена страницы по имени
```
```c++
PAGES::UpdateCurrentPage(); // Вызывает функцию Awake() у текущей страницы
```