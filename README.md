mkdir chess-app && cd chess-app
npm init -y
npm install express socket.io chess.js stockfish
const express = require('express');
const http = require('http');
const { Server } = require('socket.io');
const { Chess } = require('chess.js');
const stockfish = require('stockfish');

const app = express();
const server = http.createServer(app);
const io = new Server(server);

// Active in-memory games storage
const games = {};

// Helper: Initialize Stockfish AI Bot for a room
function createBotEngine(gameId) {
  const engine = stockfish();
  engine.postMessage('uci');
  engine.postMessage('isready');

  engine.onmessage = (line) => {
    if (typeof line === 'string' && line.startsWith('bestmove')) {
      const moveLan = line.split(' ')[1]; // e.g. "e2e4"
      const game = games[gameId];
      if (!game) return;

      const from = moveLan.substring(0, 2);
      const to = moveLan.substring(2, 4);
      const promotion = moveLan.length === 5 ? moveLan[4] : 'q';

      const move = game.chess.move({ from, to, promotion });
      if (move) {
        io.to(gameId).emit('move_made', {
          move,
          fen: game.chess.fen(),
          isGameOver: game.chess.isGameOver()
        });
      }
    }
  };

  return engine;
}

// Serve complete single-page application
app.get('/', (req, res) => {
  res.send(`
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Online Chess Platform (PvP & AI Bot)</title>
  <link rel="stylesheet" href="https://unpkg.com/@chrisoakman/chessboardjs@1.0.0/dist/chessboard-1.0.0.min.css" />
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background: #1e1e24;
      color: #fff;
      display: flex;
      justify-content: center;
      align-items: flex-start;
      padding: 40px 20px;
      gap: 30px;
      min-height: 100vh;
    }
    #game-container { display: flex; flex-direction: column; align-items: center; }
    #mode-selection { margin-bottom: 20px; display: flex; gap: 15px; }
    .btn {
      padding: 12px 20px;
      font-size: 15px;
      font-weight: bold;
      background: #81b64c;
      color: white;
      border: none;
      border-radius: 6px;
      cursor: pointer;
      transition: background 0.2s;
    }
    .btn:hover { background: #96c860; }
    .btn-bot { background: #3a86ef; }
    .btn-bot:hover { background: #5698f1; }
    #board { width: 480px; }
    #status { margin-top: 15px; font-size: 16px; font-weight: bold; color: #81b64c; text-align: center; }
    #chat-panel {
      width: 340px;
      height: 540px;
      background: #2b2b36;
      border-radius: 8px;
      display: flex;
      flex-direction: column;
      box-shadow: 0 4px 15px rgba(0,0,0,0.4);
    }
    #chat-header {
      background: #383848;
      padding: 15px;
      font-weight: bold;
      border-top-left-radius: 8px;
      border-top-right-radius: 8px;
      font-size: 16px;
    }
    #chat-messages {
      flex: 1;
      padding: 15px;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }
    .msg {
      background: #3a3a4c;
      padding: 8px 12px;
      border-radius: 6px;
      font-size: 14px;
      word-break: break-word;
    }
    .msg .author { font-weight: bold; color: #81b64c; margin-right: 5px; }
    #chat-input-area {
      display: flex;
      padding: 10px;
      background: #23232d;
      border-bottom-left-radius: 8px;
      border-bottom-right-radius: 8px;
      gap: 8px;
    }
    #chat-input {
      flex: 1;
      padding: 10px;
      background: #1e1e24;
      color: #fff;
      border: 1px solid #383848;
      border-radius: 4px;
      outline: none;
    }
  </style>
</head>
<body>

  <div id="game-container">
    <div id="mode-selection">
      <button class="btn" onclick="startGame('pvp')">🎮 Play vs Online Player</button>
      <button class="btn btn-bot" onclick="startGame('bot')">🤖 Play vs Bot (Stockfish)</button>
    </div>
    <div id="board"></div>
    <div id="status">Select a game mode above to start!</div>
  </div>

  <div id="chat-panel">
    <div id="chat-header">Live Chat</div>
    <div id="chat-messages"></div>
    <div id="chat-input-area">
      <input type="text" id="chat-input" placeholder="Type a message..." />
      <button class="btn" onclick="sendMsg()">Send</button>
    </div>
  </div>

  <!-- Third-party Client Libraries -->
  <script src="https://code.jquery.com/jquery-3.5.1.min.js"></script>
  <script src="https://unpkg.com/@chrisoakman/chessboardjs@1.0.0/dist/chessboard-1.0.0.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/chess.js/0.10.3/chess.min.js"></script>
  <script src="/socket.io/socket.io.js"></script>

  <script>
    const socket = io();
    let gameId = '';
    let playerColor = 'spectator';
    const chess = new Chess();

    const board = Chessboard('board', {
      draggable: true,
      position: 'start',
      onDragStart: (source, piece) => {
        if (chess.game_over() || playerColor === 'spectator') return false;
        if ((playerColor === 'w' && piece.search(/^b/) !== -1) ||
            (playerColor === 'b' && piece.search(/^w/) !== -1)) {
          return false;
        }
      },
      onDrop: (source, target) => {
        const move = { from: source, to: target, promotion: 'q' };
        socket.emit('make_move', { gameId, move });
      }
    });

    function startGame(mode) {
      gameId = mode === 'bot' ? 'bot-' + Math.floor(Math.random() * 1000) : 'room-1';
      socket.emit('join_game', { gameId, mode });
    }

    socket.on('init_game', (data) => {
      playerColor = data.color;
      chess.load(data.fen);
      board.position(data.fen);
      if (playerColor === 'b') board.orientation('black');
      $('#status').text('Mode: ' + data.mode.toUpperCase() + ' | Playing as: ' + (playerColor === 'w' ? 'White' : 'Black'));
    });

    socket.on('move_made', (data) => {
      chess.load(data.fen);
      board.position(data.fen);
      if (data.isGameOver) $('#status').text('Game Over!');
    });

    function sendMsg() {
      const text = $('#chat-input').val().trim();
      if (text && gameId) {
        socket.emit('send_chat', { gameId, user: playerColor.toUpperCase(), text });
        $('#chat-input').val('');
      }
    }

    $('#chat-input').on('keypress', (e) => { if (e.which === 13) sendMsg(); });

    socket.on('receive_chat', (data) => {
      $('#chat-messages').append('<div class="msg"><span class="author">' + data.user + ':</span> ' + data.text + '</div>');
      $('#chat-messages').scrollTop($('#chat-messages')[0].scrollHeight);
    });
  </script>
</body>
</html>
  `);
});

