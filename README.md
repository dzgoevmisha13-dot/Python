import socket, threading, pickle, time, random, math, sys, os

from kivy.app import App
from kivy.uix.screenmanager import ScreenManager, Screen
from kivy.uix.widget import Widget
from kivy.uix.button import Button
from kivy.uix.label import Label
from kivy.uix.boxlayout import BoxLayout
from kivy.uix.textinput import TextInput
from kivy.uix.floatlayout import FloatLayout
from kivy.uix.scrollview import ScrollView
from kivy.uix.popup import Popup
from kivy.graphics import Color, Rectangle, Ellipse, Line
from kivy.clock import Clock
from kivy.core.window import Window
from kivy.metrics import dp

# ============ КОНСТАНТЫ ============
MAP_W, MAP_H = 2400, 1800
PLAYER_SIZE = 40
SURV_SPEED = 3.0
KILLER_SPEED = 3.4
WOUNDED_SPEED = 2.2
GAME_DURATION = 300.0
PORT = 5555

ROTTEN, ATHLETE, MEDIC, INVISIBLE, JASON = "rotten", "athlete", "medic", "invisible", "jason"
SURVIVOR_CHARS = [ROTTEN, ATHLETE, MEDIC, INVISIBLE]

CHAR_NAMES = {
    ROTTEN: "Гнилой", ATHLETE: "Спортсмен", MEDIC: "Медик",
    INVISIBLE: "Невидимка", JASON: "Джэйсон"
}
CHAR_DESC = {
    ROTTEN: "При уроне — ускорение ×2 на 5с. Видит убийцу 3с в начале",
    ATHLETE: "Прыжок через окно → +25% скорости на 1с",
    MEDIC: "Лечит раненого рядом 5 секунд, себя не может",
    INVISIBLE: "Полупрозрачен на расстоянии",
    JASON: "Удар ранит, промах −20% скорости. Сталкер: невидим 5с + видит всех",
}
HEALTHY, WOUNDED, DEAD = "healthy", "wounded", "dead"

CHAR_COLORS = {
    ROTTEN: (0.51, 0.63, 0.31), ATHLETE: (0.27, 0.59, 0.86),
    MEDIC: (0.82, 0.31, 0.31), INVISIBLE: (0.71, 0.71, 0.90),
    JASON: (0.27, 0.08, 0.08)
}

C_GREEN = (0.22, 0.55, 0.22); C_DGREEN = (0.08, 0.27, 0.08)
C_BROWN = (0.47, 0.29, 0.16); C_LBROWN = (0.65, 0.45, 0.29)
C_RED = (0.78, 0.18, 0.18); C_GRAY = (0.4, 0.4, 0.4)
C_YELLOW = (0.94, 0.86, 0.35); C_ORANGE = (1.0, 0.59, 0.2)
C_CYAN = (0.47, 0.78, 0.86); C_DARK = (0.1, 0.1, 0.1)
C_WHITE = (1, 1, 1); C_BLACK = (0, 0, 0)

# ============ УТИЛИТЫ ============
def rect_col(r1, r2):
    return (r1[0] < r2[0] + r2[2] and r1[0] + r1[2] > r2[0] and
            r1[1] < r2[1] + r2[3] and r1[1] + r1[3] > r2[1])

def dist(a, b):
    return math.hypot(a[0] - b[0], a[1] - b[1])

def get_local_ip():
    try:
        s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
        s.connect(('8.8.8.8', 80))
        ip = s.getsockname()[0]; s.close()
        return ip
    except Exception:
        return "127.0.0.1"

