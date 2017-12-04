# 1. Introduction

An **account** is human readable idenfier that is stored on the blockchain. Every transaction has it's permissions evaluated under the configured authority of an account. Each **named permission** has a threshold that must be met for a transactions signed under that authority to be considered valid. Transactions are signed by utilizing a **client** that has a loaded and unlocked wallet. A wallet is a local file that contains keys. These keys may or maybe not be permissioned to an account authority on the blockchain.

# 2. Wallets

Wallets are clients that store keys that may or may not be associated to the permissions of an account. When interacting with the blockchain, one uses the keys stored within the wallet, in order to interact with the blockchain. Ideally a wallet should have a locked (encrypted) and unlocked (decryted) state that is protected by a highly entropied passwoerd. The EOSIO/eos repository comes bundled with a command line interface client called `eosc` which has wallet functionality.

# 3. Accounts

An account is a human readable name that is stored on the blockchain. It can be owned by an individual or group of individuals depending on permissions configuration. An account is required to transfer or otherwise push a transaction to the blockchain. 

# 4. Authorities and Permissions

Authorities determine whether or not any given message is properly authorized. 

Every account has two _native_ named permissions

- `owner` authority symbolizes ownership of an account. There are only a few transactions that require this authority, but most notably, are messages that make any kind of change to the owner authority. Generally, it is suggested that owner is kept in cold storage and not shared with anyone. `owner` can be used to recover another permission that may have been compromised.
- `active` authority is used for transferring funds, voting for producers and making other high level account changes. 

In addition to the _native_ permissions, an account can possess custom named permissions that are available to further extend account management. Custom permissions are incredibly flexible and address numerous possible use ases when implemented. Much of this is up to the developer community in how they are employed, and what conventions if any are adopted.

Permission for any given authority can be assigned to one or multiple `public keys` or a valid `account name`. 

# 5. Putting it all Together

Below is the combination of all the above concepts and some loose examples of how they might be practically employed. 

## 5.1 Default Account Configuration (Single-Sig)

This is how an account is configured after it has been created, it has a single key for both the **owner** and **active** permissions, both keys with a weight of **1** and permissions both with a threshold of **1**. The default configuration requires a single signature to authorize a message for the native permissions.

#### __*@bob account authorities*__

| Permission | Account                                               | Weight | Threshold |
|------------|-------------------------------------------------------|--------|-----------|
| owner      |                                                       |        | 1         |
|            | EOS5EzTZZQQxdrDaJAPD9pDzGJZ5bj34HaAb8yuvjFHGWzqV25Dch | 1      |           |
| active     |                                                       |        | 1         |
|            | EOS61chK8GbH4ukWcbom8HgK95AeUfP8MBPn7XRq8FeMBYYTgwmcX | 1      |           |

In the `@bob` account example, this table shows that @bob's owner key has a permissioned weight of 1, and the required threshold to push a transaction under that authority is 1. 

To push a transaction under the owner authority, only **@bob** needs to sign the transaction with his owner key for the transaction to be eligible for validation. This key would be stored in a _wallet_, and then processed using `eosc`.

## 5.2 Multi-sig Account & Custom Permissions

The below example are authorities for a fictional account named `@multisig`. In this scenario, two users are authoritized to both the `owner` and `active` permissions of a fictional `@multisig` account, with three users permissioned to a custom `publish` permission with varying weight. 

#### __*@multisig account authorities*__

| Permission | Account                                               | Weight | Threshold |
|------------|-------------------------------------------------------|--------|-----------|
| owner      |                                                       |        | 2         |
|            | @bob                                                  | 1      |           |
|            | @stacy 	                                              | 1      |           |
| active     |                                                       |        | 1         |
|            | @bob                                                  | 1      |           |
|            | @stacy 	                                              | 1      |           |
| publish    |                                                       |        | 2         |
|            | @bob                                                  | 2      |           |
|            | @stacy 	                                              | 2      |           |
|            | EOS7Hnv4iBWo1pcEpP8JyFYCJLRUzYcXSqtQBcEnysYDFTEbUpi6y | 1      |           |

