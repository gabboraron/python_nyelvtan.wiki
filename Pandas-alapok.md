![pandas in python](https://knowledgeguru4u.com/wp-content/uploads/2020/03/Pandas-in-python.jpg)
> Hivatalos dokumentáció: https://pandas.pydata.org/pandas-docs/stable/

Installálás: `pip install pandas`
# `Series`
```Python
import numpy as np
import pandas as pd
x = ['a','b','c','d','e']
y = [1,2,3,4,5]
z = {1:'a',2:'b',3:'c',4:'d',5:'e'}

pd.Series(data = x)
>>>     # Output
0    a
1    b
2    c
3    d
4    e
dtype: object

pd.Series(data = x, index = y)
>>>     # Output
1    a
2    b
3    c
4    d
5    e
dtype: object

pd.Series(z)
>>>     # Output
1    a
2    b
3    c
4    d
5    e
dtype: object

a = pd.Series(data = x, index = y)
b = pd.Series(data = x, index = y)

a
>>>     # Output
1    a
2    b
3    c
4    d
5    e
dtype: object

b
>>>     # Output
1    a
2    b
3    c
4    d
5    e
dtype: object

a+b
>>>     # Output
1    aa
2    bb
3    cc
4    dd
5    ee
dtype: object

a = pd.Series(data = y, index = x)
b = pd.Series(data = y, index = x)

a
>>>     # Output
a    1
b    2
c    3
d    4
e    5
dtype: int64

b
>>>     # Output
a    1
b    2
c    3
d    4
e    5
dtype: int64

a+b
>>>     # Output
a     2
b     4
c     6
d     8
e    10
dtype: int64

a['e']
>>>     # Output
5

a+b['e']
>>>     # Output
a     6
b     7
c     8
d     9
e    10
dtype: int64

a['c':'e']
>>>     # Output
c    3
d    4
e    5
dtype: int64
```

# `DataFrame`
```Python
import numpy as np
import pandas as pd
A = [1,2,3,4]
B = [5,6,7,8]
C = [9,0,1,2]
D = [3,4,5,6]
E = [7,8,9,0]
df = pd.DataFrame([A,B,C,D,E],['a','b','c','d','e'],['W','X','Y','Z'])  # ([listák],[sornevek],[oszlopnevek])
>>> df   # Output
   W  X  Y  Z
a  1  2  3  4
b  5  6  7  8
c  9  0  1  2
d  3  4  5  6
e  7  8  9  0

df['P']=df['W']+df['X'] # Új, 'P' oszlop hozzáadása, ami a 'W' és 'X' összege
>>> df  # Outpout
   W  X  Y  Z   P
a  1  2  3  4   3
b  5  6  7  8  11
c  9  0  1  2   9
d  3  4  5  6   7

df.drop('P',axis = 1, inplace = True) # 'P' oszlop végleges törlése
df
   W  X  Y  Z
a  1  2  3  4
b  5  6  7  8
c  9  0  1  2
d  3  4  5  6

df['X'] # 'X' oszlop lekérése
a    2
b    6
c    0
d    4
Name: X, dtype: int64

df.loc['a'] # 'a' sor lekérése
W    1
X    2
Y    3
Z    4
Name: a, dtype: int64

df.loc['a', 'W'] # az 'a' sor 'W' oszlop beli eleme
1

df>3 # feltétles kilistázás logikai értékekkel
       W      X      Y      Z
a  False  False  False   True
b   True   True   True   True
c   True  False  False  False
d  False   True   True   True

df[df>3]  # feltétles kilistázás értékekkel
     W    X    Y    Z
a  NaN  NaN  NaN  4.0
b  5.0  6.0  7.0  8.0
c  9.0  NaN  NaN  NaN
d  NaN  4.0  5.0  6.0

df[df["W"]>3]  # feltétles kilistázás értékekkel ahol a 'W' oszlop eleme nagyobb mint 3
   W  X  Y  Z
b  5  6  7  8
c  9  0  1  2

df[df['W']>3][['W','X']] # feltétles kilistázása a 'W' és 'X' oszlopnak, értékekkel, ahol a 'W' oszlop eleme nagyobb mint 3
   W  X
b  5  6
c  9  0

df[(df['W']>3) & (df['Z']>2)] # feltétles kilistázás értékekkel ahol a 'W' oszlop eleme nagyobb mint 3 ÉS a 'Z' oszlop eleme nagyobb mint 2
   W  X  Y  Z
b  5  6  7  8

df[(df['W']>3) | (df['Z']>2)] # feltétles kilistázás értékekkel ahol a 'W' oszlop eleme nagyobb mint 3 VAGY a 'Z' oszlop eleme nagyobb mint 2
   W  X  Y  Z
a  1  2  3  4
b  5  6  7  8
c  9  0  1  2
d  3  4  5  6
```

## Üres értékek kezelése
```Python
d = {'a':[1,2,3], 'b':[4,5,np.nan], 'c':[7,np.nan,np.nan]}
df = pd.DataFrame(d)
df
   a    b    c
0  1  4.0  7.0
1  2  5.0  NaN
2  3  NaN  NaN

df.dropna(axis=0) # az egyetlen NaN értéket sem tartalmazó SOR kiíratása
   a    b    c
0  1  4.0  7.0

df.dropna(axis=1) # az egyetlen NaN értéket sem tartalmazó OSZLOP kiíratása
   a
0  1
1  2
2  3

df.dropna() # NaN értéket nem tartalmazó SOROK kiíratása
   a    b    c
0  1  4.0  7.0

df.dropna(thresh = 3) # legalább nem 3 NaN értékettartalmazó sor kiíratása 
   a    b    c
0  1  4.0  7.0

df.dropna(thresh = 2) # legalább nem 2 NaN értéket tartalmazó sor kiíratása 
   a    b    c
0  1  4.0  7.0
1  2  5.0  NaN

df.dropna(thresh = 1) # legalább nem 1 NaN értéket tartalmazó sor kiíratása 
   a    b    c
0  1  4.0  7.0
1  2  5.0  NaN
2  3  NaN  NaN

df.fillna(1) # NaN-ok feltöltése 1-el
   a    b    c
0  1  4.0  7.0
1  2  5.0  1.0
2  3  1.0  1.0

df['b'].fillna(1) # 'b' oszlop beli 'NaN'ok feltöltése 1-el
0    4.0
1    5.0
2    1.0
Name: b, dtype: float64

df['b'].fillna(value = df['b'].mean()) # NaNok feltölltése átlaggal
0    4.0
1    5.0
2    4.5
Name: b, dtype: float64
```

# `groupby`
```Python
import numpy as np
import pandas as pd
p = {'item':['apple','apple','orange','land','sand','tree'], 'days':['mon','tue','wed', 'thu', 'fri', 'sat'], 'sales': [100,80,200,4,5,6]}
df = pd.DataFrame(p)
df
     item days  sales
0   apple  mon    100
1   apple  tue     80
2  orange  wed    200
3    land  thu      4
4    sand  fri      5
5    tree  sat      6

x = df.groupby('item')
x
<pandas.core.groupby.generic.DataFrameGroupBy object at 0x0000000929BEFD30>

x.mean()
        sales
item
apple      90
land        4
orange    200
sand        5
tree        6

x.min()
       days  sales
item
apple   mon     80
land    thu      4
orange  wed    200
sand    fri      5
tree    sat      6

x.describe()
       sales
       count   mean        std    min    25%    50%    75%    max
item
apple    2.0   90.0  14.142136   80.0   85.0   90.0   95.0  100.0
land     1.0    4.0        NaN    4.0    4.0    4.0    4.0    4.0
orange   1.0  200.0        NaN  200.0  200.0  200.0  200.0  200.0
sand     1.0    5.0        NaN    5.0    5.0    5.0    5.0    5.0
tree     1.0    6.0        NaN    6.0    6.0    6.0    6.0    6.0

x.describe().transpose()
item              apple  land  orange  sand  tree
sales count    2.000000   1.0     1.0   1.0   1.0
      mean    90.000000   4.0   200.0   5.0   6.0
      std     14.142136   NaN     NaN   NaN   NaN
      min     80.000000   4.0   200.0   5.0   6.0
      25%     85.000000   4.0   200.0   5.0   6.0
      50%     90.000000   4.0   200.0   5.0   6.0
      75%     95.000000   4.0   200.0   5.0   6.0
      max    100.000000   4.0   200.0   5.0   6.0

```

# `join`
```Python
import numpy as np
import pandas as pd

x1 = {'a':[1,2,3], 'b':[6,7,5]}
y1 = {'c':[3,4,5], 'd':[2,3,6]}

x = pd.DataFrame(x1, index = ['p1','p2','p3']) # Fontos az azonos sornév !
y = pd.DataFrame(y1, index = ['p1','p2','p3']) # Fontos az azonos sornév !

x # Output
    a  b
p1  1  6
p2  2  7
p3  3  5

y   # Output
    c  d
p1  3  2
p2  4  3
p3  5  6

x.join(y)  # x-hez y-t csatoljuk
    a  b  c  d
p1  1  6  3  2
p2  2  7  4  3
p3  3  5  5  6

y.join(x)  # y-hoz x-et csatoljuk
    c  d  a  b
p1  3  2  1  6
p2  4  3  2  7
p3  5  6  3  5

y = pd.DataFrame(y1, index = ['p1','p4','p5'])  # Más sornevekkel

x.join(y, how = "outer")  # az azonos nevűeket joinolja, a többi NaN
      a    b    c    d
p1  1.0  6.0  3.0  2.0
p2  2.0  7.0  NaN  NaN
p3  3.0  5.0  NaN  NaN
p4  NaN  NaN  4.0  3.0
p5  NaN  NaN  5.0  6.0

x.join(y, how = "left")  # baloldalon a nem NaN kezdetű sorok
    a  b    c    d
p1  1  6  3.0  2.0
p2  2  7  NaN  NaN
p3  3  5  NaN  NaN

x.join(y, how = "right")  # jobb oldalról nézve, a nem NaN végű sorok
      a    b  c  d
p1  1.0  6.0  3  2
p4  NaN  NaN  4  3
p5  NaN  NaN  5  6
```

# `concat()`
```Python
import numpy as np
import pandas as pd

x1 = {'a':[1,1,1,1,1],'b':[1,1,1,1,1], 'c':[1,1,1,1,1], 'd':[1,1,1,1,1], 'e':[1,1,1,1,1]}
x2 = {'e':[2,2,2,2,2],'f':[2,2,2,2,2], 'g':[2,2,2,2,2], 'h':[2,2,2,2,2], 'i':[2,2,2,2,2]}
x3 = {'a':[3,3,3,3,3],'b':[3,3,3,3,3], 'c':[3,3,3,3,3], 'd':[3,3,3,3,3], 'e':[3,3,3,3,3]}

df1 = pd.DataFrame(x1, index = [1,2,3,4,5])
df2 = pd.DataFrame(x2, index = [1,2,3,4,5])
df3 = pd.DataFrame(x3, index = [5,6,7,8,9])

df1
   a  b  c  d  e
1  1  1  1  1  1
2  1  1  1  1  1
3  1  1  1  1  1
4  1  1  1  1  1
5  1  1  1  1  1

df2
   e  f  g  h  i
1  2  2  2  2  2
2  2  2  2  2  2
3  2  2  2  2  2
4  2  2  2  2  2
5  2  2  2  2  2

pd.concat([df1,df2])  # két táblázat össszefűzése azonos oszlop mentén
     a    b    c    d  e    f    g    h    i
1  1.0  1.0  1.0  1.0  1  NaN  NaN  NaN  NaN
2  1.0  1.0  1.0  1.0  1  NaN  NaN  NaN  NaN
3  1.0  1.0  1.0  1.0  1  NaN  NaN  NaN  NaN
4  1.0  1.0  1.0  1.0  1  NaN  NaN  NaN  NaN
5  1.0  1.0  1.0  1.0  1  NaN  NaN  NaN  NaN
1  NaN  NaN  NaN  NaN  2  2.0  2.0  2.0  2.0
2  NaN  NaN  NaN  NaN  2  2.0  2.0  2.0  2.0
3  NaN  NaN  NaN  NaN  2  2.0  2.0  2.0  2.0
4  NaN  NaN  NaN  NaN  2  2.0  2.0  2.0  2.0
5  NaN  NaN  NaN  NaN  2  2.0  2.0  2.0  2.0

pd.concat([df1,df2],axis = 1)  # két táblázat össszefűzése azonos sorindex mentén

   a  b  c  d  e  e  f  g  h  i
1  1  1  1  1  1  2  2  2  2  2
2  1  1  1  1  1  2  2  2  2  2
3  1  1  1  1  1  2  2  2  2  2
4  1  1  1  1  1  2  2  2  2  2
5  1  1  1  1  1  2  2  2  2  2

pd.concat([df1,df2],axis = 0)

     a    b    c    d  e    f    g    h    i
1  1.0  1.0  1.0  1.0  1  NaN  NaN  NaN  NaN
2  1.0  1.0  1.0  1.0  1  NaN  NaN  NaN  NaN
3  1.0  1.0  1.0  1.0  1  NaN  NaN  NaN  NaN
4  1.0  1.0  1.0  1.0  1  NaN  NaN  NaN  NaN
5  1.0  1.0  1.0  1.0  1  NaN  NaN  NaN  NaN
1  NaN  NaN  NaN  NaN  2  2.0  2.0  2.0  2.0
2  NaN  NaN  NaN  NaN  2  2.0  2.0  2.0  2.0
3  NaN  NaN  NaN  NaN  2  2.0  2.0  2.0  2.0
4  NaN  NaN  NaN  NaN  2  2.0  2.0  2.0  2.0
5  NaN  NaN  NaN  NaN  2  2.0  2.0  2.0  2.0

pd.concat([df1,df3],axis = 0)  # két táblázat össszefűzése azonos oszlopnevek mentén
   a  b  c  d  e
1  1  1  1  1  1
2  1  1  1  1  1
3  1  1  1  1  1
4  1  1  1  1  1
5  1  1  1  1  1
5  3  3  3  3  3
6  3  3  3  3  3
7  3  3  3  3  3
8  3  3  3  3  3
9  3  3  3  3  3

pd.concat([df1,df3],axis = 1)   # két táblázat össszefűzése folytatólagosan az azonos oszlopneveket figyelmen kívűl hagyva

     a    b    c    d    e    a    b    c    d    e
1  1.0  1.0  1.0  1.0  1.0  NaN  NaN  NaN  NaN  NaN
2  1.0  1.0  1.0  1.0  1.0  NaN  NaN  NaN  NaN  NaN
3  1.0  1.0  1.0  1.0  1.0  NaN  NaN  NaN  NaN  NaN
4  1.0  1.0  1.0  1.0  1.0  NaN  NaN  NaN  NaN  NaN
5  1.0  1.0  1.0  1.0  1.0  3.0  3.0  3.0  3.0  3.0
6  NaN  NaN  NaN  NaN  NaN  3.0  3.0  3.0  3.0  3.0
7  NaN  NaN  NaN  NaN  NaN  3.0  3.0  3.0  3.0  3.0
8  NaN  NaN  NaN  NaN  NaN  3.0  3.0  3.0  3.0  3.0
9  NaN  NaN  NaN  NaN  NaN  3.0  3.0  3.0  3.0  3.0

pd.concat([df1,df2,df3])  # három táblázat össszefűzése az azonos oszlopneveket figyelve

     a    b    c    d  e    f    g    h    i
1  1.0  1.0  1.0  1.0  1  NaN  NaN  NaN  NaN
2  1.0  1.0  1.0  1.0  1  NaN  NaN  NaN  NaN
3  1.0  1.0  1.0  1.0  1  NaN  NaN  NaN  NaN
4  1.0  1.0  1.0  1.0  1  NaN  NaN  NaN  NaN
5  1.0  1.0  1.0  1.0  1  NaN  NaN  NaN  NaN
1  NaN  NaN  NaN  NaN  2  2.0  2.0  2.0  2.0
2  NaN  NaN  NaN  NaN  2  2.0  2.0  2.0  2.0
3  NaN  NaN  NaN  NaN  2  2.0  2.0  2.0  2.0
4  NaN  NaN  NaN  NaN  2  2.0  2.0  2.0  2.0
5  NaN  NaN  NaN  NaN  2  2.0  2.0  2.0  2.0
5  3.0  3.0  3.0  3.0  3  NaN  NaN  NaN  NaN
6  3.0  3.0  3.0  3.0  3  NaN  NaN  NaN  NaN
7  3.0  3.0  3.0  3.0  3  NaN  NaN  NaN  NaN
8  3.0  3.0  3.0  3.0  3  NaN  NaN  NaN  NaN
9  3.0  3.0  3.0  3.0  3  NaN  NaN  NaN  NaN

pd.concat([df1,df2,df3], axis = 1)   # három táblázat össszefűzése folytatólagosan az azonos oszlopneveket figyelmen kívűl hagyva

     a    b    c    d    e    e    f    g    h    i    a    b    c    d    e
1  1.0  1.0  1.0  1.0  1.0  2.0  2.0  2.0  2.0  2.0  NaN  NaN  NaN  NaN  NaN
2  1.0  1.0  1.0  1.0  1.0  2.0  2.0  2.0  2.0  2.0  NaN  NaN  NaN  NaN  NaN
3  1.0  1.0  1.0  1.0  1.0  2.0  2.0  2.0  2.0  2.0  NaN  NaN  NaN  NaN  NaN
4  1.0  1.0  1.0  1.0  1.0  2.0  2.0  2.0  2.0  2.0  NaN  NaN  NaN  NaN  NaN
5  1.0  1.0  1.0  1.0  1.0  2.0  2.0  2.0  2.0  2.0  3.0  3.0  3.0  3.0  3.0
6  NaN  NaN  NaN  NaN  NaN  NaN  NaN  NaN  NaN  NaN  3.0  3.0  3.0  3.0  3.0
7  NaN  NaN  NaN  NaN  NaN  NaN  NaN  NaN  NaN  NaN  3.0  3.0  3.0  3.0  3.0
8  NaN  NaN  NaN  NaN  NaN  NaN  NaN  NaN  NaN  NaN  3.0  3.0  3.0  3.0  3.0
9  NaN  NaN  NaN  NaN  NaN  NaN  NaN  NaN  NaN  NaN  3.0  3.0  3.0  3.0  3.0

```

# `merge()`
```Python
import numpy as np
import pandas as pd

df1 = pd.DataFrame({'key1':[1,2,3], 'a': [2,3,4], 'b':[5,6,7]})
df2 = pd.DataFrame({'key1':[1,2,3], 'c': [1,2,9], 'd':[5,8,9]})

df1
   key1  c  d
0     1  1  5
1     2  2  8
2     3  9  9

pd.merge(df1,df2)  # számít a sorrend!
   key1  a  b  c  d
0     1  2  5  1  5
1     2  3  6  2  8
2     3  4  7  9  9

pd.merge(df2,df1)   # számít a sorrend!
   key1  c  d  a  b
0     1  1  5  2  5
1     2  2  8  3  6
2     3  9  9  4  7

pd.merge(df2,df1, on  = 'key1') # minek a mentén mergeljünk
   key1  c  d  a  b
0     1  1  5  2  5
1     2  2  8  3  6
2     3  9  9  4  7
```

# Egyéb
* `.index`   megadja a sor indexeket tól-ig és a lépést
* `.columns` megadja a sorneveket
* `DataFramenév['oszlopnév'].sum()`  megadja az oszlop elemeinek összegét
* `DataFramenév['oszlopnév'].apply(sajátFüggvény)` alkalmazza a `sajátFüggvény`-t az oszlop minden elemére
* `DataFramenév.sort_values('oszlopnév')` oszlop szerint szortálja a teljes DataFrame-et
* `DataFramenév['oszlopnév'].unique()`az egyedi, nem ismétlődő értékeket listázza ki
* `DataFramenév.isnull()` `Boolean`-ként visszadja, hogy nulla-e az érték a tlejes táblázatra

# Fájlkezelés
* `json`           `dictn in files`
* `csv`            `pd.read_csv('fájlnév.csv')`
* `excel`           > `pip install lxml`
* `html`            > `pip install html5lib`
* webről betölteni  > `pd.read_html('http://myhost.sic/fájlnév.csv')`
* `sql`             > `pip install sqlolchemy`

# Adatvizualizáció pandákkal
> doksi: https://pandas.pydata.org/pandas-docs/stable/user_guide/visualization.html