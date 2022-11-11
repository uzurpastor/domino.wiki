**Class Game**

Поля: - 

Методы:

1)	def initialize – создаёт объекты классов Table, Bunch, а так же массив игроков.
2)	def init_player – инициализация игрока (создание экземпляров класса GamePlayer).
3)	def zeroscores – каждому игроку назначает нулевой счёт.
4)	def randomize_player – перемешиваем массив игроков.
5)	def reset_table_bunch – вновь создаём стол, кучу, вводим переменную winners = 0, каждому игроку присваиваем ходы.
6)	def deal_hand – пропуск хода.
7)	def next_hand – следующий ход.
8)	def better_hand  - выбирает выгодный ход игрока.
9)	def score – подсчёт набранных баллов каждого игрока.
10)	def turn – следит за тем, чтоб игроки ходили в правильном порядке (в случае, если игрок пропустил ход).
11)	def round – генерирует ход игроков по кругу.
12)	def match (scorelimit = 150) – следит за тем, чтоб партия продолжалась, пока какой-то из игроков не наберёт 150 баллов. Вызывает методы reset_table_bunch, deal_hand, round, score, summary, 
13)	def game(players = 2)  - метод, создающий игру. Вызывает методы initplayers(players) и match.
14)	def summary – выводит на экран партию (стол и ходы), счёт каждого игрока и победителя.



**Class Player (абстрактный класс)**

Поля: player_id, last_hand

Методы:
- def act(hand)

**Class UserPlayer < Player**

**Class BotPlayer < Player**

**Class Domino**

Поля: head, tail

Методы:
4)	def double? – метод проверяет кость на дубль.

**Class Storage**

Поля: dominoes

Методы:
1)	def initialize() – создаёт массив костей.
2)	def hasdomino?()  - проверяет, не пустой ли массив.
3)	def count() – количество костей (размер массива).
4)	def pull() – раздача домино.
5)	def delete() – удаление кости из общего массива.
6)	def has?(number) – проверяет, есть ли в массиве костяшка с номером-параметром.

**Class Bunch < Storage**

Поля: - 

Методы:

1)	def initialize 
2)	def sample – выбор рандомной костяши из массива

**Class Table**

Поля: 

Методы:

1) def topdomino – выбор верхней костяшки из массива (в массиве последний элемент).
2) def bottomdomino – выбор последней костяшки из массива (в массиве первый элемент).
5) def addtail(domino) – добавление в конец «цепочки» из костяшек.
6) def addhead(domino) – добавление в начало «цепочки» из костяшек.
7) def legalhead?(domino) – проверка на возможность добавления домино в начало цепи.
8) def legaltail?(domino) – проверка на возможность добавления домино в конец цепи.

**Class Hand**

Отвечает за логику хода.
Поля:  
- player_id
- domino
