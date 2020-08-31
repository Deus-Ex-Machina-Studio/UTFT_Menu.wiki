Используется для осуществления перехода между страницами.

Функции: 
```c++
PAGES::Init(Page** getPages); // Принимает массив страниц из PagesList.h
PAGES::Awake(); // Вызывает функцию Awake() у всех страниц
PAGES::ChangePageFormName(const char* name); // Смена страницы по имени
PAGES::UpdateCurrentPage(); // Вызывает функцию Awake() у текущей страницы
```