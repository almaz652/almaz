# almaz
import chess
import time

piece_values = {
    chess.PAWN: 100,
    chess.KNIGHT: 320,
    chess.BISHOP: 330,
    chess.ROOK: 500,
    chess.QUEEN: 900,
    chess.KING: 20000
}

center_squares = [chess.D4, chess.E4, chess.D5, chess.E5]

def evaluate(board):
    score = 0
    for square in chess.SQUARES:
        piece = board.piece_at(square)
        if piece:
            value = piece_values[piece.piece_type]
            if square in center_squares:
                value += 20
            if piece.color == chess.WHITE:
                score += value
            else:
                score -= value
    return score

def alphabeta(board, depth, alpha, beta):
    if depth == 0 or board.is_game_over():
        return evaluate(board)
    for move in board.legal_moves:
        board.push(move)
        score = -alphabeta(board, depth - 1, -beta, -alpha)
        board.pop()
        if score >= beta:
            return beta
        if score > alpha:
            alpha = score
    return alpha

def find_best_move(board, depth):
    best_move = None
    best_score = -999999
    for move in board.legal_moves:
        board.push(move)
        score = -alphabeta(board, depth - 1, -999999, 999999)
        board.pop()
        if score > best_score:
            best_score = score
            best_move = move
    return best_move

board = chess.Board()

while not board.is_game_over():
    print(board)
    if board.turn == chess.WHITE:
        move = input("Жүріс енгіз (мысалы e2e4): ")
        try:
            move = chess.Move.from_uci(move)
            if move in board.legal_moves:
                board.push(move)
            else:
                print("Қате жүріс!")
        except:
            print("Қате формат!")
    else:
        print("AI ойлап жатыр...")
        best_move = find_best_move(board, 3)
        print("AI жүрісі:", best_move)
        board.push(best_move)

print("Ойын аяқталды:", board.result())
