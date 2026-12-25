# Создание собственного индикатора

**Дизайнер** предоставляет две возможности создания своего индикатора:

- через [код](../strategies/using_code/csharp/create_own_indicator.md)
- через [подключение dll](../strategies/using_dll/create_element_and_indicator.md)

## Как найти индикатор после добавления

Выберите реализацию на [C#](../strategies/using_code/csharp/create_own_indicator.md), [F#](../strategies/using_code/fsharp/create_own_indicator.md), [Python](../strategies/using_code/python/create_own_indicator.md) или [из библиотеки](../strategies/using_dll/create_element_and_indicator.md). После успешной компиляции откройте схему, добавьте стандартный кубик **Индикатор** и найдите свой класс в списке типов. Проверьте значение на первой полной серии, затем перезапустите расчёт. Для проверки сброса исходный период и данные должны остаться прежними.