# ============ КАРТА ============
class GameMap:
    def __init__(self):
        self.walls = []; self.windows = []; self.trees = []
        self.generate()

    def generate(self):
        rnd = random.Random(42)
        t = 40
        self.walls += [(0, 0, MAP_W, t), (0, MAP_H - t, MAP_W, t),
                       (0, 0, t, MAP_H), (MAP_W - t, 0, t, MAP_H)]
        self.walls += [(450, 200, 35, 350), (450, 700, 35, 300), (450, 1150, 35, 300)]
        self.windows += [(450, 550, 35, 150), (450, 1000, 35, 150)]
        self.walls += [(950, 150, 35, 400), (950, 700, 35, 350), (950, 1250, 35, 400)]
        self.windows += [(950, 550, 35, 150), (950, 1050, 35, 200)]
        self.walls += [(1450, 250, 35, 350), (1450, 750, 35, 300), (1450, 1250, 35, 350)]
        self.windows += [(1450, 600, 35, 150), (1450, 1050, 35, 200)]
        self.walls += [(1950, 200, 35, 400), (1950, 800, 35, 400), (1950, 1350, 35, 300)]
        self.windows += [(1950, 600, 35, 200), (1950, 1200, 35, 150)]
        self.walls += [(100, 650, 300, 35), (600, 900, 250, 35), (1100, 500, 250, 35),
                       (1650, 900, 250, 35), (1000, 1550, 400, 35)]
        self.windows += [(400, 650, 200, 35), (850, 900, 250, 35),
                         (1350, 500, 300, 35), (1900, 900, 200, 35)]
        for _ in range(70):
            tx = rnd.randint(80, MAP_W - 80); ty = rnd.randint(80, MAP_H - 80)
            self.trees.append((tx, ty, rnd.randint(14, 26)))

    def check_walls(self, x, y, sz):
        r = (x - sz / 2, y - sz / 2, sz, sz)
        return any(rect_col(r, w) for w in self.walls)

    def check_windows(self, x, y, sz):
        r = (x - sz / 2, y - sz / 2, sz, sz)
        return any(rect_col(r, w) for w in self.windows)

    def can_move(self, x, y, is_killer, sz):
        if self.check_walls(x, y, sz): return False
        if is_killer and self.check_windows(x, y, sz): return False
        if x < sz / 2 or x > MAP_W - sz / 2 or y < sz / 2 or y > MAP_H - sz / 2: return False
        return True

    def move(self, x, y, dx, dy, is_killer, sz):
        if self.can_move(x + dx, y + dy, is_killer, sz): return x + dx, y + dy
        if self.can_move(x + dx, y, is_killer, sz): return x + dx, y
        if self.can_move(x, y + dy, is_killer, sz): return x, y + dy
        return x, y

# ============ ИГРОК ============
class Player:
    def __init__(self, pid, char, x, y):
        self.pid = pid; self.char = char
        self.x, self.y = x, y
        self.state = HEALTHY
        self.is_killer = (char == JASON)
        self.speed_boost = 0; self.speed_mult = 1.0
        self.invisible = 0; self.killer_hint = 0
        self.attack_cd = 0; self.miss_slow = 0; self.stalker_cd = 0
        self.heal_time = 0; self.heal_target = None; self.heal_start = (0, 0)
        self.was_in_window = False

    def get_speed(self):
        if self.is_killer:
            s = KILLER_SPEED
            if self.miss_slow > 0: s *= 0.8
        else:
            s = WOUNDED_SPEED if self.state == WOUNDED else SURV_SPEED
        if self.speed_boost > 0: s *= self.speed_mult
        return s

    def net(self):
        return {
            'pid': self.pid, 'char': self.char, 'x': self.x, 'y': self.y,
            'state': self.state, 'is_killer': self.is_killer,
            'invisible': (self.invisible > 0) if self.is_killer else False,
            'healing': self.heal_time > 0,
            'killer_hint': self.killer_hint > 0,
        }