In this scenario, a weight threshold of 2 is required to make changes to the `owner` permission level, which means that because all parties have a weight of **1**, all users are required to sign the transaction for it to be fully authorized. 

To send a transaction which requires the *active* authority, the threshold is set to **1**. This implies that only 1 signature is required authorize a message from the *active* authority of the account. 

There's also a third *custom named permission* called *publish*. For the sake of this example, the *publish* permission is used to publish posts to the @multisig's blog using a theoretical blog dApp. The *publish* permission has a threshold of **2**, *@bob@** and **@stacy** both have a weight of *2*, and a **public key** has a weight of **1**. This implies that both **@bob** and **@stacy** can publish without an additional signature, whereas the **public key** requires an additional signature in order for a message under the public permission to be authorized. 

Thus the above permissions table implies that **@bob** and **@stacy**, as owners of the account, have _elevated priviledges_ similar to a moderator or editor. While this primitive example has limitations particularly with scalability and is not necessarily a good design, it does adequately demonstrate the flexible nature of the EOS permissions system.

Also notice in the above table, we've permissions using both an **account name** and a **key**. At first glance this may seem trivial, however it does suggest some added dimensions of flexibility. 

**Observations**

- @bob and @stacy can be explicitly identified as the owners of this account
- A third party can remained relatively anonymous in the context of the example **@multisig** account, assuming this key is not permissioned to any another account on the blockchain.
- @bob and @stacy have elevated priviledges for the the **publish** permissions. 

# 6. Wallets and Accounts Tutorial

## Introduction

**Notice** This tutorial is geared towards use on a **local private testnet**, where mistakes have no consequence. These steps can be applied to testnet with few modifications.

### What you'll learn

You'll learn how to create and manage wallets, their keys and then use this wallet to interact with the blockchain through `eosc`

### Who this Tutorial is For

This tutorial is suitable for brave beginners up to intermediate developers. Advanced users can also follow this tutorial, but may feel patronized and more interested in the [eosc command reference](). 

### What will I get out of it

It's a combination of a tutorial and an exercise. The end result is a wallet with loaded keys and an account you create using that wallet. In the process, it will attempt to teach you as much about `eosc` and how wallets and accounts on EOS interact with each other. 

## Prerequisites

- Built and running copy of `eosd` on your system.
- Basic understanding of command line interface. 

**Note:** Instructions require slight modification when applied to a docker installation. 

## 6.2 Creating and Managing Wallets

### Open your terminal and change to the directory where EOS was built

This will make it easier for us to interact with `eosc`, which is a command line interface for interacting with `eosd`. 

```bash
$ cd /path/to/eos/build/programs/eosc
```

The first thing you'll need to do is create a wallet, for this use the `wallet create` command of `eosc`

```bash
$ ./eosc wallet create
Creating wallet: default
Save password to use in the future to unlock this wallet.
Without password imported keys will not be retrievable.
"A MASTER PASSWORD"
```

A wallet called _default_ is now inside `eos-walletd` and has returned the **master password** for this wallet. Be sure to save this password somewhere safe. This password is used to unlock (decrypt) your wallet file. 

The file for this wallet is named `default.wallet` and is located in the `data-dir` directory of your EOS directory (or the directory you specified with the `--data-dir` argument when launching `eosd`)

### Managing Multiple Wallets and Wallet Names

`eosc` is capable of managing multiple wallets. Each individual wallet is protected by different wallet master passwords. The example below creates another wallet and demonstrates how to name it by using the `-n` argument.

```bash
$ ./eosc wallet create -n periwinkle
Creating wallet: periwinkle
Save password to use in the future to unlock this wallet.
Without password imported keys will not be retrievable.
"A MASTER PASSWORD"
```

Now confirm that the wallet was created with your chosen name.

```bash
$ ./eosc wallet list
Wallets:
[
  "default *",
  "periwinkle *"
]
```

