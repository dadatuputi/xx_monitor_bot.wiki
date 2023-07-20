## Interact with the bot

The slash commands are self-documenting. In your server, start typing `/` and a list of available slash commands will display.

## Commands

### `/monitor add <id> <:name>`

Enter this command to monitor a node of the given `id`. Because node status changes are made over DM, the bot will try to send you a DM. If it is successful, it will start monitoring the node for future status changes. `name` is optional. If not set, the bot will try to use the name provided by the API.

### `/monitor list`

This command will show a list of nodes that you are monitoring.

### `/monitor remove <id>`

This command will instruct the bot to stop monitor the given node `id` for you.

### `/claim daily <wallet> <:name>`

Subscribe to daily payout claims for the nominator or validator wallet supplied. Name is optional.

### `/claim weekly <wallet> <:name>`

Same as daily, except weekly payouts. 

### `/claim list`

Show a list of your subscribed wallets.

### `/claim remove <wallet>`

Unsubscribe your wallet from payouts.

### `/donate`

View the developer wallet and the bot payout wallet. 