# ============ СЕРВЕР ============
class GameServer:
    def __init__(self, port=PORT):
        self.sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        self.sock.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
        self.sock.bind(('0.0.0.0', port))
        self.sock.listen(6)
        self.clients = {}; self.players = {}; self.inputs = {}
        self.lock = threading.Lock()
        self.running = True; self.next_pid = 1
        self.started = False; self.game_over = False; self.winner = None
        self.time_left = GAME_DURATION
        self.spawn_survivor = 0
        self.map = GameMap()

    def start(self):
        threading.Thread(target=self._accept_loop, daemon=True).start()
        threading.Thread(target=self._tick_loop, daemon=True).start()

    def _accept_loop(self):
        while self.running:
            try:
                conn, _ = self.sock.accept()
                threading.Thread(target=self._client, args=(conn,), daemon=True).start()
            except Exception:
                break

    def _client(self, conn):
        pid = None
        try:
            msg = pickle.loads(conn.recv(4096))
            if msg['type'] != 'join':
                conn.close(); return
            with self.lock:
                pid = self.next_pid; self.next_pid += 1
                is_killer = msg['char'] == JASON
                killers = sum(1 for p in self.players.values() if p.is_killer)
                survs = sum(1 for p in self.players.values() if not p.is_killer)
                if is_killer and killers >= 1:
                    conn.send(pickle.dumps({'type': 'error', 'msg': 'Убийца уже есть'}))
                    conn.close(); return
                if not is_killer and survs >= 4:
                    conn.send(pickle.dumps({'type': 'error', 'msg': 'Максимум 4 выживших'}))
                    conn.close(); return
                if is_killer:
                    x, y = MAP_W - 200, MAP_H - 200
                else:
                    x, y = 200 + self.spawn_survivor * 150, 200
                    self.spawn_survivor += 1
                p = Player(pid, msg['char'], x, y)
                if p.char == ROTTEN: p.killer_hint = 180
                self.players[pid] = p
                self.clients[pid] = conn
                self.inputs[pid] = {}
            conn.send(pickle.dumps({'type': 'joined', 'pid': pid}))
            while self.running:
                data = conn.recv(8192)
                if not data: break
                m = pickle.loads(data)
                if m['type'] == 'input':
                    with self.lock: self.inputs[pid] = m['keys']
                elif m['type'] == 'start':
                    with self.lock:
                        if not self.started:
                            self.started = True
                            self.time_left = GAME_DURATION
        except Exception:
            pass
        finally:
            with self.lock:
                self.clients.pop(pid, None)
                self.players.pop(pid, None)
                self.inputs.pop(pid, None)

    def _tick_loop(self):
        last = time.time()
        while self.running:
            time.sleep(1 / 60)
            now = time.time(); dt = now - last; last = now
            with self.lock: self._update(dt)
            self._broadcast()

    def _update(self, dt):
        if not self.started or self.game_over: return
        self.time_left -= dt
        if self.time_left <= 0:
            self.game_over = True; self.winner = 'survivors'; return

        for pid, p in list(self.players.items()):
            if p.state == DEAD: continue
            k = self.inputs.get(pid, {})
            dx = (1 if k.get('right') else 0) - (1 if k.get('left') else 0)
            dy = (1 if k.get('up') else 0) - (1 if k.get('down') else 0)
            if dx or dy:
                L = math.hypot(dx, dy); dx /= L; dy /= L
                sp = p.get_speed() * dt * 60
                p.x, p.y = self.map.move(p.x, p.y, dx * sp, dy * sp, p.is_killer, PLAYER_SIZE)
                if p.char == ATHLETE and not p.is_killer:
                    in_w = self.map.check_windows(p.x, p.y, PLAYER_SIZE)
                    if in_w and not p.was_in_window:
                        p.speed_boost = 60; p.speed_mult = 1.25
                    p.was_in_window = in_w

            for a in ('speed_boost', 'killer_hint', 'attack_cd', 'miss_slow', 'stalker_cd'):
                v = getattr(p, a)
                if v > 0: setattr(p, a, v - 1)
            if p.char == JASON and p.invisible > 0:
                p.invisible -= 1

            if p.is_killer and k.get('attack') and p.attack_cd <= 0:
                p.attack_cd = 40; hit = False
                for op, o in self.players.items():
                    if op == pid or o.is_killer or o.state == DEAD: continue
                    if dist((p.x, p.y), (o.x, o.y)) < 70:
                        if o.state == HEALTHY:
                            o.state = WOUNDED
                            if o.char == ROTTEN:
                                o.speed_boost = 300; o.speed_mult = 2.0
                        elif o.state == WOUNDED:
                            o.state = DEAD
                        hit = True; break
                if not hit: p.miss_slow = 60

            if p.is_killer and k.get('stalker') and p.stalker_cd <= 0:
                p.invisible = 300; p.stalker_cd = 900

            if p.char == MEDIC and p.state != DEAD and k.get('heal'):
                if p.heal_time == 0:
                    for op, o in self.players.items():
                        if op == pid or o.is_killer: continue
                        if o.state == WOUNDED and dist((p.x, p.y), (o.x, o.y)) < 90:
                            p.heal_target = op; p.heal_time = 300
                            p.heal_start = (p.x, p.y); break
                else:
                    if dist((p.x, p.y), p.heal_start) > 4:
                        p.heal_time = 0; p.heal_target = None
                    else:
                        p.heal_time -= 1
                        if p.heal_time <= 0 and p.heal_target:
                            t = self.players.get(p.heal_target)
                            if t and t.state == WOUNDED: t.state = HEALTHY
                            p.heal_target = None
            elif p.char == MEDIC and p.heal_time > 0 and not k.get('heal'):
                p.heal_time = 0; p.heal_target = None

        alive = [p for p in self.players.values() if not p.is_killer and p.state != DEAD]
        has_killer = any(p.is_killer for p in self.players.values())
        if has_killer and not alive:
            self.game_over = True; self.winner = 'killer'

    def _broadcast(self):
        with self.lock:
            data = {
                'type': 'state',
                'players': {pid: p.net() for pid, p in self.players.items()},
                'time_left': self.time_left,
                'started': self.started,
                'game_over': self.game_over,
                'winner': self.winner,
            }
        pkt = pickle.dumps(data)
        for pid, c in list(self.clients.items()):
            try: c.send(pkt)
            except Exception: pass

    def stop(self):
        self.running = False
        try: self.sock.close()
        except Exception: pass

