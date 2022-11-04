# 📂 Todas as exports do inventário

```lua
exports['[HS]Inventory']:giveItem(player, 'donut', 100) -- elemento player, nome item, quantidade
exports['[HS]Inventory']:takeItem(player, 'donut', 100) -- elemento player, nome item, quantidade
exports['[HS]Inventory']:getAllItens(player) -- elemento player
exports['[HS]Inventory']:getAllItensAccount(account) -- conta do player.
exports['[HS]Inventory']:getItem(player, 'donut') -- elemento player, nome item.
exports['[HS]Inventory']:getItemExists('donut') -- nome item
exports['[HS]Inventory']:getInformations(player) -- elemento player
exports['[HS]Inventory']:getPlayerKilos(player) -- elemento player
exports['[HS]Inventory']:getFilterItem(player, 'drinks') -- elemento player, classe do item
exports['[HS]Inventory']:notify_item(player, 'donut', 100, 'Recebido') -- elemento player, nome item, quantidade, nome ação.
exports['[HS]Inventory']:closeInventory(player) -- elemento player.
```
