# Email Extractor (Поиск email-адресов в тексте)

Простая консольная программа на C++ для поиска и извлечения всех адресов электронной почты из заданного текста с помощью регулярных выражений.

## Что делает программа

1. Принимает строку с произвольным текстом.
2. Использует регулярное выражение (`std::regex`) для поиска паттернов, соответствующих формату email-адресов (`имя@домен.зона`).
3. Перебирает все найденные совпадения в тексте через `std::sregex_iterator`.
4. Выводит список найденных адресов в консоль.

## Пример работы

**Входной текст:**
> You can contact us at support@example.com or sales@company.org. For personal inquiries, email john.doe123@gmail.com

**Вывод в консоль:**
```text
Found emails:
support@example.com
sales@company.org
john.doe123@gmail.com
```

## Требования и запуск

Для компиляции требуется компилятор с поддержкой стандарта **C++11** или выше (GCC, Clang, MSVC).

### Сборка и запуск (GCC / Clang):
```bash
g++ -std=c++11 main.cpp -o email_extractor
./email_extractor
```