# ============ КЛИЕНТ ============
class GameClient:
    def __init__(self):
        self.sock = None; self.pid = None
        self.players = {}; self.time_left = GAME_DURATION
        self.started = False; self.game_over = False
        self.winner = None; self.running = False
        self.error = None

    def connect(self, host, char):
        self.sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        self.sock.settimeout(5)
        try:
            self.sock.connect((host, PORT))
            self.sock.send(pickle.dumps({'type': 'join', 'char': char}))
            msg = pickle.loads(self.sock.recv(4096))
            if msg['type'] == 'error':
                self.error = msg['msg']; self.sock.close(); self.sock = None
                return False
            if msg['type'] == 'joined':
                self.pid = msg['pid']
                self.running = True
                threading.Thread(target=self._recv, daemon=True).start()
                return True
        except Exception as e:
            self.error = f"Ошибка: {e}"
            return False
        return False

    def _recv(self):
        while self.running:
            try:
                data = self.sock.recv(32768)
                if not data: break
                m = pickle.loads(data)
                if m['type'] == 'state':
                    self.players = m['players']
                    self.time_left = m['time_left']
                    self.started = m['started']
                    self.game_over = m['game_over']
                    self.winner = m['winner']
            except Exception:
                break

    def send_input(self, keys):
        try: self.sock.send(pickle.dumps({'type': 'input', 'keys': keys}))
        except Exception: pass

    def send_start(self):
        try: self.sock.send(pickle.dumps({'type': 'start'}))
        except Exception: pass

    def close(self):
        self.running = False
        try: self.sock.close()
        except Exception: pass

# ============ ЭКРАНЫ ============
class MenuScreen(Screen):
    def __init__(self, app, **kwargs):
        super().__init__(**kwargs)
        self.app = app
        root = BoxLayout(orientation='vertical', padding=dp(20), spacing=dp(15))
        root.add_widget(Label(text="", size_hint=(1, 0.15)))
        root.add_widget(Label(text="KILLER GAME", font_size=dp(46), bold=True,
                              color=C_RED, size_hint=(1, 0.12)))
        root.add_widget(Label(text="Выживи 5 минут или убей всех",
                              font_size=dp(15), color=C_GRAY, size_hint=(1, 0.07)))
        root.add_widget(Label(text="", size_hint=(1, 0.05)))

        b = Button(text="Создать сервер", font_size=dp(20),
                   size_hint=(0.7, 0.12), pos_hint={'center_x': 0.5})
        b.bind(on_press=lambda *a: self.app.go_host()); root.add_widget(b)

        b = Button(text="Подключиться", font_size=dp(20),
                   size_hint=(0.7, 0.12), pos_hint={'center_x': 0.5})
        b.bind(on_press=lambda *a: self.app.go_join()); root.add_widget(b)

        b = Button(text="Выйти", font_size=dp(20),
                   size_hint=(0.7, 0.12), pos_hint={'center_x': 0.5},
                   background_color=(0.6, 0.2, 0.2, 1))
        b.bind(on_press=lambda *a: self.app.stop()); root.add_widget(b)

        root.add_widget(Label(text="", size_hint=(1, 0.2)))
        self.add_widget(root)

class CharSelectScreen(Screen):
    def __init__(self, app, **kwargs):
        super().__init__(**kwargs)
        self.app = app
        root = BoxLayout(orientation='vertical', padding=dp(10), spacing=dp(8))
        root.add_widget(Label(text="Выбор героя", font_size=dp(28), bold=True,
                              size_hint=(1, 0.1)))
        scroll = ScrollView(size_hint=(1, 0.8))
        inner = BoxLayout(orientation='vertical', size_hint=(1, None), spacing=dp(8))
        inner.bind(minimum_height=inner.setter('height'))

        inner.add_widget(Label(text="ВЫЖИВШИЕ (макс 4)", font_size=dp(16),
                               color=C_GREEN, size_hint=(1, None), height=dp(30)))
        for ch in SURVIVOR_CHARS:
            inner.add_widget(self._row(ch, "ВЫЖИВШИЙ"))

        inner.add_widget(Label(text="УБИЙЦА (макс 1)", font_size=dp(16),
                               color=C_RED, size_hint=(1, None), height=dp(30)))
        inner.add_widget(self._row(JASON, "УБИЙЦА"))

        scroll.add_widget(inner)
        root.add_widget(scroll)
        b = Button(text="Назад", font_size=dp(18), size_hint=(0.4, 0.08),
                   pos_hint={'center_x': 0.5})
        b.bind(on_press=lambda *a: self.app.go_menu())
        root.add_widget(b)
        self.add_widget(root)

    def _row(self, ch, role):
        col = CHAR_COLORS[ch]
        btn = Button(
            text=f"[b]{CHAR_NAMES[ch]}[/b] — {role}\n{CHAR_DESC[ch]}",
            markup=True, font_size=dp(14),
            background_normal='',
            background_color=(col[0] * 0.55, col[1] * 0.55, col[2] * 0.55, 1),
            color=C_WHITE,
            size_hint=(1, None), height=dp(85),
            halign='center', valign='middle'
        )
        btn.bind(on_press=lambda *a, c=ch: self.app.select_char(c))
        return btn

