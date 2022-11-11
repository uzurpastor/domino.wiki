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

Абстрактный класс для общей модели игрока. Имеет один метод act(), с помощью которого игрок принимает решение.

Поля: player_id, hand (ход), score (счёт)

Методы:

1)	def act(table, hand) 
2)	attr_accessor :player_id
3)	attr_accessor :hand
4)	attr_accessor :score

**Class UserPlayer < Player**

Класс реального игрока.

Поля: user_id

Методы:

1)	attr_reader :user_id
2)	def initialize(name)

**Class BotPlayer < Player**

Класс бота.

Поля: bot_id

Методы:

1)	attr_reader :bot_id
2)	def initialize(name)

**Class Domino**

Поля: head, tail

Методы:

1)	attr_reader :head
2)	attr_reader :tail
3)	def initialize(tail, head)
4)	def double? – метод проверяет кость на дубль.

**Class Storage**

Поля: массив домино (Dominos[])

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
2)	def sample – выбор рандомных костяшек из массива в рандомном порядке.

**Class Table**

Поля: 

Методы:

1) def topdomino – выбор верхней костяшки из массива (в массиве последний элемент).
2) def bottomdomino – выбор последней костяшки из массива (в массиве первый элемент).
3) def topnumber – выбор наибольшего верхнего значения костяшки (верхняя часть последней костяшки в массиве).
4) def bottomnumber – выбор наименьшего значения костяшки (нижняя часть первой костяшки в массиве)
5) def addtail(domino) – добавление в конец «цепочки» из костяшек.
6) def addhead(domino) – добавление в начало «цепочки» из костяшек.
7) def legalhead?(domino) – проверка на возможность добавления домино в начало цепи.
8) def legaltail?(domino) – проверка на возможность добавления домино в конец цепи.

**Class Hand**

Отвечает за логику хода.

Поля: player_id 

Методы:

1)	def getdoubles – выбирает дубль из массива с домино.
2)	def lowest_double – выбирает наименьший дубль.
3)	def get_dominos(number) – выбирает кость из имеющихся в массиве.

