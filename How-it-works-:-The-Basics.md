# Just a bit about EAS
EAS uses cloudlink v1.3 to handel requests made by a client instance of the EAS client.

# How adding sprites work
so if you send EAS-APP-REQUEST|uuid|appname you will get 'x' apps github raw user content link to add the sprite from (in a .pms format).
using the runtime modification extention the client instance can add the sprite file.

## Thats grate and all, so how do I find out the name of the app
A list, the server has a list of apps and every 30s the client requests a new copy, so it can update the list (using the ary blocks built in to pm)
