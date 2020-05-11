- [Generate entropy](#generate-entropy)
- [Generate mnemonic](#generate-mnemonic)
- [Check mnemonic](#generate-mnemonic)
- [Get mnemonic language](#get-mnemonic-language)

## Generate entropy 

`generate_entropy()` - Generate entropy hex string.

> Parameter

**strength** (*str*) - Entropy strength, **[default to 128]**. <br/>

> Return

**entropy** (*str*) - Entropy hex string.

```python
>>> from pybytom.utils import generate_entropy
>>> generate_entropy(strength=128)
"ee535b143b0d9d1f87546f9df0d06b1a"
```

## Generate mnemonic

`generate_mnemonic()` - Generate 12 word mnemonic.

> Parameter

**language** (*str*) - Mnemonic language, **[default to english]**. <br/>
**strength** (*str*) - Entropy strength, **[default to 128]**. <br/>

> Return

**mnemonic** (*str*) - 12 word mnemonic.

```python
>>> from pybytom.utils import generate_mnemonic
>>> generate_mnemonic(language="french")
"sceptre capter séquence girafe absolu relatif fleur zoologie muscle sirop saboter parure"
```

## Check mnemonic

`check_mnemonic()` - Check 12 word mnemonic.

> Parameter

**mnemonic** (*str*) - 12 word mnemonic., **[required]**. <br/>
**language** (*str*) - Mnemonic language, **[default to None]**.

> Return

**mnemonic** (*bool*) - True/False.

```python
>>> from pybytom.utils import check_mnemonic
>>> check_mnemonic("sceptre capter séquence girafe absolu relatif fleur zoologie muscle sirop saboter parure")
True
```

## Get mnemonic language

`get_mnemonic_language()` - Get mnemonic language.

> Parameter

**mnemonic** (*str*) - 12 word mnemonic., **[required]**. <br/>

> Return

**language** (*str*) - Mnemonic language.

```python
>>> from pybytom.utils import get_mnemonic_language
>>> get_mnemonic_language("sceptre capter séquence girafe absolu relatif fleur zoologie muscle sirop saboter parure")
"french"
```