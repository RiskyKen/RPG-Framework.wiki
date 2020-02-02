Stub - Unfinished Page
# Contents
* [Info](Commands#Info)
* [Bank](Commands#Bank)
* [Currency](Commands#Currency)
* [Dev](Commands#Dev)
* [Integration](Commands#Integration)
* [Loot](Commands#Loot)
* [Mail](Commands#Mail)
* [Shop](Commands#Shop)

# Info
Commands parameters with angle brackets **<>** are required.<br/>
Commands parameters with square brackets **[]** are optional.<br/>

# Bank
`/rpg bank reload`<br/>
Reloads all JSON files in the bank directory.

`/rpg bank open "<bank>" [target player]`<br/>
Opens the players bank.

# Currency
`/rpg currency reload`<br/>
Reloads all JSON files in the currency directory.

`/rpg currency add "<currency name>" <player> <amount>`<br/>
Adds the amount to the players currency.

`/rpg currency set "<currency name>" <player> <amount>`<br/>
Sets the players currency to this amount.

`/rpg currency remove "<currency name>" <player> <amount>`<br/>
Removes the amount from the players currency.

# Dev
**!! Developer commands - Do not use !!**<br/>
`/rpg dev sql-test`<br/>
`/rpg dev create-player-table`<br/>
`/rpg dev add-player`<br/>
`/rpg dev print-player-table`<br/>
`/rpg dev sql <SQL>`<br/>

# Integration
`/rpg integration fantasticlib-import`<br/>
Imports player list from fantasticlib into the database.<br/>
Command for Faerun Heroes server only.

# Loot
`/rpg loot open_loot_editor`<br/>
Unfinished do not use.

`/rpg loot db_test`<br/>
Developer command do not use.

# Mail
`/rpg mail reload`<br/>
Reloads all JSON files in the mail directory.

# Shop
`/rpg shop open <shop id> [target player] [source player]`<br/>
Open shop for a player.

`/rpg shop import_json`<br/>
Imports shop JSON files from the shops directory to the database.

`/rpg shop export_json`<br/>
Exports shops to shops directory as JSON files from the database.

`/rpg shop export_sql`<br/>
Exports shop data from the rpg database to the shops database.