Welcome to the Python wiki!

Python 3 Notebooks can be found here:

https://github.com/Pierian-Data/Complete-Python-3-Bootcamp


The older Python 2 Notebooks can be found here:

https://github.com/jmportilla/Complete-Python-Bootcamp

In Linux: PWD (Print Working Directory)

Variables are immutable but lists are mutable

POP()
sort()
reverse()

 # Code From JupyterNoteBook:

my_sal = 100
my_rate = .25
my_tax = my_sal * my_rate
my_tax 
Result: 25.0

type(my_tax)
Result: float

my_string = "shitansu"
[position:stop:step]
my_string[3:6]
Result: ’tan'

my_string[-3:-6:-1]
Result: ’nat'

name = "shitansu"
name[0]
Result: ’s’

name = name[1]
name
Result: ’h’

name[1:]
Result: ’hitansu'

name = name[1:]
'D'+name
Result: ’Dhitansu'

name1 = 'it's beutiful'

Result:  File "<ipython-input-62-8a1ba10f6749>", line 1
    name1 = 'it's beutiful'
                ^
SyntaxError: invalid syntax

name1 = " it's beutiful"
name+name1
Result: ”Hello world it's beutiful"

name = ‘Hello world'
name.upper()
Result: ’HELLO WORLD'

name.lower()
Result: ’hello world'

x = "Hi this is a string with india"
x.split()
Result: [‘Hi', 'this', 'is', 'a', 'string', 'with', 'india']

x.split('i')
Result: [‘H’, ' th', 's ', 's a str', 'ng w', 'th ', 'nd', 'a']


# integer to list of integer:

a = []
c = 1
a+[c] = [1]

# String to List:

1. 
b= 'adbcj'
b.split() = ['adbcj']

2.
b= 'adbcj'
list(b) = ['a', 'd', 'b', 'c', 'j']

# Touple to List:

b= ('adbcj','dfere')
list(b) = ['adbcj', 'dfere']

* Step - 1

from IPython.display import clear_output

def display_board(board):
    print(board[7]+'|'+board[8]+'|'+board[9])
    print('-|-|-')
    print(board[4]+'|'+board[5]+'|'+board[6])
    print('-|-|-')
    print(board[1]+'|'+board[2]+'|'+board[3])
    print('-|-|-')

* Step - 2

def player_input():
    
    
    player1 = input("Please pick a marker 'X' or 'O'")
    
    print('Player1 will go first with'+player1+' ! Are you ready to play?')
    input1 = input("Enter Yes or No")
    input2 = input('Now type the key')
    display_board(board)
    

