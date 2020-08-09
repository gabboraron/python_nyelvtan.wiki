![numpy logo](https://user-images.githubusercontent.com/1217238/65354639-dd928f80-dba4-11e9-833b-bc3e8c6a737d.png)
# `Numpy` alapok

Importálás: 
```Python
import numpy as np
```
Nullmátrix létrehozása: _(3*3-as ebben az esetben)_
```Python
np.zeros((3,3))
```
Ugyanazokkal a számokkal felltöltve létrehozni: _(3*3-as ebben az esetben és -5.-tel tölti fel)_
```Python
np.zeros((3,3)) -5
```
Egyesekkel felltöltve létrehozni: _(3*4-as ebben az esetben)_
```Python
np.ones((3,4))
```
Egységmátrix:  _(4*4-as ebben az esetben)_
```Python
np.eye(4)
```

Tömb generálása: _(10 elemű ebben az esetben [0-tól 9-ig])_
```Python
np.arange(10)
```
Tömb generálása: _(3-tól 9-ig ebben az esetben)_
```Python
np.arange(3,10)
```
Mátrix generálása: _(0-tól 49-ig ebben az esetben, egy 5 soros, 10 oszlopos)_
```Python
np.arange(50).reshape(5,10)
```
Tört számok generálása két érték között: _(0.0-tól 1.0-ig ebben az esetben, mindegyik tizedeshez 5 másik is generálódik)_
```Python
np.linspace(0,1)
```
Tört számok generálása két érték között, megadva, hogy hány szám szereplejen a kettő között: _(0.0-tól 10.0-ig ebben az esetben)_
```Python
np.linspace(0,10,5)
>> [0.,2.5,5.,7.5,10.]
```

Maximum/minimum kiválaszátása listából:
```Python
x = [1,2,3,4,5] # kiindulási lista
x = np.array(x) # listát tömbbé alakítjuk
x.max() #lekérjük a maximumot, most 5 az
x.argmax() # a maximum érték indexe a tömbben, most 4 az
x.min() #lekérjük a minimumot, most 1 az
x.argmin() # a minimum érték indexe a tömbben, most 0 az
```
Random generálás 0-1 között
```Python
np.random.rand(5) # öt különböző 0-1 közötti pozitív szám egy listában
```
Negatív megengedő random generálás 0-1 között
```Python
np.random.randn(5) # öt különböző 0-1 közötti szám egy listában
```
Egész random generálás két szám között
```Python
np.random.randint(1,100)
```
Darabolás
```Python
x = np.arrange(1,21) # >>> [0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20]
x[8] # a 8. indexű elem
x[:10] # 10. indexű elemig a lista elejétől fogva mindne elem, de a 10. indexű elem nincs benne!
x[2:5] # >>> [2,3,4]
x[-10:-1] # >>> [11,12,13,14,15,16,17,18,19]
x[5,15] = 40 # >>> [0,1,2,3,4,40,40,40,40,40,40,40,40,40,14,15,16,17,18,19,20]
```
Másolás
```Python
x = np.arrange(1,21) # >>> [0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20]
y = x.copy() # átmásolja a teljes listát
```
Mátrix darabolás/hivatkozás
```Python
x = np.arange(25).reshape(5,5)
>>> array([[ 0,  1,  2,  3,  4],
           [ 5,  6,  7,  8,  9],
           [10, 11, 12, 13, 14],
           [15, 16, 17, 18, 19],
           [20, 21, 22, 23, 24]])
x[2][2]
>>> 12
x[2,2]
>>> 12
x[0:2,2:] #[sortól:sorig,oszloptól:oszlopig]
>>>
[[2,3,4],
 [7,8,9]]
x>7 # x-ben minden értékre megnézi, hogy igaz-e, hogy nagyobb, mint 7
>>> 
array([[False, False, False, False, False],
       [False, False, False,  True,  True],
       [ True,  True,  True,  True,  True],
       [ True,  True,  True,  True,  True],
       [ True,  True,  True,  True,  True]])
```

## Műveletek
Azonos hosszú listákat/mátrixokat lehet összeadni, kivonnni, osztani, stb
