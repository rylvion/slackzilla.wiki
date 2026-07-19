# Adding a new command

> EDIT: for 

ok so u wanna add a command. cool.
here’s how u do it before u forget and cry later.

## STEP 1: adding a new entry
so first you have to go on `src/data/commands.json` and add a new entry on the format:

<div align='center'>
    <img width="541" height="299" alt="example of modular json enteries for adding commands with the format shown below" src="https://github.com/user-attachments/assets/46ef9504-5221-487b-8684-82e54a5b3737" />
</div>

```json
"[idk]": {
        "cmd": "/sz-idk",
        "description": "idk what this do",
        "category": "erm its rlly is smth isnt it",
        "file": "idk.js",
        "usage_hint": "<idk>"
    }
```
boom. u added it.
does it work? no. not yet. chill.

## STEP 2: creating file

go into `src/cmds/`  
make idk.js  

<img width="278" height="200" alt="vs code file directory adding new file called idk.js" src="https://github.com/user-attachments/assets/18150443-a7de-478b-8a9a-aba68e3290ae" />

stare at it for 5 minutes
then write something like this:

```js
// idk.js
// write whatevrer u want here idc
```

that’s literally it.
the command won’t magically work unless u actually code it but that’s a you problem.


okay actually, i am gonna give u a template for hte cmd only BECAUSE it follows a specific format and u might not know how to do it. so here’s a template:

<img width="962" height="301" alt="image" src="https://github.com/user-attachments/assets/f4c33db1-7fe0-4012-bb29-91fe3718487c" />

```js
// idk.js
// write whatever u want here idc

const { log } = require("../utils/logger")
const cmds = require("../data/commands.json")

module.exports = (app, meta) => {
    app.command(meta.cmd, async ({ ack, respond, command }) => {
        await ack()

        log.info("{user} used {cmd}", command)
        // i literally dont know what to put here so im just gonna leave it blank for now
    })
}
```


## STEP 3: adding entry on slack app
go to your slack app, click on `Slash Commands` and add a new command 
the link should look smth like this: https://api.slack.com/apps/[APP_ID]/slash-commands

### step 3.1: adding the command
<div align='center'>
    <img width="717" height="761" alt="one‑line dashboard listing loads of Slack bot slash‑commands with brief descriptions and edit/delete options" src="https://github.com/user-attachments/assets/e9415210-6b59-455d-82c2-e06781e25212" />
</div>

Click **'Create new Command'** button

### step 3.2: filling in the command

<div align='center'>
    <img width="600" height="650" alt="command setup dashboard showing cmd name, desc, and usage hint, mostly showing idk and stuff" src="https://github.com/user-attachments/assets/21c4ff64-4d89-42b7-9d3e-19fcadc41682" />
</div>

fill it in with stuff and 
press **'save'**

### step 3.3: confirmation

<div align='center'>
    <img width="600" height="650" alt="command setup success confirmation and showing all the commands" src="https://github.com/user-attachments/assets/13433788-bc38-4d0e-a09f-39ea426102b4" />
</div>

and now 'success'

you finally did it

proud of u (kinda)


## STEP 4: Congrats
im not helping you any further

so congrats, u added a command.

does it work? maybe.

does it break? probably.

does it matter? idk.