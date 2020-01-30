# Mail JSON File
New mail systems can be added by creating json files in the mail directory.
***
## Json file properties.
`name` - Name of the mail system.

`character_limit` - Max number of character allowed in a mail message.

`message_cost` - The cost to send a message. (see [cost](c))

`attachment_cost`

`inbox_size`

`max_attachments`

`sending_enabled`

`allow_sending_to_self`

`mailbox_flag_render`

`mailbox_flag_render_distance`

`chat_notification_at_login`

`chat_notification_on_new_message`

`cost_algorithm`

`gui_icons`

***
Example json file.
```json
{
  "name": "Main",
  "character_limit": 500,
  "message_cost": {"items": [], "currency": {"currency": "Common", "amount": 15}},
  "attachment_cost": {"items": [], "currency": {"currency": "Common", "amount": 50}},
  "inbox_size": 50,
  "max_attachments": 9,
  "sending_enabled": true,
  "allow_sending_to_self": false,
  "mailbox_flag_render": true,
  "mailbox_flag_render_distance": 32,
  "chat_notification_at_login": true,
  "chat_notification_on_new_message": true,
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