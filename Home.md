# **Coders Bots**
![logo](https://i.ibb.co/cr8KJTz/banner-twitch.png)

Bienvenido a la guía básica de  [`DiscordJS-guia-basica-13`](https://github.com/Coders-Bots/DiscordJS-guia-basica--V13-)!

> Necesites como mínimo [NodeJS v16](https://nodejs.org/es/)

> Esta guía esta inspirada y creada en la versión de [Discord.JS@13.3.1](https://www.npmjs.com/package/discord.js) `versión testeada con el repositorio`

## Ejemplo de config.json
```json
{
    "client":{
        "token": "TOKEN",
        "owner": "OWNER ID",
        "devs": ["ID1", "ID2", "ETC"],
        "default_prefix": "!"   
    },
    "slash":{
    "mode":{
        "dev":{
            "enabled": true,
            "GuildID": "ID_DEL_SERVIDOR_DE_TEST"
        }
    }
    }
}
```

## Base de Comandos normales
```js

const Discord = require('discord.js');
const config = require("../../config.json")

module.exports = {
    name: "",
    alias: [""],
    description: "",
    devs_execute: false, //si es true solo los devs ejecutaran esto
    args: false, // mandara un mensaje diciendo que necesita argumentos/textos para el comando
    usage: "", // el modo de uso del comando solo lo que requiere
    category: "", // prox para el help con autoconstrucción
    permissions: "", // permisos del usuario que necesita para ejecutar el comando debe estar en ingles y en mayúsculas
    cooldonw: 3,//segundos que demora para volver a ejecutar el comando
    permissionsme: "",//permisos del bot para ejecutar el comando
    guildOnly: false,// si es true solo se puede usar el comando en un servidor si es false no se podra usar en MD

  async execute(message, args, client) {
          //lo que pasa cuando se ejecute el comando
  }
}
```

## Base de Slashs Commands
```js
const { Client, CommandInteraction } = require("discord.js");
const Discord = require('discord.js');

module.exports = {
    name: "",
    description: "",
    userperm: [""],
    botperm: [""],
    owneronly: false,
   
    run: async (client, interaction) => {
      
    },
};
```
