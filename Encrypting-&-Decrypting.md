## Encryption & Decryption methods :

- MEA encryption/decryption script is not complicated you need to import the module ``mea.py`` :

```python
import mea
```

- Now we need to use the class ``MEA`` :

```python
engine = mea.MEA()
```
`` You can change 'engine' to whatever you want ``

- Now just use the functions :
```python
enc = engine.encrypt("String")
dec = engine.decrypt("Encrypted String")
```

- To display your encrypted or decrypted string simply type :

```python
print(enc)
print(dec)
```


***
- Here is a complete example :

```python
# importing the class from the module
from mea import MEA

# defining the class
engine = MEA()

# encrypting
enc = engine.encrypt("Hello")

# decrypting the encrypted variable 'enc'
dec = engine.decrypt(enc)

# display the output
print(enc) # encrypted
print(dec) # decrypted