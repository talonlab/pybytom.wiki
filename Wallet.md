- [Wallet class](#wallet)
  - [from_entropy](#from_entropy)
- [Wallet tools](#tools)
  - [get_xpublic_key]()

# Wallet

Bytom wallet class.

> Parameter

**network** (*str*) - bytom network. **[defaults to solonet]**

> Return

**wallet** (*Wallet*) - bytom wallet instance.

```
Note: Bytom has only three networks, ``mainnet``, ``solonet`` and ``testnet``.
```

## from_entropy

Get bytom wallet from entropy.

> Parameter

**network** (*str*) - bytom network. **[defaults to solonet]**

> Return

**wallet** (*Wallet*) - bytom wallet instance.

```python
>>> from pybytom.wallet import Wallet
>>> wallet = Wallet(network="mainnet")
>>> wallet.from_entropy("8d7454bb99e8e68de6adfc5519cbee64")
<pybytom.wallet.Wallet object at 0x040DA268>
```

