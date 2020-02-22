New mail systems can be added by creating JSON files in the mail directory.

## JSON File Properties.
`name` - Name of the mail system.

`character_limit` - Max number of character allowed in a mail message.

`currency` - Name of the currency this mail system uses.

`message_cost` - The cost to send a message. (see [cost](Cost) for formatting)

`attachment_cost` - The cost of each attachment. (see [cost](Cost) for formatting)

`inbox_size` - The maximum number of messages the inbox can display.

`max_attachments` - The maximum number of attachments a message can have.

`sending_enabled` - If false only creative mode players will be able to send messages.

`allow_sending_to_self` - Can players can send message to themself.

`mailbox_flag_render` - Should the mailbox block render it's flag.

`mailbox_flag_render_distance` - How far away is the mailbox flag rendered in blocks.

`chat_notification_at_login` - Display a chat message to the user when they login if they have mail.

`chat_notification_on_new_message` - Display a chat message to the user when they get mail.

`cost_algorithm` - JavaScript used to calculate the cost of sending a message. Functions are **getAttachmentCount**, **getStackSize(index)** and **getStackValue(index)** see [Value](Value),

`gui_icons`

## Example JSON File.
```json
{
  "name": "Main",
  "character_limit": 500,
  "currency": "Common",
  "message_cost": 15,
  "attachment_cost": 50,
  "inbox_size": 50,
  "max_attachments": 9,
  "sending_enabled": true,
  "allow_sending_to_self": false,
  "mailbox_flag_render": true,
  "mailbox_flag_render_distance": 32,
  "chat_notification_at_login": true,
  "chat_notification_on_new_message": true,
  "toast_notification_at_login": true,
  "toast_notification_on_new_message": true,
  "cost_algorithm": "var result = function() {return ($messageCost + $attachmentCost * $attachmentCount)};",
  "gui_icons": [
    {
      "gui_class_paths": ["net.minecraft.client.gui.GuiChat", ""],
      "anchor_horizontal": "right",
      "anchor_vertical": "top",
      "offset_horizontal": -3,
      "offset_vertical": 3,
      "icon_index": 19,
      "icon_alpha": "0.75"
    },
    {
      "gui_class_paths": ["net.minecraft.client.gui.inventory.GuiInventory"],
      "anchor_horizontal": "center",
      "anchor_vertical": "center",
      "offset_horizontal": 76,
      "offset_vertical": -70,
      "icon_index": 19,
      "icon_alpha": "0.75"
    }
  ]
}
```