class JoinScreen(Screen):
    def __init__(self, app, **kwargs):
        super().__init__(**kwargs)
        self.app = app
        root = BoxLayout(orientation='vertical', padding=dp(25), spacing=dp(15))
        root.add_widget(Label(text="", size_hint=(1, 0.15)))
        root.add_widget(Label(text="IP сервера:", font_size=dp(22), size_hint=(1, 0.1)))
        self.ip_input = TextInput(text="127.0.0.1", font_size=dp(24),
                                  multiline=False, size_hint=(0.8, 0.1),
                                  pos_hint={'center_x': 0.5})
        root.add_widget(self.ip_input)

        b = Button(text="Подключиться", font_size=dp(20),
                   size_hint=(0.7, 0.12), pos_hint={'center_x': 0.5})
        b.bind(on_press=self._on_connect); root.add_widget(b)

        b = Button(text="Назад", font_size=dp(18),
                   size_hint=(0.5, 0.1), pos_hint={'center_x': 0.5})
        b.bind(on_press=lambda *a: self.app.go_menu()); root.add_widget(b)
        root.add_widget(Label(text="", size_hint=(1, 0.2)))
        self.add_widget(root)

    def _on_connect(self, *args):
        self.app.pending_ip = self.ip_input.text.strip() or "127.0.0.1"
        self.app.sm.current = 'charselect'

