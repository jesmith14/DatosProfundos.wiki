This assignment will use data from the open data cali platform.

You need to count the number of tourists from each country.

1. Go to [https://repl.it/](https://repl.it/)
  - You don't need to create an account, but you can if you want
2. Click the 'create new repl' button in the top right and select 'Python'
3. In your main.js file paste the following code:

```
import json

with open("tourists.json", "r") as read_file:
  tourists = json.load(read_file)["data"]
```

4. Then create a new file called tourists.json and paste in the data from [100 tourists](https://github.com/jesmith14/DatosProfundos/wiki/Cali-Tourists-JSON)

5. Filter through the data to find out how man people from each country in our dataset have visited cali.

**Hint** you will probably want to use a [dictionary](https://www.w3schools.com/python/python_dictionaries.asp) or something similar.


To check your answer:

```
{'Croacia': 2, 'Estados Unidos': 6, 'Holanda': 1, 'Colombia': 38, 'Taiwan': 1, 'Perú': 4, 'Argentina': 12, 'Francia': 6, 'México': 4, 'España': 7, 'Ecuador': 3, 'Alemania': 7, 'Italia':2, 'Suiza': 1, 'Chile': 2, 'Brasil': 1, 'Inglaterra': 2, 'Portugal': 1}
```

[Here is the solution in code.](https://repl.it/@wesleysmith/countpaiz)