New banks can be added by creating JSON files in the bank directory.

## Json File Properties.
`name`<br/>
Name of the mail system.

`depositCost`<br/>
Cost to deposit items. (see [cost](Cost) for formatting)

`withdrawCost`<br/>
Cost to withdraw items. (see [cost](Cost) for formatting)

`tabSlotCountWidth`<br/>
The number of slots wide each bank tab has.

`tabSlotCountHeight`<br/>
The number of slots high each bank tab has.

`tabStartingCount`<br/>
The number of tabs the players bank will start with. Setting to 0 may cause issues.

`tabMaxCount`<br/>
The maximum number of tabs that a player can have.

`tabIconIndex`<br/>
The icon index used for bank tab icons.

`tabUnlockCosts`<br/>
An array of costs to unlock each tab. **tabMaxCount** - **tabStartingCount** to work out the array size. (see [cost](Cost) for formatting)

## Example JSON File.
```json
{
  "name": "Bank Of Economy",
  "depositCost": {},
  "withdrawCost": {},
  "tabSlotCountWidth": 9,
  "tabSlotCountHeight": 4,
  "tabStartingCount": 1,
  "tabMaxCount": 6,
  "tabIconIndex": 14,
  "tabUnlockCosts": [
    {"items": [], "currency": {"currency": "Common", "amount": 100}},
    {"items": [], "currency": {"currency": "Common", "amount": 250}},
    {"items": [], "currency": {"currency": "Common", "amount": 500}},
    {"items": [], "currency": {"currency": "Common", "amount": 1000}},
    {"items": [], "currency": {"currency": "Common", "amount": 2500}}
  ]
}
```