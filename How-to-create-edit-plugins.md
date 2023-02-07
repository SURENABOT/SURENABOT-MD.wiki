Surena is created using [Baileys](https://github.com/adiwajshing/Baileys) library and you can use the codes written in [Baileys](https://github.com/adiwajshing/Baileys) in Surena. But Surena also has easier shortcuts for coding and helps you to create/edit plugins in a few lines of codes instead of writing hundreds of lines of codes.

### Coding

Surena plugins work in two ways. The first method is using commands and the second method is without using commands. To activate the plugins using commands, you must send a message to the robot that has a Prefix at the beginning of your message and the desired command after that.

#### Using Commands

``` js
let handler = async (m, { text }) => {}

handler.help = ['The text shows in menu']
handler.tags = ['tag of plugin']
handler.command = ['command of plugin']
handler.description = ['description of plugin']
module.exports = handler
```