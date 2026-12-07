# Ork

`pip install ork`

```python
>>> from ork import NameGenerator
>>> ng = NameGenerator()
>>> ng.generate(faction="orks", lang="en")
'Snarkrat Wurldkilla'
>>> ng.generate(faction="orks", lang="fr")
"Droknog Botte lé Fess'"
>>> ng.generate(faction="space wolves", lang="en")
'Berek Wyrdfang'
>>> ng.generate(faction="space wolves", lang="fr")
'Leif Le Berserk'
```
