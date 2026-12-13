# Accounts and character slots

Every player needs an account on your server. A player makes their characters in the game after the first login.

Setup makes one account: your own, the one you play with. Make one more for every other player, so each has their own login.

## Account rules

- The name and the password can each be at most 19 bytes. That is the most the game client sends at login. Plain letters and numbers use one byte each. Korean letters and other special characters use more.
- Neither can be empty.
- A name that already exists is refused. Use the password command instead.

## Make an account

### On the command line

Run these on the server PC, in the tPoseidon folder. PostgreSQL must run. The game servers can be stopped or running.

```
tposeidon account add player1
```

It asks for the password twice. For a script you can give it in the command:

```
tposeidon account add player1 --password SomePassword
```

Be careful with `--password`. Other people on the PC can see commands in some places, and your shell may keep a history.

### In the control panel

1. Open the panel and press **Security** in the top bar.
2. Open the page **Player accounts**.
3. Type the account name and the password twice.
4. Press **Create account**. The panel asks you to confirm.

You do not need to connect a GM for this. It talks to the database directly.

### In the game

The game client has its own window for a new id. It is switched off, because anybody who can reach your server could make accounts with it. To allow it, set the environment variable `TPOSEIDON_OPEN_REGISTRATION=1` before you start the servers.

## Set a new password

A player forgot the password? Set a new one.

```
tposeidon account password player1
```

In the panel: **Security**, **Player accounts**, type the account and the new password twice, then press **Set password**. The old password stops working at once.

## See the accounts

```
tposeidon account list
```

It shows the accounts, when they were made, and the GM and membership marks. In the panel, press **Show accounts**.

## The Play account

The Play account is the account that the Play function logs in with, on the server PC. In the panel, the arrow beside **Play** holds the account. Pick another one there. On the command line:

```
tposeidon play --account player1
```

The choice is remembered for next time. See [Playing and the launcher](Playing-and-the-launcher).

## Character slots per account

An account can hold 4 characters by default. You can allow up to 8, because the game client shows 8 character cards.

Change it in one of these ways:

- the setup, page **Character slots**,
- the panel: **Settings**, **Rules**,
- the command line:

```
tposeidon setup --character-slots 5
```

- the `characterSlots` value in `tposeidon.json`.

Restart the servers after you change it. They read the value when they start.

Lowering the number never removes or hides characters. An account that already has more characters keeps them all and can play them. It cannot make another one until it is under the new limit.

## Item shop cash

If you chose the cash mode `balance` in setup, every account has a cash balance that you hand out yourself.

```
tposeidon cash --account player1
tposeidon cash --account player1 --grant 5000
```

The first command shows the balance. The second adds 5000. Use a minus sign to take cash away, for example `--grant -500`. If the shop mode is `free` or `disabled`, balances are not used. Change the mode in **Settings**, **Rules**, or run `tposeidon setup --cash balance`.

## Membership

An account can be a member. A member gets 20 percent more walk, run and chase speed, and the PC-room EXP and TM rates. Everyone is off by default. See [Game master tools](Game-master-tools) for how to turn it on.
