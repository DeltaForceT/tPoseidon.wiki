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

1. Open the panel and press **GM** in the top bar.
2. Open the tab **Players**.
3. Open the page **Accounts**.
4. In the section "Player accounts" type the account name, then the password in **Password** and again in **Again**.
5. Press **Create account**. The panel asks you to confirm.

You do not have to press **Connect** in the GM window for this. It talks to the database directly.

## Set a new password

A player forgot the password? Set a new one.

```
tposeidon account password player1
```

In the panel: **GM**, **Players**, **Accounts**, type the account and the new password twice, then press **Set password**. The old password stops working at once.

## See the accounts

```
tposeidon account list
```

It shows the accounts, when they were made, and the GM and membership marks. In the panel, press **Show accounts**.

## The Play account

The Play account is the account that the Play function logs in with, on the server PC. The control panel shows it next to the **Client** button. Click it to pick another account. On the command line:

```
tposeidon play --account player1
```

The choice is remembered for next time. See [Playing and the launcher](Playing-and-the-launcher).

## Character slots per account

The original game lets an account hold 3 characters. That is the default. You can allow up to 8, because the game client shows 8 character cards.

Change it in one of these ways:

- the setup wizard, page **Character slots**,
- the panel's "..." menu, **Character slots per account...**, then **Save**,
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

The first command shows the balance. The second adds 5000. Use a minus sign to take cash away, for example `--grant -500`. If the shop mode is `free` or `disabled`, balances are not used. Run `tposeidon setup --cash balance` to switch.

## Membership

An account can be a member. A member gets 20 percent more walk, run and chase speed, and the PC-room EXP and TM rates. Everyone is off by default. See [Game master tools](Game-master-tools) for how to turn it on.
