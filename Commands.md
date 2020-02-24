Stub - Unfinished Page
# Contents
* [Info](Commands#Info)
* [Bank](Commands#Bank)
* [Currency](Commands#Currency)
* [Dev](Commands#Dev)
* [Integration](Commands#Integration)
* [Mail](Commands#Mail)
* [Shop](Commands#Shop)

[comment]: <> (Not yeah implemented. Loot)
# Info
Commands can run with the prefix `/rpg` or `/rpg_framework`.<br/><br/>
Commands parameters with angle brackets **<>** are required.<br/>
Commands parameters with square brackets **[]** are optional.<br/>
Commands parameters with vertical bars **|** show command options.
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
`/rpg dev sql <Database> <SQL>`<br/>
`/rpg dev make_example_files`

# Integration
`/rpg integration fantasticlib-import`<br/>
Imports player list from fantasticlib into the database.<br/>
Command for Faerun Heroes server only.

[comment]: <> (Not yeah implemented. `/rpg loot open_loot_editor` Loot)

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