class GameScreen(Screen):
    def __init__(self, app, client, is_host, game_map, **kwargs):
        super().__init__(**kwargs)
        self.app = app; self.client = client
        self.is_host = is_host; self.game_map = game_map
        self.move_keys = {}; self.action_keys = {}
        self.in_game = False
        self._gameover_shown = False

        self.container = FloatLayout()
        self.add_widget(self.container)

        # Лобби
        self.lobby_widgets = []
        title = Label(text="ЛОББИ", font_size=dp(30), bold=True,
                      size_hint=(1, None), height=dp(60),
                      pos_hint={'x': 0, 'top': 1})
        self.container.add_widget(title); self.lobby_widgets.append(title)

        self.player_list = Label(text="Подключение...", font_size=dp(15),
                                 size_hint=(1, None), height=dp(300),
                                 pos_hint={'x': 0, 'top': 0.92})
        self.container.add_widget(self.player_list)
        self.lobby_widgets.append(self.player_list)

        self.start_btn = Button(text="НАЧАТЬ ИГРУ", font_size=dp(20),
                                size_hint=(0.55, None), height=dp(70),
                                pos_hint={'x': 0.225, 'y': 0.15})
        self.start_btn.bind(on_press=lambda *a: self.client.send_start())
        self.container.add_widget(self.start_btn)
        self.lobby_widgets.append(self.start_btn)

        self.status_label = Label(text="", font_size=dp(14), color=C_GRAY,
                                  size_hint=(1, None), height=dp(30),
                                  pos_hint={'x': 0, 'y': 0.05})
        self.container.add_widget(self.status_label)
        self.lobby_widgets.append(self.status_label)

        self.game_widget = None
        self.hud_labels = []
        self.action_buttons = []
        self._tick_event = None

    def on_enter(self):
        if not self._tick_event:
            self._tick_event = Clock.schedule_interval(self.update, 1/30)

    def on_leave(self):
        if self._tick_event:
            Clock.unschedule(self._tick_event)
            self._tick_event = None

    def update(self, dt):
        if not self.in_game and self.client.started:
            self._switch_to_game()
        if self.in_game:
            combined = dict(self.move_keys)
            combined.update(self.action_keys)
            self.client.send_input(combined)
            if self.game_widget:
                self.game_widget.redraw()
            if self.client.game_over:
                self._show_gameover()
        else:
            self._update_lobby()

    def _update_lobby(self):
        lines = []
        for pid, p in self.client.players.items():
            role = "УБИЙЦА" if p['is_killer'] else "Выживший"
            marker = " ← ВЫ" if pid == self.client.pid else ""
            lines.append(f"{CHAR_NAMES[p['char']]} [{role}]{marker}")
        self.player_list.text = "\n".join(lines) if lines else "Подключение..."
        self.start_btn.opacity = 1 if self.is_host else 0
        self.start_btn.disabled = not self.is_host
        if self.is_host:
            ip = get_local_ip()
            self.status_label.text = (
                f"Ваш IP: {ip}  |  Игроков: {len(self.client.players)}/5")
        else:
            self.status_label.text = "Ждём хоста..."

    def _switch_to_game(self):
        self.in_game = True
        for w in self.lobby_widgets:
            self.container.remove_widget(w)
        self.lobby_widgets = []

        self.game_widget = GameWidget(self.client, self.game_map, self,
                                       size_hint=(1, 1), pos_hint={'x': 0, 'y': 0})
        self.container.add_widget(self.game_widget)

        self.timer_label = Label(text="5:00", font_size=dp(26), bold=True,
                                 size_hint=(0.3, None), height=dp(40),
                                 pos_hint={'center_x': 0.5, 'top': 0.98})
        self.container.add_widget(self.timer_label)

        self.state_label = Label(text="", font_size=dp(16), bold=True,
                                 size_hint=(0.4, None), height=dp(30),
                                 pos_hint={'x': 0.02, 'top': 0.98})
        self.container.add_widget(self.state_label)

        self.char_label = Label(text="", font_size=dp(13), color=C_WHITE,
                                size_hint=(0.4, None), height=dp(25),
                                pos_hint={'x': 0.02, 'top': 0.92})
        self.container.add_widget(self.char_label)

        me = self.client.players.get(self.client.pid)
        if me:
            self.char_label.text = f"Герой: {CHAR_NAMES[me['char']]}"
            if me['char'] == JASON:
                self._make_btn("УДАР", 0.10, 'attack', C_RED)
                self._make_btn("СТАЛК", 0.32, 'stalker', (0.4, 0.1, 0.4, 1))
            elif me['char'] == MEDIC:
                self._make_btn("ЛЕЧИТЬ", 0.10, 'heal', C_GREEN)

    def _make_btn(self, text, y, key, color):
        btn = Button(text=text, font_size=dp(15), bold=True,
                     size_hint=(None, None), size=(dp(90), dp(90)),
                     pos_hint={'right': 0.98, 'y': y},
                     background_normal='', background_color=color)
        btn.bind(on_press=lambda *a, k=key: self.action_keys.update({k: True}))
        btn.bind(on_release=lambda *a, k=key: self.action_keys.pop(k, None))
        self.container.add_widget(btn)
        self.action_buttons.append(btn)

    def _show_gameover(self):
        if self._gameover_shown: return
        self._gameover_shown = True
        overlay = FloatLayout()
        bg = Button(background_color=(0, 0, 0, 0.75), disabled=True,
                    size_hint=(1, 1), pos_hint={'x': 0, 'y': 0})
        overlay.add_widget(bg)

        if self.client.winner == 'survivors':
            msg, col = "ВЫЖИВШИЕ ПОБЕДИЛИ!", C_GREEN
        elif self.client.winner == 'killer':
            msg, col = "УБИЙЦА ПОБЕДИЛ!", C_RED
        else:
            msg, col = "ИГРА ОКОНЧЕНА", C_WHITE

        lbl = Label(text=msg, font_size=dp(32), bold=True, color=col,
                    size_hint=(1, None), height=dp(60),
                    pos_hint={'center_x': 0.5, 'center_y': 0.55})
        overlay.add_widget(lbl)

        btn = Button(text="В МЕНЮ", font_size=dp(20),
                     size_hint=(0.4, None), height=dp(60),
                     pos_hint={'center_x': 0.5, 'center_y': 0.35})
        btn.bind(on_press=lambda *a: self.app.return_to_menu())
        overlay.add_widget(btn)
        self.container.add_widget(overlay)

