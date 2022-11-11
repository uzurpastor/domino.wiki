**Class Game**

Поля: 
- scores

Методы:
- def initialize – создаёт объекты классов Table, Bunch, а так же массив игроков.
- def deal_hand – пропуск хода.
- def next_hand – следующий ход.
- def better_hand - выбирает выгодный ход игрока.
- def score – подсчёт набранных баллов каждого игрока.
- def turn – следит за тем, чтоб игроки ходили в правильном порядке (в случае, если игрок пропустил ход).
- def match (scorelimit = 150) – следит за тем, чтоб партия продолжалась, пока какой-то из игроков не наберёт 150 баллов. Вызывает методы reset_table_bunch, deal_hand, round, score, summary, 
- def compute_scores – выводит на экран партию (стол и ходы), счёт каждого игрока и победителя.

**Class Player (абстрактный класс)**
Поля: player_id, last_hand
Методы:
- def act

**Class UserPlayer < Player**

**Class BotPlayer < Player**

**Class Domino**
Поля: head, tail
Методы:
 - def double? – метод проверяет кость на дубль.

**Class Storage**
Поля: dominoes
Методы:
- def has_domino?()  - проверяет, не пустой ли массив.
- def count() – количество костей (размер массива).
- def pull() – раздача домино.
- def delete() – удаление кости из общего массива.
- def has?(<Domino>) – проверяет, есть ли в массиве костяшка с номером-параметром.

**Class Bunch < Storage**
Методы:
- def sample – выбор рандомной костяши из массива

**Class Table**
Методы:

- def top_domino – выбор верхней костяшки из массива (в массиве последний элемент).
- def bottom_domino – выбор последней костяшки из массива (в массиве первый элемент).
- def add_tail(domino) – добавление в конец «цепочки» из костяшек.
- def add_head(domino) – добавление в начало «цепочки» из костяшек.
- def legal_head?(domino) – проверка на возможность добавления домино в начало цепи.
- def legal_tail?(domino) – проверка на возможность добавления домино в конец цепи.

**Class Hand**
Отвечает за логику хода.
Поля:  
- player_id
- domino
