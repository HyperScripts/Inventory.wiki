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
exports['[HS]Inventory']:getPesoSuportado(player, 'donut', 1) -- elemento player, nome item, quantidade
```

# ❓Exemplos via comando de como utilizar:

### ⚒ Comando de giveItem + notify

```lua
addCommandHandler('giveitem', function( player, cmd, item, quantidade )
    if item and quantidade then
        local inventory = exports['[HS]Inventory']
        inventory:giveItem(player, tostring(item), tonumber(quantidade))
        inventory:notify_item(player, item, tonumber(quantidade), 'Recebido')
        iprint(''..quantidade..'x do item '..item..' setado com sucesso.')
    else
        iprint("Digite /giveitem + item + quantidade")
    end
end)
```

### ⚒ Comando de takeItem + notify

```lua
addCommandHandler('takeitem', function( player, cmd, item, quantidade )
    if item and quantidade then
        local inventory = exports['[HS]Inventory']
        inventory:takeItem(player, tostring(item), tonumber(quantidade))
        inventory:notify_item(player, item, tonumber(quantidade), 'Retirado')
        iprint(''..quantidade..'x do item '..item..' retirado com sucesso.')
    else
        iprint("Digite /takeitem + item + quantidade")
    end
end)
```

### ⚒ Comando de getItem

```lua
addCommandHandler('getItem', function( player, cmd, item )
    if item then
        local inventory = exports['[HS]Inventory']
        local quantidade = inventory:getItem(player, tostring(item))
        iprint('Você possui '..quantidade..'x do item '..item..'.')
    else
        iprint("Digite /getItem + item")
    end
end)
```

### ⚒ Comando de getItemExists

```lua
addCommandHandler('verifyItem', function( player, cmd, item )
    if item then
        local inventory = exports['[HS]Inventory']
        local verify, item_config = inventory:getItemExists(player, tostring(item))
        if verify then
            iprint("Este item existe")
         else
            iprint("Este item não existe")
        end
    else
        iprint("Digite /verifyItem + item")
    end
end)
```

### ⚒ Comando de getInformations

```lua
addCommandHandler('getInformations', function( player )
  local inventory = exports['[HS]Inventory']
  local informations = inventory:getInformations(player)
  if informations then
        iprint(informations[1]['account'], informations[1]['kg'], informations[1]['max'])
    else
        iprint("Não há dados na tabela [informations] para este player")
    end
end)
```

### ⚒ Comando de getPlayerKilos

```lua
addCommandHandler('getPlayerKilos', function( player )
  local inventory = exports['[HS]Inventory']
  local verifyKilos = inventory:getPlayerKilos(player)
  if verifyKilos then
        iprint("Sua mochila aceita mais items.")
    else
        iprint("Sua mochila está com o peso máximo permitido.")
    end
end)
```


### ⚒ Comando de getAllItens

```lua
addCommandHandler('getAllItens', function( player )
  local inventory = exports['[HS]Inventory']
  local getItems = inventory:getAllItens(player)
  if getItems then
        for i = 1, #getItems do 
            iprint('Item: '..getItems[i]['item']..' - Quantidade: '..getItems[i]['quantidade'])
        end
    else
        iprint("Sua mochila está com o peso máximo permitido.")
    end
end)
```

### ⚒ Comando de getAllItensAccount

```lua
addCommandHandler('getAllItensAccount', function( player, cmd, account )
  if account then
  local inventory = exports['[HS]Inventory']
  local getItems = inventory:getAllItens(player, account)
  if getItems then
        for i = 1, #getItems do 
            iprint('Item: '..getItems[i]['item']..' - Quantidade: '..getItems[i]['quantidade'])
        end
    else
        iprint("Sua mochila está com o peso máximo permitido.")
      end
    else
        iprint('Digite /getAllItensAccount + account')
    end
end)
```