# ============ ВИДЖЕТ ОТРИСОВКИ ============
class GameWidget(Widget):
    def __init__(self, client, game_map, screen, **kwargs):
        super().__init__(**kwargs)
        self.client = client
        self.game_map = game_map
        self.screen = screen
        self.joystick_active = False
        self.joystick_center = None
        self.joystick_current = None

    # --- Тач-управление ---
    def on_touch_down(self, touch):
        # Джойстик: левая нижняя часть экрана
        if touch.x < self.width * 0.55 and touch.y < self.height * 0.65:
            self.joystick_active = True
            self.joystick_center = (touch.x, touch.y)
            self.joystick_current = (touch.x, touch.y)
            touch.grab(self)
            return True
        return super().on_touch_down(touch)

    def on_touch_move(self, touch):
        if touch.grab_current is self and self.joystick_active:
            self.joystick_current = (touch.x, touch.y)
            dx = touch.x - self.joystick_center[0]
            dy = touch.y - self.joystick_center[1]
            th = dp(18)
            self.screen.move_keys = {}
            if dx > th: self.screen.move_keys['right'] = True
            if dx < -th: self.screen.move_keys['left'] = True
            if dy > th: self.screen.move_keys['up'] = True
            if dy < -th: self.screen.move_keys['down'] = True
            return True
        return super().on_touch_move(touch)

    def on_touch_up(self, touch):
        if touch.grab_current is self:
            touch.ungrab(self)
            self.joystick_active = False
            self.joystick_center = None
            self.joystick_current = None
            self.screen.move_keys = {}
            return True
        return super().on_touch_up(touch)

    # --- Отрисовка ---
    def redraw(self, *args):
        self.canvas.clear()
        me = self.client.players.get(self.client.pid)
        if not me:
            with self.canvas:
                Color(*C_DARK)
                Rectangle(pos=self.pos, size=self.size)
            return

        zoom = max(1.0, self.width / 620.0)
        cam_p = me
        if me['state'] == DEAD:
            targets = [p for p in self.client.players.values()
                       if not p['is_killer'] and p['state'] != DEAD]
            if targets: cam_p = targets[0]

        view_w = self.width / zoom
        view_h = self.height / zoom
        cam_x = max(0, min(MAP_W - view_w, cam_p['x'] - view_w / 2))
        cam_y = max(0, min(MAP_H - view_h, cam_p['y'] - view_h / 2))

        def w2s(wx, wy):
            return ((wx - cam_x) * zoom, (wy - cam_y) * zoom)

        with self.canvas:
            Color(*C_DGREEN)
            Rectangle(pos=self.pos, size=self.size)

            # Деревья
            for tx, ty, tr in self.game_map.trees:
                sx, sy = w2s(tx, ty)
                r = tr * zoom
                if -r < sx < self.width + r and -r < sy < self.height + r:
                    Color(0.22, 0.55, 0.22)
                    Ellipse(pos=(sx - r, sy - r), size=(r * 2, r * 2))
                    Color(0.08, 0.27, 0.08)
                    Line(circle=(sx, sy, r), width=2)

            # Окна
            for w in self.game_map.windows:
                sx, sy = w2s(w[0], w[1])
                sw, sh = w[2] * zoom, w[3] * zoom
                if sx < self.width and sy < self.height and sx + sw > 0 and sy + sh > 0:
                    Color(*C_CYAN)
                    Rectangle(pos=(sx, sy), size=(sw, sh))
                    Color(*C_WHITE)
                    Line(rectangle=(sx, sy, sw, sh), width=2)

            # Стены
            for w in self.game_map.walls:
                sx, sy = w2s(w[0], w[1])
                sw, sh = w[2] * zoom, w[3] * zoom
                if sx < self.width and sy < self.height and sx + sw > 0 and sy + sh > 0:
                    Color(*C_BROWN)
                    Rectangle(pos=(sx, sy), size=(sw, sh))
                    Color(*C_LBROWN)
                    Line(rectangle=(sx, sy, sw, sh), width=2)

            # Игроки
            killer_pos = None
            for pid, p in self.client.players.items():
                if p['is_killer']: killer_pos = (p['x'], p['y'])

            for pid, p in self.client.players.items():
                if p['state'] == DEAD: continue
                if (p['is_killer'] and p['invisible']
                        and not me['is_killer'] and pid != self.client.pid):
                    continue

                sx, sy = w2s(p['x'], p['y'])
                size_px = PLAYER_SIZE * zoom
                if sx + size_px < 0 or sx - size_px > self.width: continue
                if sy + size_px < 0 or sy - size_px > self.height: continue

                alpha = 1.0
                if p['char'] == INVISIBLE and pid != self.client.pid:
                    d = dist((me['x'], me['y']), (p['x'], p['y']))
                    alpha = max(0.15, min(1.0, max(0, (200 - d) / 200) + 0.15))

                col = CHAR_COLORS[p['char']]
                if p['state'] == WOUNDED:
                    col = (min(1, col[0] + 0.3), col[1] * 0.5, col[2] * 0.5)

                Color(col[0], col[1], col[2], alpha)
                Ellipse(pos=(sx - size_px / 2, sy - size_px / 2),
                        size=(size_px, size_px))
                Color(1, 1, 1, alpha)
                Line(circle=(sx, sy, size_px / 2), width=2)

                if p['healing']:
                    Color(*C_YELLOW)
                    Line(circle=(sx, sy, size_px / 2 + 8), width=3)

            # Гнилой: видит убийцу 3с
            if (me['char'] == ROTTEN and me['state'] != DEAD
                    and me.get('killer_hint') and killer_pos):
                sx, sy = w2s(killer_pos[0], killer_pos[1])
                Color(*C_RED)
                Line(circle=(sx, sy, PLAYER_SIZE * zoom), width=4)

            # Джойстик
            if self.joystick_active and self.joystick_center:
                cx, cy = self.joystick_center
                Color(1, 1, 1, 0.25)
                Line(circle=(cx, cy, dp(60)), width=2)
                if self.joystick_current:
                    jx, jy = self.joystick_current
                    dx, dy = jx - cx, jy - cy
                    d = math.hypot(dx, dy); md = dp(60)
                    if d > md: dx, dy = dx * md / d, dy * md / d
                    Color(1, 1, 1, 0.55)
                    Ellipse(pos=(cx + dx - dp(22), cy + dy - dp(22)),
                            size=(dp(44), dp(44)))

        # Обновление HUD
        if hasattr(self.screen, 'timer_label'):
            t = int(max(0, self.client.time_left))
            m, s = divmod(t, 60)
            self.screen.timer_label.text = f"{m:02d}:{s:02d}"
            st = me['state']
            self.screen.state_label.text = {
                'healthy': 'ЗДОРОВ', 'wounded': 'РАНЕН', 'dead': 'МЁРТВ'
            }.get(st, '')
            self.screen.state_label.color = {
                'healthy': C_GREEN, 'wounded': C_ORANGE, 'dead': C_GRAY
            }.get(st, C_WHITE)

