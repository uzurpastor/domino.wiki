Class Game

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



Class GamePlayer

Поля: player_name, hand (ход), score (счёт)

Методы: 
1) attr_accessor :player_name
2) attr_accessor :hand
3) attr_accessor :score

Class Player (абстрактный класс)
Абстрактный класс для общей модели игрока. Имеет один метод decision(), с помощью которого игрок принимает решение.

Поля: - 

Методы:
1)	def decision() 

Class UserPlayer
Класс реального игрока.

Поля: name

Методы:
1)	attr_reader :name
2)	def initialize(name)
3)	def user_decision(table, hand)

Class BotPlayer
Класс бота.

Поля: name

Методы:
1)	attr_reader :name
2)	def initialize(name)
3)	def bot_decision(table, hand)

Class Domino

Поля: head, tail

Методы:
1)	attr_reader :head
2)	attr_reader :tail
3)	def initialize(tail, head)
4)	def flip – метод переворачивания костяшек.
5)	def double? – метод проверяет кость на дубль.

Class Storage

Поля: -

Методы:
1)	def initialize() – создаёт массив костей.
2)	def hasdomino?()  - проверяет, не пустой ли массив.
3)	def count() – количество костей (размер массива).
4)	def pull() – раздача домино.
5)	def delete() – удаление кости из общего массива.
6)	def empty? – проверка массива на пустоту (отсутствие элементов).
7)	def has?(number) – проверяет, есть ли в массиве костяшка с номером-параметром.

Class Bunch < Storage

Поля: - 

Методы:
1)	def initialize 
2)	def  shufflе -  перемешивает кости.
3)	def display – вывод количества костей в куче.


Class Stack < Storage (ОБСУДИТЬ С АНДРЕЕМ)
Поля: - 
Методы:
1)
	
Class Table  (ОБСУДИТЬ С АНДРЕЕМ)
Поля: spinner (направление), vertical, horizontal
Методы:

Class Hand
Отвечает за логику хода.

Поля: - 

Методы:
1)	def getdoubles – выбирает дубль из массива с домино.
2)	def highest_double – выбирает наибольший дубль.
3)	def get_dominos(number) – выбирает кость из имеющихся в массиве.