It's important to notice the asterisk (*) after each listed wallet, which means that the respective wallet is unlocked. When using `create wallet` the resulting wallet is unlocked by default for your convenience.

Now go ahead and lock that second wallet using `wallet lock`

```bash
$ ./eosc wallet lock -n periwinkle
Locked: 'periwinkle'
```

Upon running `wallet list` again, you will see that the asterisk is gone, meaning that the wallet is now locked.

```bash
$ ./eosc wallet list
Wallets:
[
  "default *",
  "periwinkle"
]
```

Unlocking a named wallet entails calling `wallet unlock` with an `-n` parameter followed by the name of the wallet and then entering the wallet's master password in the password prompt (yes, you can paste the password). Go ahead and grab the master key for the second wallet you created, execute the command below and when the _password_ prompt appears, paste and press _enter_. You'll be presented with a confirmation.

```bash
$ ./eosc wallet unlock -n periwinkle
```

eosc will kindly let you know that the wallet was unlocked

```bash
Unlocked: 'periwinkle'
```

_**Note:** You can also use a `--password` argument followed by the master password to skip the prompt, but this results in your master password being visible in the console history_

Now check your progress

```bash
$ ./eosc wallet list
Wallets:
[
  "default *",
  "periwinkle *"
]
```

Wonderful, the _periwinkle_ wallet is followed by an asterisk, so it is now unlocked. 

_**Note:** Interacting with the 'default' wallet using the wallet command does not require the `-n` parameter_

Go ahead and restart `eosd` now, and then go back to where you were calling `eosc` and run the following command

```bash
$ ./eosc wallet list
Wallets:
[]
```

Uh oh! What happened? 

Well, in order to access a wallet, you first need to open it. Run the following commands.

```bash
$ ./eosc wallet open
$ ./eosc wallet list
Wallets:
[
  "default"
]
```

That's better. 

_**Note:** If you wanted to open a named wallet, you would run `./eosc wallet open -n periwinkle`, see a pattern forming? ;)_

You'll notice in the last response that the default wallet is locked by default. Go head and unlock it now, because you'll need it in the subsequent steps. Run the `wallet unlock` command and paste your _default_ wallet's master password when the password prompt appears.

```bash
$ ./eosc wallet unlock
Unlocked: 'default'
```
Go ahead and check that the wallet is unlocked

```bash
$ ./eosc wallet list
Wallets:
[
  "default *"
]
```
The wallet is accompanied by an asterisk, so it's unlocked. Excellent. 

You've learned how to create multiple wallets, and interact with them in `eosc`. But an empty wallet doesn't do you much good, time to import some keys. 

## 6.3 Generating and Importing EOS Keys

There are several ways to generate an EOS key pair, but this tutorial will focus on `create key` command in `eosc`

Generate two keypairs

```bash
$ ./eosc create key
Private key:###
Public key: ###
$ ./eosc create key
Private key:###
Public key: ###
```

You now have two EOS keypairs. At this point, these are just arbitrary keypairs and by themselves have no authority.

If you followed all of the previous steps, your _default_ wallet should be open and unlocked.

In this next step, we execute `wallet import` twice, one for each *private key* that were generated earlier. You now need to import these to your `default` wallet.

```bash
./eosc wallet import PRIVATE_KEY_1
```
And then again with the second private key

```bash
./eosc wallet import PRIVATE_KEY_2
```

If successful, each time `wallet import` command responds with the public key corresponding to your private key, your console should look something like..

```bash
./eosc wallet import PRIVATE_KEY_1
imported private key for: EOS_PUBLIC_KEY_1
./eosc wallet import PRIVATE_KEY_2
imported private key for: EOS_PUBLIC_KEY_2
```

We can check which keys are loaded by calling `wallet keys`

```bash
$ ./eosc wallet keys
[[
    "EOS6....",
    "5KQwr..."
  ],
  [
    "EOS3....",
    "5Ks0e..."
  ]
]
```

The wallet will protect these keys when it's locked. Accessing the keys in a locked wallet requires the master password that was provided to you during wallet creation. Because the wallet file itself is encrypted, it's not _required_ to backup your keypairs, but backing up your wallet file in a safe place is highly recommended. 

