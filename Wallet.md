- [Wallet class](#wallet)
  - [from_entropy](#from_entropy)
  - [from_mnemonic](#from_mnemonic)
  - [from_seed](#from_seed)
  - [from_xprivate_key](#from_xprivate_key)
  - [from_indexes](#from_indexes)
  - [from_index](#from_index)
  - [from_path](#from_path)
  - [entropy](#entropy)
  - [mnemonic](#mnemonic)
  - [passphrase](#passphrase)
  - [language](#language)
  - [seed](#seed)
  - [xprivate_key](#xprivate_key)
  - [xpublic_key](#xpublic_key)
  - [expand_xprivate_key](#expand_xprivate_key)
  - [child_xprivate_key](#child_xprivate_key)
  - [child_xpublic_key](#child_xpublic_key)
  - [private_key](#private_key)
  - [public_key](#public_key)
  - [indexes](#indexes)
  - [path](#path)
- [Wallet tools](#tools)
  - [get_xpublic_key]()

## Wallet

Bytom wallet class.

> Parameter

**network** (*str*) - Bytom network, **[defaults to solonet]**.

> Return

**wallet** (*Wallet*) - Bytom wallet class instance.

```
Note: Bytom has only three networks, ``mainnet``, ``solonet`` and ``testnet``.
```

### from_entropy

Get bytom wallet from entropy.

> Parameter

**entropy** (*str*) - Entropy hex string, **[required]**. <br/>
**passphrase** (*str*) - Secret password/passphrase, **[defaults to None]**. <br/>
**language** (*str*) - Mnemonic language, **[defaults to english]**.

> Return

**wallet** (*Wallet*) - Bytom wallet class instance.

```python
>>> from pybytom.wallet import Wallet
>>> wallet = Wallet(network="mainnet")
>>> wallet.from_entropy(entropy="8d7454bb99e8e68de6adfc5519cbee64")
<pybytom.wallet.Wallet object at 0x040DA268>
```

### from_mnemonic

Get bytom wallet from mnemonic.

> Parameter

**mnemonic** (*str*) - 12 words mnemonic, **[required]**. <br/>
**passphrase** (*str*) - Secret password/passphrase, **[defaults to None]**. <br/>
**language** (*str*) - Mnemonic language, **[defaults to None]**.

> Return

**wallet** (*Wallet*) - Bytom wallet class instance.

```python
>>> from pybytom.wallet import Wallet
>>> wallet = Wallet(network="testnet")
>>> wallet.from_mnemonic(mnemonic="舒 使 系 款 株 擾 麼 鄉 狗 振 誤 謀")
<pybytom.wallet.Wallet object at 0x040DA268>
```

### from_seed

Get bytom wallet from seed.

> Parameter

**seed** (*str*) - Mnemonic seed hex string, **[required]**. <br/>

> Return

**wallet** (*Wallet*) - Bytom wallet class instance.

```python
>>> from pybytom.wallet import Wallet
>>> wallet = Wallet(network="solonet")
>>> wallet.from_seed(seed="baff3e1fe60e1f2a2d840d304acc98d1818140c79354a353b400fb019bfb256bc392d7aa9047adff1f14bce0342e14605c6743a6c08e02150588375eb2eb7d49")
<pybytom.wallet.Wallet object at 0x040DA268>
```

### from_xprivate_key

Get bytom wallet from xprivate key.

> Parameter

**xprivate_key** (*str*) - Bytom xprivate key, **[required]**. <br/>

> Return

**wallet** (*Wallet*) - Bytom wallet class instance.

```python
>>> from pybytom.wallet import Wallet
>>> wallet = Wallet()
>>> wallet.from_xprivate_key(xprivate_key="205b15f70e253399da90b127b074ea02904594be9d54678207872ec1ba31ee51ef4490504bd2b6f997113671892458830de09518e6bd5958d5d5dd97624cfa4b")
<pybytom.wallet.Wallet object at 0x040DA268>
```

### from_indexes

Drive bytom wallet from indexes.

> Parameter

**indexes** (*list*) - Bytom derivation indexes, **[required]**. <br/>

> Return

**wallet** (*Wallet*) - Bytom wallet class instance.

```python
>>> from pybytom.wallet import Wallet
>>> wallet = Wallet()
>>> wallet.from_xprivate_key(xprivate_key="205b15f70e253399da90b127b074ea02904594be9d54678207872ec1ba31ee51ef4490504bd2b6f997113671892458830de09518e6bd5958d5d5dd97624cfa4b")
>>> wallet.from_indexes(["2c000000", "99000000", "01000000", "00000000", "01000000"])
<pybytom.wallet.Wallet object at 0x040DA268>
```

### from_index

Drive bytom wallet from index.

> Parameter

**index** (*int*) - Bytom derivation index, **[required]**. <br/>
**harden** (*bool*) - BIP 32 key harden, **[default to False]**.

> Return

**wallet** (*Wallet*) - Bytom wallet class instance.

```python
>>> from pybytom.wallet import Wallet
>>> wallet = Wallet()
>>> wallet.from_entropy(entropy="8d7454bb99e8e68de6adfc5519cbee64", language="japaneses")
>>> wallet.from_index(44)
>>> wallet.from_index(153)
>>> wallet.from_index(1)  # Account
>>> wallet.from_index(0)  # Change False(0)/True(1)
>>> wallet.from_index(1)  # Address
<pybytom.wallet.Wallet object at 0x040DA268>
```

### from_path

Drive bytom wallet from path.

> Parameter

**path** (*str*) - Bytom derivation path, **[required]**. <br/>

> Return

**wallet** (*Wallet*) - Bytom wallet class instance.

```python
>>> from pybytom.wallet import Wallet
>>> wallet = Wallet()
>>> wallet.from_mnemonic(mnemonic="舒 使 系 款 株 擾 麼 鄉 狗 振 誤 謀", passphrase="Hello Meheret!")
>>> wallet.from_path("m/44/153/1/0/1")
<pybytom.wallet.Wallet object at 0x040DA268>
```

### entropy

Get wallet entropy.

> Return

**entropy** (*str*) - Entropy hex string.

```python
>>> from pybytom.wallet import Wallet
>>> wallet = Wallet(network="mainnet")
>>> wallet.from_entropy(entropy="8d7454bb99e8e68de6adfc5519cbee64", language="korean")
>>> wallet.entropy()
"8d7454bb99e8e68de6adfc5519cbee64"
```

### mnemonic

Get wallet mnemonic.

> Return

**mnemonic** (*str*) - 12 word mnemonic.

```python
>>> from pybytom.wallet import Wallet
>>> wallet = Wallet(network="mainnet")
>>> wallet.from_entropy(entropy="8d7454bb99e8e68de6adfc5519cbee64", language="italian")
>>> wallet.mnemonic()
"occasione pizzico coltivato cremoso odorare epilogo patacca salone fonia sfuso vispo selettivo"
```

### passphrase

Get wallet secret password/passphrase.

> Return

**passphrase** (*str*) - Secret password/passphrase.

```python
>>> from pybytom.wallet import Wallet
>>> wallet = Wallet(network="mainnet")
>>> wallet.from_entropy(entropy="8d7454bb99e8e68de6adfc5519cbee64", passphrase="Hello Meheret!", language="italian")
>>> wallet.passphrase()
"Hello Meheret!"
```

### language

Get wallet mnemonic language.

> Return

**language** (*str*) - Mnemonic language.

```python
>>> from pybytom.wallet import Wallet
>>> wallet = Wallet(network="solonet")
>>> wallet.from_entropy(entropy="8d7454bb99e8e68de6adfc5519cbee64", passphrase="Hello Meheret!", language="italian")
>>> wallet.language()
"italian"
```

### seed

Get wallet mnemonic seed.

> Return

**seed** (*str*) - Mnemonic seed hex string.

```python
>>> from pybytom.wallet import Wallet
>>> wallet = Wallet(network="mainnet")
>>> wallet.from_mnemonic("indicate warm sock mistake code spot acid ribbon sing over taxi toast")
>>> wallet.seed()
"baff3e1fe60e1f2a2d840d304acc98d1818140c79354a353b400fb019bfb256bc392d7aa9047adff1f14bce0342e14605c6743a6c08e02150588375eb2eb7d49"
```

### xprivate_key

Get bytom wallet xprivate key.

> Return

**xprivate_key** (*str*) - Bytom wallet xprivate key.

```python
>>> from pybytom.wallet import Wallet
>>> wallet = Wallet(network="mainnet")
>>> wallet.from_mnemonic("indicate warm sock mistake code spot acid ribbon sing over taxi toast")
>>> wallet.xprivate_key()
"205b15f70e253399da90b127b074ea02904594be9d54678207872ec1ba31ee51ef4490504bd2b6f997113671892458830de09518e6bd5958d5d5dd97624cfa4b"
```

### xpublic_key

Get bytom wallet xpublic key.

> Return

**xpublic_key** (*str*) - Bytom wallet xpublic key.

```python
>>> from pybytom.wallet import Wallet
>>> wallet = Wallet(network="mainnet")
>>> wallet.from_mnemonic("indicate warm sock mistake code spot acid ribbon sing over taxi toast")
>>> wallet.xpublic_key()
"16476b7fd68ca2acd92cfc38fa353e75d6103f828276f44d587e660a6bd7a5c5ef4490504bd2b6f997113671892458830de09518e6bd5958d5d5dd97624cfa4b"
```

### expand_xprivate_key

Get bytom wallet expand xprivate key.

> Return

**expand_xprivate_key** (*str*) - Bytom wallet expand xprivate key.

```python
>>> from pybytom.wallet import Wallet
>>> wallet = Wallet(network="mainnet")
>>> wallet.from_mnemonic("indicate warm sock mistake code spot acid ribbon sing over taxi toast")
>>> wallet.expand_xprivate_key()
"205b15f70e253399da90b127b074ea02904594be9d54678207872ec1ba31ee5102416c643cfb46ab1ae5a524c8b4aaa002eb771d0d9cfc7490c0c3a8177e053e"
```

### child_xprivate_key

Get bytom wallet child xprivate key.

> Return

**child_xprivate_key** (*str*) - Bytom wallet child xprivate key.

```python
>>> from pybytom.wallet import Wallet
>>> wallet = Wallet(network="mainnet")
>>> wallet.from_mnemonic("indicate warm sock mistake code spot acid ribbon sing over taxi toast")
>>> wallet.from_path("m/44/153/1/0/1")
>>> wallet.child_xprivate_key()
"e07af52746e7cccd0a7d1fba6651a6f474bada481f34b1c5bab5e2d71e36ee515803ee0a6682fb19e279d8f4f7acebee8abd0fc74771c71565f9a9643fd77141"
```

### child_xpublic_key

Get bytom wallet child xpublic key.

> Return

**child_xpublic_key** (*str*) - Bytom wallet child xpublic key.

```python
>>> from pybytom.wallet import Wallet
>>> wallet = Wallet(network="mainnet")
>>> wallet.from_mnemonic("indicate warm sock mistake code spot acid ribbon sing over taxi toast")
>>> wallet.from_path("m/44/153/1/0/1")
>>> wallet.child_xpublic_key()
"91ff7f525ff40874c4f47f0cab42e46e3bf53adad59adef9558ad1b6448f22e25803ee0a6682fb19e279d8f4f7acebee8abd0fc74771c71565f9a9643fd77141"
```

### private_key

Get bytom wallet private key.

> Return

**private_key** (*str*) - Bytom wallet private key.

```python
>>> from pybytom.wallet import Wallet
>>> wallet = Wallet(network="mainnet")
>>> wallet.from_mnemonic("indicate warm sock mistake code spot acid ribbon sing over taxi toast")
>>> wallet.from_path("m/44/153/1/0/1")
>>> wallet.private_key()
"e07af52746e7cccd0a7d1fba6651a6f474bada481f34b1c5bab5e2d71e36ee515803ee0a6682fb19e279d8f4f7acebee8abd0fc74771c71565f9a9643fd77141"
```

### public_key

Get bytom wallet public key.

> Return

**public_key** (*str*) - Bytom wallet public key.

```python
>>> from pybytom.wallet import Wallet
>>> wallet = Wallet(network="mainnet")
>>> wallet.from_mnemonic("indicate warm sock mistake code spot acid ribbon sing over taxi toast")
>>> wallet.from_path("m/44/153/1/0/1")
>>> wallet.public_key()
"91ff7f525ff40874c4f47f0cab42e46e3bf53adad59adef9558ad1b6448f22e2"
```

### indexes

Get bytom wallet derivation indexes.

> Return

**indexes** (*list*) - Bytom derivation indexes.

```python
>>> from pybytom.wallet import Wallet
>>> wallet = Wallet(network="mainnet")
>>> wallet.from_mnemonic("indicate warm sock mistake code spot acid ribbon sing over taxi toast")
>>> wallet.from_path("m/44/153/1/0/1")
>>> wallet.indexes()
["2c000000", "99000000", "01000000", "00000000", "01000000"]
```

### path

Get bytom wallet derivation path.

> Return

**path** (*str*) - Bytom derivation path.

```python
>>> from pybytom.wallet import Wallet
>>> wallet = Wallet(network="solonet")
>>> wallet.from_mnemonic("indicate warm sock mistake code spot acid ribbon sing over taxi toast")
>>> wallet.from_indexes(["2c000000", "99000000", "01000000", "00000000", "01000000"])
>>> wallet.path()
"m/44/153/1/0/1"
```

### program

Get bytom wallet control program.

> Return

**program** (*str*) - Bytom wallet control program.

```python
>>> from pybytom.wallet import Wallet
>>> wallet = Wallet(network="solonet")
>>> wallet.from_mnemonic("indicate warm sock mistake code spot acid ribbon sing over taxi toast")
>>> wallet.from_indexes(["2c000000", "99000000", "01000000", "00000000", "01000000"])
>>> wallet.program()
"00142cda4f99ea8112e6fa61cdd26157ed6dc408332a"
```

### address

Get bytom wallet address.

> Parameter

**network** (*str*) - Bytom network, **[defaults to solonet]**.

> Return

**address** (*str*) - Bytom wallet address.

```python
>>> from pybytom.wallet import Wallet
>>> wallet = Wallet(network="mainnet")
>>> wallet.from_mnemonic("indicate warm sock mistake code spot acid ribbon sing over taxi toast")
>>> wallet.from_indexes(["2c000000", "99000000", "01000000", "00000000", "01000000"])
>>> wallet.address()
"bm1q9ndylx02syfwd7npehfxz4lddhzqsve2fu6vc7"
```

### dumps

Get bytom all wallet information's.

> Return

**dumps** (*dict*) - Bytom all wallet information's.

```python
>>> from pybytom.wallet import Wallet
>>> wallet = Wallet()
>>> wallet.from_mnemonic("indicate warm sock mistake code spot acid ribbon sing over taxi toast")
>>> wallet.from_indexes(["2c000000", "99000000", "01000000", "00000000", "01000000"])
>>> wallet.dumps()
{...}
```