// Socket.io Game & Chat Handler
io.on('connection', (socket) => {
  console.log(`Connected: ${socket.id}`);

  socket.on('join_game', ({ gameId, mode }) => {
    socket.join(gameId);

    if (!games[gameId]) {
      games[gameId] = {
        chess: new Chess(),
        players: [],
        mode: mode || 'pvp',
        engine: mode === 'bot' ? createBotEngine(gameId) : null
      };
    }

    const game = games[gameId];
    let color = 'spectator';

    if (game.mode === 'bot') {
      color = 'w';
      game.players = [{ id: socket.id, color: 'w' }];
    } else {
      if (game.players.length === 0) {
        game.players.push({ id: socket.id, color: 'w' });
        color = 'w';
      } else if (game.players.length === 1) {
        game.players.push({ id: socket.id, color: 'b' });
        color = 'b';
      }
    }

    socket.emit('init_game', {
      color,
      fen: game.chess.fen(),
      mode: game.mode
    });
  });

  socket.on('make_move', ({ gameId, move }) => {
    const game = games[gameId];
    if (!game) return;

    try {
      const result = game.chess.move(move);
      if (result) {
        io.to(gameId).emit('move_made', {
          move: result,
          fen: game.chess.fen(),
          isGameOver: game.chess.isGameOver()
        });

        // Trigger Stockfish AI move if playing against Bot
        if (game.mode === 'bot' && !game.chess.isGameOver()) {
          setTimeout(() => {
            game.engine.postMessage(`position fen ${game.chess.fen()}`);
            game.engine.postMessage('go depth 5');
          }, 300);
        }
      }
    } catch (e) {
      socket.emit('invalid_move', 'Illegal move.');
    }
  });

  socket.on('send_chat', ({ gameId, user, text }) => {
    io.to(gameId).emit('receive_chat', {
      user: user || 'Player',
      text
    });
  });
});

const PORT = process.env.PORT || 3000;
server.listen(PORT, () => {
  console.log(`Chess application running at http://localhost:${PORT}`);
});