## 6.4 Backing up your wallet

Now that your wallet contains keys, it's good to get into the habit of a backup, in case some unspeakable event results in the loss of this file. One example may be a flash drive. Without the password, the wallet file is encrypted with high entropy, and the keys inside are incredibly difficult (improbable by all reasonable measures) to access.

You can find your wallet files in the `data-dir`. If you did not specify a `--data-dir` parameter when launching eos, you can file this in `/path/to/eos/build/programs/eosd` (the exact path to eos will differ from system to system).

```bash
$ cd /path/to/eos/build/programs/eosd && ls
blockchain   blocks   config.ini   default.wallet   periwinkle.wallet
```

Once in the directory you will the two files, `default.wallet` and `periwinkle.wallet`. Go ahead and save them somewhere (practice makes perfect!)

## 6.5 Creating an Account

**If you're working with the public testnet, to proceed you will either need to have a genesis allocation or apply for an account from the faucet. And make necessary adjustments below (hint: inita)**

First let's *examine* the `create account` command and its positional arguments.

```bash
$ ./eosc create account inita DESIRED_ACCOUNT_NAME PUBLIC_KEY_1 PUBLIC_KEY_2
```

**Breakdown of the positional arguments for `create account` command**

- `inita` is the name of the **account name** that will fund the account creation, and subsequently the new account.
- `DESIRED_ACCOUNT_NAME` is the name of the account you would like to create
- `PUBLIC_KEY_1` and `PUBLIC_KEY_2` are public keys, the first one will be permissioned as the owner authority of your account, and the second one will be permissioned for the active authority of your account. 

You generated two keypairs previously, you can either scroll up in your console, as you executed this command only moments ago, or execute `wallet keys` if you disdain scrolling or have cleared your screen

```bash
$ ./eosc wallet keys
[[
    "EOS6....",
    "5KQwr..."
  ],
  [
    "EOS3....",
    "5Ks0e..."
  ]
]
```

As a reminder, your public keys start with `EOS...`. Which key is assigned owner and active is inconsequential. As a reminder, your owner key equates to full control of your account, whereas your active key equates to full access over funds in your account. 

With all you've just learned, replace the placeholders in the following command and press enter. 

```bash
$ ./eosc create account inita DESIRED_ACCOUNT_NAME PUBLIC_KEY_1 PUBLIC_KEY_2
```
Did you recieve an error mentioning "authorities" somewhere? Don't fret, I put you through that intentionally. The reason you got an error, is that you do not have the **@inita**  account keys loaded. Sorry about that, couldn't resist. 

**inita's** keys are included in `config.ini` but for your convenience I've went ahead and grabbed the key and provided it below. Just execute the provided command, maybe that makes up for forcing you through an error?

```bash
$ ./eosc wallet import 5KQwrPbwdL6PhXujxW37FSSQZ1JiwsST4cqQzDeyXtP79zkvFD3
```
it will respond with 

```bash
imported private key for: EOS6MRyAjQq8ud7hVNYcfnVPJqcVpscN5So8BhtHuGYqET5GDW5CV
```

Now that the **@inita** account's keys are loaded, execute the `create account` command you crafted before I baited you into a trap, and press enter. 

If all goes well, `eosc` will return a json object with a transaction ID, similar to the following

```json
{
  "transaction_id": "6acd2ece68c4b86c1fa209c3989235063384020781f2c67bbb80bc8d540ca120",
  "processed": {
    "refBlockNum": "25217",
    "refBlockPrefix": "2095475630",
    "expiration": "2017-07-25T17:54:55",
    "scope": [
      "eos"...
```

Great! You now have an account and it is on a blockchain. 

Go ahead and pat yourself on the back, you've created a wallet, learned a bit about how wallets work, generated keys, imported them into your wallet and created an account. 

It's quite the accomplishment, do you want to step up your game and learn a bit about Permissions about Multi-Signature accounts?

[Check out the multi-sig tutorial]()