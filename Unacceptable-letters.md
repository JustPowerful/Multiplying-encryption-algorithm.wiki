## Unacceptable letters
- If you don't know how the MEA owner fixed the unacceptable letters bug, you're on the right page !

### Explaining :

- This list on ``mea.py`` has some uppercase and other characters that can't be encrypted :

```python
LIST = ["A", "B", "C", "D", "E", "F", "G", "H", "I", "J", "K", "L", "M", "N", "O", "P", "é", "è", "ç", "à"]
```

- The owner created an another list so if the algorithm can't encrypt the char its going to take the same index char from the other list :
```python
APPL = ["Д", "Ь", "ξ", "Δ", "Э", "Ч", "Б", "Ц", "φ", "Г", "χ", "π", "ψ" ,"И" ,"Ю", "Ω", "₤", "$", "У", "Й"]
```

- Some of the uppercase letters can be encrypted without replaceing it

### Advantage :
- You can also change the chars on the ``APPL`` List