# ============ APP ============
class KillerApp(App):
    def build(self):
        Window.bind(on_keyboard=self._on_key)
        self.server = None; self.client = None
        self.is_host = False
        self.pending_action = None
        self.pending_ip = "127.0.0.1"

        self.sm = ScreenManager()
        self.sm.add_widget(MenuScreen(self, name='menu'))
        self.sm.add_widget(CharSelectScreen(self, name='charselect'))
        self.sm.add_widget(JoinScreen(self, name='join'))
        return self.sm

    def _on_key(self, window, key, *args):
        if key == 27:  # ESC / Back
            if self.sm.current == 'menu':
                return False
            self.go_menu()
            return True
        return False

    def go_menu(self):
        self.cleanup()
        self.sm.current = 'menu'

    def go_host(self):
        self.pending_action = 'host'
        self.sm.current = 'charselect'

    def go_join(self):
        self.pending_action = 'join'
        self.sm.current = 'join'

    def select_char(self, char):
        if self.pending_action == 'host':
            self._start_host(char)
        else:
            self._start_join(self.pending_ip, char)

    def _start_host(self, char):
        self.server = GameServer(PORT)
        self.server.start()
        self._connect_and_go('127.0.0.1', char, is_host=True)

    def _start_join(self, ip, char):
        self._connect_and_go(ip, char, is_host=False)

    def _connect_and_go(self, ip, char, is_host):
        self.client = GameClient()
        if not self.client.connect(ip, char):
            err = self.client.error or "Ошибка подключения"
            self.client = None
            if self.server: self.server.stop(); self.server = None
            self.sm.current = 'menu'
            Popup(title='Ошибка', content=Label(text=err),
                  size_hint=(0.75, 0.3)).open()
            return
        self.is_host = is_host
        game_map = GameMap()
        for s in list(self.sm.screens):
            if s.name == 'game':
                self.sm.remove_widget(s)
        gs = GameScreen(self, self.client, is_host, game_map, name='game')
        self.sm.add_widget(gs)
        self.sm.current = 'game'

    def return_to_menu(self):
        self.cleanup()
        self.sm.current = 'menu'

    def cleanup(self):
        if self.client: self.client.close(); self.client = None
        if self.server: self.server.stop(); self.server = None

    def on_stop(self):
        self.cleanup()

if __name__ == '__main__':
    KillerApp().run()
