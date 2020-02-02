Example Cost

Item costing 1 Common currency.
```json
{"currency": {"currency": "Common", "amount": 1}}
```

Item costing 1 stick.
```json
{"items": [{"item": {"id": "minecraft:stick", "damage": 0}, "matchMeta": true, "matchNBT": false}]}
```

Item costing 1 Common currency and 1 stick.
```json
{"items": [{"items": [{"item": {"id": "minecraft:stick", "damage": 0}, "matchMeta": true, "matchNBT": false}]}], "currency": {"currency": "Common", "amount": 1}},
```

Item costing 1 skull of player Notch.
```json
{"items": [{"item": {"id": "minecraft:skull", "damage": 0, "nbt":{"SkullOwner": "Notch"}}, "matchMeta": true, "matchNBT": false}]}
```