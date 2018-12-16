JSBot has custom leave/join messages, (see Configuration per server). It might be complicated to set a welcome message or leave message for some people, here is an example: `'conf setwelcomemsg {user} has joined {server} hope you have a great time here please read our rules!`. There are 2 vars there `{user}` and `{server}` these are custom made vars that you can use as many times in your leave/join messages. You can view thier purpose here: `'conf vars`

1. View the vars: `'conf vars`
2. Set a welcome message: `'conf setwelcomemsg <msg-with-or-without-vars>`
3. Set a leave message: `'conf setleavemsg <msg-with-or-without-vars>`
4. View your current configs with `'conf`