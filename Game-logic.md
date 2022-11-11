**Class Game**

Поля: 
- scores
- players
- bunch
- table
- score_limit
Методы:
- def initialize – создаёт объекты классов Table, Bunch, а так же массив игроков.
- def deal_hand – пропуск хода.
- def next_hand – следующий ход.
- def score – подсчёт набранных баллов каждого игрока.
- def turn – следит за тем, чтоб игроки ходили в правильном порядке (в случае, если игрок пропустил ход).
- def compute_scores – выводит на экран партию (стол и ходы), счёт каждого игрока и победителя.

**Class Player (абстрактный класс)**
Поля: 
- player_id
- last_hand
Методы:
- def act
- compute_score
- winner?

**Class UserPlayer < Player**

**Class BotPlayer < Player**

**Class Domino**
Поля: head, tail
Методы:
 - def double? – метод проверяет кость на дубль.

**Class Storage**
Поля: dominoes
Методы:
- def has_domino?() -  проверяет, есть ли в массиве костяшка с номером-параметром.
- def pull() – раздача домино.
- def delete() – удаление кости из общего массива.

**Class Bunch < Storage**
Методы:
- def sample – выбор рандомной костяши из массива + удаление

**Class Table**
Методы:
- def add_tail(domino) – добавление в конец «цепочки» из костяшек.
- def add_head(domino) – добавление в начало «цепочки» из костяшек.
- def legal_head?(domino) – проверка на возможность добавления домино в начало цепи.
- def legal_tail?(domino) – проверка на возможность добавления домино в конец цепи.

**Class Hand**
Отвечает за логику хода.
Поля:  
- player_id
- domino
