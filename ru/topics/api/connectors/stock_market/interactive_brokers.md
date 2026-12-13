# Interactive Brokers

**Interactive Brokers** \- торговая платформа предоставляет институционным и профессиональным трейдерам прямой доступ к ("онлайн") услугам по клирингу и исполнению сделок с широким спектром инструментов (включая акции, опционы, фьючерсы, форекс, фиксированный доход и фонды по всему миру).

До того, как приступить к написанию торговых роботов под текущую торговую платформу, рекомендуется ознакомиться с ссылками, приведенными в пункте [Коннекторы](../../connectors.md). 

## Настройка TWS Interactive Brokers

[Открыть счёт](https://stocksharp.com/s/fv5vDiv8/) · [Получить пробный доступ](https://stocksharp.com/s/qqB74WvL/)

1. Необходимо разрешить подключения от других программ (такие как торговый робот на [S\#](../../../api.md)). Для этого нужно открыть настройки через меню "File \-\> Global configuration...". В новом окне выбрать "Configuration \-\> API \-\> Settings":

   ![Настройки Interactive Brokers](../../../../images/interactive-brokers-settings.png)

2. Включить режим "Enable ActiveX and Socket Clients".
3. Рекомендуется также добавить адрес компьютера, на котором будет запускаться робот (локальный адрес \- 127.0.0.1). Это позволит не подтверждать каждый раз при запуске робота разрешение на его подключение в терминале.

## См. также

[Коннекторы](../../connectors.md)

[Графическое конфигурирование](../graphical_configuration.md)

[Сохранение и загрузка настроек](../save_and_load_settings.md)

[Создание собственного коннектора](../creating_own_connector.md)

[Заявки](../../orders_management.md)

[Создать новую заявку](../../orders_management/create_new_order.md)

[Создать новую стоп заявку](../../orders_management/create_new_stop_order.md)

[Инициализация адаптера Interactive Brokers](interactive_brokers/adapter_initialization_interactive_brokers.md)
