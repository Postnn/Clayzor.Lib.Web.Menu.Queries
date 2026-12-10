# Общее меню запросов

Современный аналог legacy `Kesco.Lib.Web.Menu.Inventory.V4`. Сборка `Clayzor.Lib.Web.Menu.Queries` владеет данными и URL-композицией общего меню Inventory/Locations и зависит от визуальных компонентов Controls, доменных Entities и Settings.

- `ClayInventoryMainMenu` загружает `InventoryMenuData`, вычисляет доступность пунктов и использует `ClayNavigationMenu`.
- `InventoryMainMenuComposer` и `InventoryMenuUrlBuilder` не принадлежат Controls: они знают бизнес-данные `Запросы` и конфигурацию приложений.
- `ClayInventoryFormHelp` определяет справку автоматически по текущему URL; прикладные обёртки меню запрещены.
- Inventory и Locations ссылаются на эту сборку напрямую. Controls не ссылается на неё.
- Не добавлять сюда формы или общие визуальные контролы без отношения к меню запросов.
