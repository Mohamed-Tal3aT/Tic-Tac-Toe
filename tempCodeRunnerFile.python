import os

def clear_console():
    os.system('cls' if os.name == 'nt' else 'clear')

class Game:
    def __init__(self, board=None, players=None, menu=None, current_player_index=0):
        self.board = board if board is not None else Board()
        if players and isinstance(players, list) and len(players) == 2:
            self.players = players
        else:
            self.players = [Player() for _ in range(2)]
        self.menu = menu if menu is not None else Menu()
        self.current_player_index = current_player_index

    def start_game(self):
        choice = self.menu.display_main_menu()
        if choice == '1':
            self.setup_players()
            self.play_game()
        else:
            self.quit_game()

    def setup_players(self):
        for number, player in enumerate(self.players, start=1):
            print(f"player {number} , enter your details:")
            player.choose_name()
            player.choose_symbol()
            print("--------------------")

    def play_game(self):
        while True:
            self.play_turn()
            if self.check_win() or self.check_draw():
                choice = self.menu.display_end_menu()
                if choice == '1':
                    self.reset_game()
                else:
                    self.quit_game()

    def play_turn(self):
        player = self.players[self.current_player_index]
        clear_console()
        self.board.display_board()
        print(f"{player.name}'s turn. Your symbol is {player.symbol}.")
        while True:
            try:
                choice = int(input("Enter your move (1-9): "))
            except ValueError:
                print("Invalid input. Please enter a number between 1 and 9.")
                continue
            if choice < 1 or choice > 9:
                print("Invalid choice. Please enter a number between 1 and 9.")
                continue
            if not self.board.is_valid_move(choice):
                print("Invalid move. The cell is already occupied. Please choose another cell.")
                continue
            # valid move — update and break
            self.board.update_board(choice, player.symbol)
            break
        # بعد الحركة نترك فحص الفوز والتعادل للحلقة الرئيسية ثم نبدل اللاعب
        self.switch_player()

    def check_win(self):
        win_combinations = [
            [0, 1, 2], [3, 4, 5], [6, 7, 8],  # Rows
            [0, 3, 6], [1, 4, 7], [2, 5, 8],  # Columns
            [0, 4, 8], [2, 4, 6]              # Diagonals
        ]
        for combo in win_combinations:
            a, b, c = combo
            if (self.board.board[a] == self.board.board[b] == self.board.board[c]):
                clear_console()
                self.board.display_board()
                # الفائز هو اللاعب الذي لعب للتو — قبل تبديل current_player_index
                winner_idx = 1 - self.current_player_index
                winner = self.players[winner_idx]
                print(f"Congratulations {winner.name}! You have won the game.")
                return True
        return False

    def check_draw(self):
        if all(not cell.isdigit() for cell in self.board.board):
            clear_console()
            self.board.display_board()
            print("It's a draw!")
            return True
        return False

    def reset_game(self):
        self.board.reset_board()
        self.current_player_index = 0

    def switch_player(self):
        self.current_player_index = 1 - self.current_player_index

    def quit_game(self):
        print("Thank you for playing! Goodbye.")
        exit()
# ...existing code...
class Menu:
    def display_main_menu(self):
        print("1. Start New Game")
        print("2. quit game")
        while True:
            choice = input("Enter your choice (1 or 2): ")
            if choice == '1' or choice == '2':
                return choice
            print("Invalid choice. Please enter 1 or 2.")

    def display_end_menu(self):
        menu_options = """
        Good Game!
        1. Play Again
        2. Quit Game
        Please enter your choice (1 or 2):
        """
        while True:
            choice = input(menu_options)
            if choice == '1' or choice == '2':
                return choice
            print("Invalid choice. Please enter 1 or 2.")
# ...existing code...
class Board:
    def __init__(self):
        self.reset_board()

    def display_board(self):
        for i in range(0, 9, 3):
            print("|".join(self.board[i:i+3]))
            if i < 6:
                print("-----")

    def update_board(self, choice, symbol):
        if self.is_valid_move(choice):
            self.board[choice-1] = symbol

    def reset_board(self):
        self.board = [str(i) for i in range(1, 10)]

    def is_valid_move(self, choice):
        return self.board[choice-1].isdigit()
# ...existing code...
class Player:
    def __init__(self):
        self.name = ""
        self.symbol = ""

    def choose_name(self):
        while True:
            name = input("Enter player name: ")
            if name.isalpha():
                self.name = name
                break
            print("Invalid name. Please enter a name with alphabetic characters only.")

    def choose_symbol(self):
        while True:
            symbol = input("Enter player symbol (a single letter): ")
            if symbol.isalpha() and len(symbol) == 1:
                self.symbol = symbol.upper()
                break
            print("Invalid symbol. Please enter a single letter only.")
# ...existing code...

# بدء اللعبة
start = Game()
start.start_game()