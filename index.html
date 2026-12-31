#!/usr/bin/env python3
"""STACHELINGO-Server – nur Python-Standardbibliothek + SQLite.

Start:       python3 app/server.py
Sicherung:   python3 app/server.py --sicherung
Admin-Hilfe: python3 app/server.py --admin-kuerzel
Umgebung:    STACHELINGO_DB (Datenbankdatei), STACHELINGO_BACKUP (Ordner für Sicherungen),
             STACHELINGO_HOST (Standard 127.0.0.1), STACHELINGO_PORT (Standard 8100)
"""
import json, os, re, secrets, sqlite3, sys, time, traceback, urllib.parse as U
from datetime import datetime, timezone
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from pathlib import Path

HIER = Path(__file__).resolve().parent
sys.path.insert(0, str(HIER.parent))
from app import db as DB
from app.sicherheit import pw_hash, pw_pruefen, token_hash, SPERRE, totp_geheimnis, totp_pruefen, otpauth_url

STATIC = HIER / 'static'
BACKUP = Path(os.environ.get('STACHELINGO_BACKUP', str(HIER.parent / 'backups')))
HOST = os.environ.get('STACHELINGO_HOST', '127.0.0.1')
PORT = int(os.environ.get('STACHELINGO_PORT', '8100'))
SITZUNG_TAGE = 14
MAX_BODY = 25 * 1024 * 1024
STANDARD = {
    'marke': 'STACHELINGO', 'slogan': 'YOUR COLLECTION. YOUR VALUE.',
    'frage_typ': 'WAS SUCHST DU?', 'raw': 'RAW', 'graded': 'GRADED',
    'frage_sprache': 'WELCHE SPRACHE SUCHST DU?', 'frage_anbieter': 'WELCHES GRADING SUCHST DU?',
    'frage_note': 'WELCHE NOTE SUCHST DU?', 'leer': 'Keine Karten in dieser Kategorie vorhanden.',
    'tcg': 'onepiece:One Piece:onepiece.svg|pokemon:Pokémon:pokemon.svg|magic:Magic:magic.svg|disney:Disney:disney.svg|divers:Divers:divers.svg',
    'sprachen': 'Deutsch,Englisch,Japanisch,Chinesisch', 'anbieter': 'PSA,BGS,CGC,Divers',
    'noten': '1,1.5,2,2.5,3,3.5,4,4.5,5,5.5,6,6.5,7,7.5,8,8.5,9,9.5,10',
    # --- Design (vom Admin-Bearbeitungsmodus änderbar) ---
    'farbe_hintergrund': '#000000', 'farbe_text': '#ffffff', 'farbe_akzent': '#0a84ff',
    'farbe_linie': '#2a2a2e', 'farbe_karte': '#0d0d0f',
    'schrift': '-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,sans-serif',
    'logo_groesse': '28', 'titel_groesse': '96', 'kachel_radius': '22', 'abstand': '14',
    'start_hintergrundbild': '', 'kachel_zoom': '100', 'kachel_textgroesse': '20',
    'menue': 'dashboard:startseite|wunsch:wunschliste|sammlung:sammlung|marktplatz:marktplatz',
}
DESIGN_SCHLUESSEL = ('marke','slogan','farbe_hintergrund','farbe_text','farbe_akzent','farbe_linie','farbe_karte','schrift',
    'logo_groesse','titel_groesse','kachel_radius','abstand','start_hintergrundbild','kachel_zoom','kachel_textgroesse','menue')
FARB_RE = re.compile(r'^#[0-9a-fA-F]{6}$')
ZAHL_RE = re.compile(r'^\d{1,3}(\.\d)?$')
jetzt = lambda: datetime.now(timezone.utc).strftime('%Y-%m-%dT%H:%M:%SZ')
NAME_RE = re.compile(r'^[A-Za-z0-9ÄÖÜäöüß_.-]{3,32}$')

# Sprachen der Benutzeroberfläche (nicht die Sprache der Sammelkarten)
SPRACHEN = {
    'de':'Deutsch','en':'English','fr':'Français','it':'Italiano','es':'Español','pt':'Português',
    'nl':'Nederlands','tr':'Türkçe','sq':'Shqip','sr':'Српски','hr':'Hrvatski','pl':'Polski',
    'ru':'Русский','ar':'العربية','zh':'中文','ja':'日本語',
}
# Übersetzungen. Fehlt ein Eintrag, wird Deutsch angezeigt (nie ein roher Schlüssel).
TEXTE = {
    'sprache_waehlen': {'de':'Sprache wählen','en':'Choose language','fr':'Choisir la langue','it':'Scegli la lingua','es':'Elegir idioma','pt':'Escolher idioma','nl':'Taal kiezen','tr':'Dil seçin','sq':'Zgjidh gjuhën','sr':'Izaberite jezik','hr':'Odaberite jezik','pl':'Wybierz język','ru':'Выберите язык','ar':'اختر اللغة','zh':'选择语言','ja':'言語を選択'},
    'anmelden': {'de':'Anmelden','en':'Sign in','fr':'Se connecter','it':'Accedi','es':'Iniciar sesión','pt':'Entrar','nl':'Inloggen','tr':'Giriş yap','sq':'Hyr','sr':'Prijava','hr':'Prijava','pl':'Zaloguj się','ru':'Войти','ar':'تسجيل الدخول','zh':'登录','ja':'ログイン'},
    'registrieren': {'de':'Registrieren','en':'Register','fr':"S'inscrire",'it':'Registrati','es':'Registrarse','pt':'Registar','nl':'Registreren','tr':'Kayıt ol','sq':'Regjistrohu','sr':'Registracija','hr':'Registracija','pl':'Zarejestruj się','ru':'Регистрация','ar':'إنشاء حساب','zh':'注册','ja':'登録'},
    'abmelden': {'de':'Abmelden','en':'Sign out','fr':'Se déconnecter','it':'Esci','es':'Cerrar sesión','pt':'Sair','nl':'Uitloggen','tr':'Çıkış yap','sq':'Dil','sr':'Odjava','hr':'Odjava','pl':'Wyloguj się','ru':'Выйти','ar':'تسجيل الخروج','zh':'退出','ja':'ログアウト'},
    'admin': {'de':'Admin','en':'Admin','fr':'Admin','it':'Admin','es':'Admin','pt':'Admin','nl':'Admin','tr':'Yönetici','sq':'Admin','sr':'Admin','hr':'Admin','pl':'Admin','ru':'Админ','ar':'مشرف','zh':'管理','ja':'管理'},
    'admin_anmeldung': {'de':'Admin-Anmeldung','en':'Admin sign-in','fr':'Connexion administrateur','it':'Accesso amministratore','es':'Acceso de administrador','pt':'Entrada de administrador','nl':'Admin-aanmelding','tr':'Yönetici girişi','sq':'Hyrje administratori','sr':'Prijava administratora','hr':'Prijava administratora','pl':'Logowanie administratora','ru':'Вход администратора','ar':'دخول المشرف','zh':'管理员登录','ja':'管理者ログイン'},
    'benutzername': {'de':'Benutzername','en':'Username','fr':"Nom d'utilisateur",'it':'Nome utente','es':'Nombre de usuario','pt':'Nome de utilizador','nl':'Gebruikersnaam','tr':'Kullanıcı adı','sq':'Emri i përdoruesit','sr':'Korisničko ime','hr':'Korisničko ime','pl':'Nazwa użytkownika','ru':'Имя пользователя','ar':'اسم المستخدم','zh':'用户名','ja':'ユーザー名'},
    'passwort': {'de':'Passwort','en':'Password','fr':'Mot de passe','it':'Password','es':'Contraseña','pt':'Palavra-passe','nl':'Wachtwoord','tr':'Şifre','sq':'Fjalëkalimi','sr':'Lozinka','hr':'Lozinka','pl':'Hasło','ru':'Пароль','ar':'كلمة المرور','zh':'密码','ja':'パスワード'},
    'passwort_wdh': {'de':'Passwort bestätigen','en':'Confirm password','fr':'Confirmer le mot de passe','it':'Conferma password','es':'Confirmar contraseña','pt':'Confirmar palavra-passe','nl':'Wachtwoord bevestigen','tr':'Şifreyi onayla','sq':'Konfirmo fjalëkalimin','sr':'Potvrdi lozinku','hr':'Potvrdi lozinku','pl':'Potwierdź hasło','ru':'Подтвердите пароль','ar':'تأكيد كلمة المرور','zh':'确认密码','ja':'パスワード（確認）'},
    'zwei_faktor': {'de':'2FA-Code (6 Ziffern)','en':'2FA code (6 digits)','fr':'Code 2FA (6 chiffres)','it':'Codice 2FA (6 cifre)','es':'Código 2FA (6 dígitos)','pt':'Código 2FA (6 dígitos)','nl':'2FA-code (6 cijfers)','tr':'2FA kodu (6 hane)','sq':'Kodi 2FA (6 shifra)','sr':'2FA kod (6 cifara)','hr':'2FA kod (6 znamenki)','pl':'Kod 2FA (6 cyfr)','ru':'Код 2FA (6 цифр)','ar':'رمز التحقق (6 أرقام)','zh':'两步验证码（6 位）','ja':'2段階認証コード（6桁）'},
    'konto_anlegen': {'de':'Konto anlegen','en':'Create account','fr':'Créer un compte','it':'Crea account','es':'Crear cuenta','pt':'Criar conta','nl':'Account aanmaken','tr':'Hesap oluştur','sq':'Krijo llogari','sr':'Napravi nalog','hr':'Stvori račun','pl':'Utwórz konto','ru':'Создать аккаунт','ar':'إنشاء حساب','zh':'创建账户','ja':'アカウントを作成'},
    'datenschutz_hinweis': {'de':'Bitte verwende aus Datenschutzgründen einen fiktiven Benutzernamen. Gib keine persönlichen Informationen wie deinen echten Namen oder deine Adresse an.','en':'For privacy, please use a fictitious username. Do not enter personal details such as your real name or address.','fr':'Pour des raisons de confidentialité, utilisez un pseudonyme. Ne saisissez pas de données personnelles telles que votre vrai nom ou votre adresse.','it':'Per privacy, usa uno pseudonimo. Non inserire dati personali come il tuo vero nome o indirizzo.','es':'Por privacidad, usa un nombre de usuario ficticio. No indiques datos personales como tu nombre real o tu dirección.','pt':'Por privacidade, use um nome de utilizador fictício. Não indique dados pessoais como o seu nome real ou endereço.','nl':'Gebruik uit privacyoverwegingen een fictieve gebruikersnaam. Vul geen persoonlijke gegevens in zoals je echte naam of adres.','tr':'Gizlilik için lütfen hayalî bir kullanıcı adı kullanın. Gerçek adınız veya adresiniz gibi kişisel bilgiler girmeyin.','sq':'Për arsye privatësie përdor një emër përdoruesi të trilluar. Mos jep të dhëna personale si emri ose adresa jote e vërtetë.','sr':'Radi privatnosti koristi izmišljeno korisničko ime. Ne unosi lične podatke kao što su pravo ime ili adresa.','hr':'Radi privatnosti koristi izmišljeno korisničko ime. Ne unosi osobne podatke kao što su pravo ime ili adresa.','pl':'Ze względów prywatności użyj fikcyjnej nazwy użytkownika. Nie podawaj danych osobowych, takich jak prawdziwe imię i nazwisko czy adres.','ru':'В целях конфиденциальности используйте вымышленное имя пользователя. Не указывайте личные данные, такие как настоящее имя или адрес.','ar':'لأسباب تتعلق بالخصوصية، استخدم اسم مستخدم وهميًا. لا تُدخل بيانات شخصية مثل اسمك الحقيقي أو عنوانك.','zh':'出于隐私保护，请使用虚构的用户名。请不要填写真实姓名或地址等个人信息。','ja':'プライバシー保護のため、架空のユーザー名を使用してください。本名や住所などの個人情報は入力しないでください。'},
    'speichern': {'de':'Speichern','en':'Save','fr':'Enregistrer','it':'Salva','es':'Guardar','pt':'Guardar','nl':'Opslaan','tr':'Kaydet','sq':'Ruaj','sr':'Sačuvaj','hr':'Spremi','pl':'Zapisz','ru':'Сохранить','ar':'حفظ','zh':'保存','ja':'保存'},
    'abbrechen': {'de':'Abbrechen','en':'Cancel','fr':'Annuler','it':'Annulla','es':'Cancelar','pt':'Cancelar','nl':'Annuleren','tr':'İptal','sq':'Anulo','sr':'Otkaži','hr':'Odustani','pl':'Anuluj','ru':'Отмена','ar':'إلغاء','zh':'取消','ja':'キャンセル'},
    'startseite': {'de':'Startseite','en':'Home','fr':'Accueil','it':'Home','es':'Inicio','pt':'Início','nl':'Startpagina','tr':'Ana sayfa','sq':'Kryefaqja','sr':'Početna','hr':'Početna','pl':'Strona główna','ru':'Главная','ar':'الرئيسية','zh':'首页','ja':'ホーム'},
    'wunschliste': {'de':'Wunschliste','en':'Wishlist','fr':'Liste de souhaits','it':'Lista dei desideri','es':'Lista de deseos','pt':'Lista de desejos','nl':'Verlanglijst','tr':'İstek listesi','sq':'Lista e dëshirave','sr':'Lista želja','hr':'Lista želja','pl':'Lista życzeń','ru':'Список желаний','ar':'قائمة الرغبات','zh':'愿望清单','ja':'ほしいものリスト'},
    'sammlung': {'de':'Sammlung','en':'Collection','fr':'Collection','it':'Collezione','es':'Colección','pt':'Coleção','nl':'Collectie','tr':'Koleksiyon','sq':'Koleksioni','sr':'Kolekcija','hr':'Kolekcija','pl':'Kolekcja','ru':'Коллекция','ar':'المجموعة','zh':'收藏','ja':'コレクション'},
    'marktplatz': {'de':'Marktplatz','en':'Marketplace','fr':'Marché','it':'Mercato','es':'Mercado','pt':'Mercado','nl':'Marktplaats','tr':'Pazar yeri','sq':'Tregu','sr':'Pijaca','hr':'Tržnica','pl':'Rynek','ru':'Маркетплейс','ar':'السوق','zh':'交易市场','ja':'マーケットプレイス'},
    'sammlungen': {'de':'Sammlungen','en':'Collections','fr':'Collections','it':'Collezioni','es':'Colecciones','pt':'Coleções','nl':'Collecties','tr':'Koleksiyonlar','sq':'Koleksionet','sr':'Kolekcije','hr':'Kolekcije','pl':'Kolekcje','ru':'Коллекции','ar':'المجموعات','zh':'收藏','ja':'コレクション'},
}



class Fehler(Exception):
    def __init__(self, status, text):
        self.status, self.text = status, text


def eint(con, key):
    z = con.execute('SELECT wert FROM einstellungen WHERE schluessel=?', (key,)).fetchone()
    return z['wert'] if z else STANDARD.get(key, '')


def alle_eint(con):
    w = dict(STANDARD)
    for z in con.execute('SELECT schluessel, wert FROM einstellungen'):
        w[z['schluessel']] = z['wert']
    return w


def setze_eint(con, key, wert, wer):
    alt = eint(con, key)
    zustand = json.dumps(alle_eint(con), ensure_ascii=False)
    con.execute('INSERT OR REPLACE INTO einstellungen VALUES(?,?)', (key, wert))
    con.execute('INSERT INTO einstellung_verlauf(schluessel, wert, zustand, zeit, wer) VALUES(?,?,?,?,?)', (key, alt, zustand, jetzt(), wer))


def design_css(e):
    """Baut das Seiten-CSS aus den gespeicherten Designwerten (keine festen Werte im HTML)."""
    return ("<style>:root{--bg:%s;--text:%s;--accent:%s;--line:%s;--card:%s;--font:%s;--logo:%spx;--title:%s;--radius:%spx;--gap:%spx;--zoom:%s;--ktext:%spx}</style>"
            "<script>window.__design=%s;</script>" % (
        e['farbe_hintergrund'], e['farbe_text'], e['farbe_akzent'], e['farbe_linie'], e['farbe_karte'],
        e['schrift'], e['logo_groesse'], e['titel_groesse'], e['kachel_radius'], e['abstand'], e['kachel_zoom'], e['kachel_textgroesse'], json.dumps(e)))


def design_werte(con):
    return {k: eint(con, k) for k in DESIGN_SCHLUESSEL}


def design_version(con, daten, wer, beschreibung):
    con.execute('INSERT INTO design_version(zeit, wer, daten, beschreibung) VALUES(?,?,?,?)',
                (jetzt(), wer, json.dumps(daten, ensure_ascii=False), beschreibung))


def protokoll(con, wer, was, details=''):
    con.execute('INSERT INTO protokoll(zeit, wer, was, details) VALUES(?,?,?,?)', (jetzt(), wer, was, details[:500]))


def sicherung(con, beschreibung='manuell', wer='system'):
    """Konsistente Sicherung an einem Ort AUSSERHALB der Live-Datenbank."""
    BACKUP.mkdir(parents=True, exist_ok=True)
    name = f'stachellingo-{datetime.now(timezone.utc).strftime("%Y%m%d-%H%M%S-%f")}.sqlite'
    ziel = sqlite3.connect(BACKUP / name)
    con.backup(ziel)
    ziel.close()
    groesse = (BACKUP / name).stat().st_size
    con.execute('INSERT INTO backups(zeit, datei, groesse, beschreibung, nutzer) VALUES(?,?,?,?,?)', (jetzt(), name, groesse, beschreibung, wer))
    con.commit()
    return name, groesse


def backups_pruefen(con):
    out = []
    for z in con.execute('SELECT * FROM backups ORDER BY id DESC'):
        pfad = BACKUP / z['datei']
        e = {'id': z['id'], 'zeit': z['zeit'], 'datei': z['datei'], 'ok': False}
        try:
            c = sqlite3.connect(f'file:{pfad}?mode=ro', uri=True)
            e['ok'] = c.execute('PRAGMA integrity_check').fetchone()[0] == 'ok'
            e['karten'] = c.execute('SELECT COUNT(*) FROM karten').fetchone()[0]
            c.close()
        except Exception as ex:
            e['hinweis'] = str(ex)
        out.append(e)
    return out


def alte_backups_entfernen(con, behalten=30):
    for z in con.execute('SELECT id, datei FROM backups ORDER BY id DESC LIMIT -1 OFFSET ?', (behalten,)):
        try:
            (BACKUP / z['datei']).unlink()
        except FileNotFoundError:
            pass
        con.execute('DELETE FROM backups WHERE id=?', (z['id'],))
    con.commit()


class App(BaseHTTPRequestHandler):
    server_version, sys_version = 'Stachellingo', ''

    def log_message(self, *a):
        pass

    def senden(self, inhalt, status=200, typ='text/html; charset=utf-8', kopf=()):
        daten = inhalt if isinstance(inhalt, bytes) else inhalt.encode()
        self.send_response(status)
        for k, v in [('Content-Type', typ), ('Content-Length', str(len(daten))), ('Cache-Control', 'no-store'),
                     ('X-Content-Type-Options', 'nosniff'), ('X-Frame-Options', 'DENY'), ('Referrer-Policy', 'same-origin'),
                     ('Content-Security-Policy', "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data: blob:; connect-src 'self'; form-action 'self'; frame-ancestors 'none'"), *kopf]:
            self.send_header(k, v)
        self.end_headers()
        self.wfile.write(daten)

    def json(self, daten, status=200):
        self.senden(json.dumps(daten, ensure_ascii=False), status, 'application/json; charset=utf-8')

    def weiter(self, ziel, kopf=()):
        self.senden(b'', 303, kopf=[('Location', ziel), *kopf])

    def html(self, titel, inhalt):
        code = self.sprachcode()
        con = getattr(self, '_con', None)
        css = ''
        if con is not None:
            css = design_css(alle_eint(con))
        self.senden(f'<!doctype html><html lang="{code}" dir="{"rtl" if code == "ar" else "ltr"}"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>{titel} · STACHELINGO</title><link rel="stylesheet" href="/static/style.css">{css}</head><body><div id="design-vorschau"></div>{inhalt}<script src="/static/editor.js"></script></body></html>')

    def sprachcode(self):
        c = self.cookie('st_sprache')
        return c if c in SPRACHEN else 'de'

    def sprachwahl(self):
        """Sprachwähler oben rechts – auf jeder Seite. Speicherung im Cookie (1 Jahr)."""
        opt = ''.join(f'<option value="{k}"{" selected" if k == self.sprachcode() else ""}>{n}</option>' for k, n in SPRACHEN.items())
        return f'<form class="lang" method="post" action="/sprache"><select name="sprache" onchange="this.form.submit()" aria-label="{self.t("sprache_waehlen")}">{opt}</select><noscript><button>OK</button></noscript></form>'

    def t(self, schluessel):
        """Übersetzung für die aktuelle Sprache, Rückfall Deutsch."""
        zeile = TEXTE.get(schluessel, {})
        return zeile.get(self.sprachcode()) or zeile.get('de') or schluessel

    def cookie(self, name):
        m = re.search(rf'(?:^|;\s*){name}=([\w.-]+)', self.headers.get('Cookie', ''))
        return m.group(1) if m else ''

    def sitzung(self, con):
        t = self.cookie('st_sitzung')
        if not t:
            return None
        z = con.execute('SELECT s.*, b.name, b.rolle, b.gesperrt, b.geloescht FROM sitzungen s JOIN benutzer b ON b.id=s.nutzer WHERE s.token_hash=? AND s.ablauf>?', (token_hash(t), int(time.time()))).fetchone()
        if not z or z['gesperrt'] or z['geloescht']:
            return None
        return z

    def anmelden(self, con, nutzer, rolle):
        t = secrets.token_urlsafe(32)
        ablauf = int(time.time()) + SITZUNG_TAGE * 86400
        con.execute('DELETE FROM sitzungen WHERE ablauf<?', (int(time.time()),))
        con.execute('INSERT INTO sitzungen VALUES(?,?,?,?)', (token_hash(t), nutzer, ablauf, secrets.token_urlsafe(20)))
        con.commit()
        sicher = '; Secure' if self.headers.get('X-Forwarded-Proto') == 'https' else ''
        self.weiter('/admin' if rolle == 'admin' else '/', [('Set-Cookie', f'st_sitzung={t}; Path=/; HttpOnly; SameSite=Lax; Max-Age={SITZUNG_TAGE * 86400}{sicher}')])

    def do_GET(self):
        pfad = U.urlsplit(self.path).path
        if pfad.startswith('/static/'):
            datei = (STATIC / pfad[len('/static/'):]).resolve()
            if STATIC.resolve() in datei.parents and datei.is_file():
                typ = {'.css': 'text/css', '.js': 'text/javascript', '.svg': 'image/svg+xml', '.png': 'image/png', '.jpg': 'image/jpeg', '.webp': 'image/webp'}.get(datei.suffix, 'application/octet-stream')
                return self.senden(datei.read_bytes(), typ=typ + ('; charset=utf-8' if typ.startswith('text') else ''))
            return self.senden('Nicht gefunden', 404)
        con = DB.verbinden()
        self._con = con
        try:
            s = self.sitzung(con)
            if pfad == '/': return self.start(con, s)
            if pfad == '/sprache': return self.weiter('/')
            if pfad == '/registrieren': return self.html('Registrieren', self.registrieren_form())
            if pfad == '/anmelden': return self.html('Anmelden', self.anmelden_form())
            if pfad == '/abmelden':
                con.execute('DELETE FROM sitzungen WHERE token_hash=?', (token_hash(self.cookie('st_sitzung')),)); con.commit()
                return self.weiter('/')
            if pfad == '/sammlung': return self.sammlung(con, s, U.parse_qs(U.urlsplit(self.path).query))
            if pfad == '/dashboard': return self.dashboard(con, s)
            if pfad == '/wunsch': return self.wunsch(con, s)
            if pfad == '/marktplatz': return self.marktplatz(con, s)
            if pfad.startswith('/u/'): return self.oeffentlich(con, s, U.unquote(pfad[3:]))
            if pfad == '/bild': return self.bild(con, s, U.parse_qs(U.urlsplit(self.path).query))
            if pfad == '/admin/design': return self.design_get(con, s)
            if pfad.startswith('/admin'): return self.admin_get(con, s)
            return self.senden('Nicht gefunden', 404)
        except Fehler as e:
            return self.senden(e.text, e.status)
        finally:
            con.close()

    def lesen(self):
        try:
            n = int(self.headers.get('Content-Length', '0'))
        except ValueError:
            n = -1
        if n < 0 or n > MAX_BODY:
            raise Fehler(413, 'Zu groß')
        roh = self.rfile.read(n)
        typ = self.headers.get('Content-Type', '')
        if typ.startswith('application/json'):
            try:
                return json.loads(roh or b'{}')
            except Exception:
                raise Fehler(400, 'Ungültige Daten')
        if typ.startswith('multipart/form-data'):
            return self.multipart(roh, typ)
        return {k: v[0] for k, v in U.parse_qs(roh.decode('utf-8', 'replace'), keep_blank_values=True).items()}

    def multipart(self, roh, typ):
        m = re.search(r'boundary=([^;]+)', typ)
        if not m:
            raise Fehler(400, 'Ungültige Daten')
        felder = {}
        for teil in roh.split(b'--' + m.group(1).strip('"').encode())[1:]:
            if teil.startswith(b'--'):
                break
            kopf, trenner, inhalt = teil.partition(b'\r\n\r\n')
            if not trenner:
                continue
            if inhalt.endswith(b'\r\n'):
                inhalt = inhalt[:-2]
            km = re.search(rb'name="([^"]+)"', kopf)
            if not km:
                continue
            name = km.group(1).decode()
            if re.search(rb'filename="', kopf):
                ct = re.search(rb'Content-Type:\s*([^\r\n]+)', kopf)
                felder[name] = {'daten': inhalt, 'typ': ct.group(1).decode().strip() if ct else 'application/octet-stream'}
            else:
                felder[name] = inhalt.decode('utf-8', 'replace')
        return felder

    def do_POST(self):
        pfad = U.urlsplit(self.path).path
        con = DB.verbinden()
        try:
            s = self.sitzung(con)
            try:
                f = self.lesen()
            except Fehler as e:
                return self.senden(e.text, e.status)
            if not isinstance(f, dict):
                raise Fehler(400, 'Ungültige Daten')
            if pfad == '/sprache':
                w = str(f.get('sprache', 'de'))
                if w not in SPRACHEN: w = 'de'
                return self.weiter('/' , [('Set-Cookie', f'st_sprache={w}; Path=/; Max-Age=31536000; SameSite=Lax')])
            if pfad == '/registrieren': return self.registrieren(con, f)
            if pfad == '/anmelden': return self.anmelden_post(con, f)
            if pfad == '/admin/anmelden': return self.admin_anmelden(con, f)
            if not s: return self.json({'fehler': 'Bitte anmelden.'}, 401)
            if self.headers.get('Sec-Fetch-Site', 'same-origin') not in ('same-origin', 'none'): return self.senden('Nicht erlaubt', 403)
            if pfad == '/karte': return self.karte_post(con, s, f)
            if pfad.startswith('/karte/') and pfad.endswith('/loeschen'): return self.karte_loeschen(con, s, pfad.split('/')[2])
            if pfad.startswith('/karte/'): return self.karte_post(con, s, f, pfad.split('/')[2])
            if pfad == '/wunsch': return self.wunsch_post(con, s, f)
            if pfad.startswith('/admin/'):
                if s['rolle'] != 'admin': return self.senden('Kein Zugriff', 403)
                return self.admin_post(con, s, pfad, f)
            return self.senden('Nicht gefunden', 404)
        except Fehler as e:
            return self.senden(e.text, e.status)
        except Exception:
            traceback.print_exc()
            return self.senden('Interner Fehler', 500)
        finally:
            con.close()

    # ---------- Darstellung ----------
    def kopf(self, con, s):
        e = alle_eint(con)
        if s:
            t = self.t
            sym = (f'<a class="sym" href="/dashboard">{t("startseite")}</a><a class="sym" href="/wunsch">{t("wunschliste")}</a>'
                   f'<a class="sym" href="/sammlung">{t("sammlung")}</a><a class="sym" href="/marktplatz">{t("marktplatz")}</a>'
                   + (f'<a class="sym" href="/admin">{t("admin")}</a><button type="button" class="stift" id="stift" aria-label="Bearbeitungsmodus" title="Bearbeitungsmodus">✎</button>' if s['rolle'] == 'admin' else '') + f'<a class="sym" href="/abmelden">{t("abmelden")}</a>')
        else:
            sym = f'<a class="sym" href="/anmelden">{self.t("anmelden")}</a><a class="sym" href="/registrieren">{self.t("registrieren")}</a>'
        return f'<header><a class="marke" href="/">{e["marke"]}</a>{sym}{self.sprachwahl()}</header>'

    def start(self, con, s):
        e = alle_eint(con)
        kacheln = ''.join(f'<a class="kachel" href="/sammlung?tcg={U.quote(t[0])}"><img src="/static/img/{U.quote(t[2])}" alt=""><b>{t[1]}</b></a>'
                          for t in (x.split(':') for x in e['tcg'].split('|')) if len(t) == 3)
        self.html('Start', self.kopf(con, s) + f'<main><section class="hero"><h1>{e["marke"]}</h1><p class="slogan">{e["slogan"]}</p></section><section class="kacheln">{kacheln}</section></main>')

    def registrieren_form(self):
        t = self.t
        return (f'<main class="box"><h1>{t("registrieren")}</h1><p class="hinweis">{t("datenschutz_hinweis")}</p>'
                f'<form method="post" action="/registrieren"><label>{t("benutzername")}<input name="name" required minlength="3" maxlength="32" autocomplete="username"></label>'
                f'<label>{t("passwort")}<input type="password" name="passwort" required minlength="10" autocomplete="new-password"></label>'
                f'<label>{t("passwort_wdh")}<input type="password" name="passwort2" required minlength="10" autocomplete="new-password"></label><button>{t("konto_anlegen")}</button></form></main>')

    def anmelden_form(self):
        t = self.t
        return (f'<main class="box"><h1>{t("anmelden")}</h1><form method="post" action="/anmelden"><label>{t("benutzername")}<input name="name" required autocomplete="username"></label>'
                f'<label>{t("passwort")}<input type="password" name="passwort" required autocomplete="current-password"></label><button>{t("anmelden")}</button></form>'
                f'<p class="hinweis"><a href="/registrieren">{t("registrieren")}</a></p></main>')

    def sammlung(self, con, s, q):
        if not s: return self.weiter('/anmelden')
        e = alle_eint(con)
        tcg = q.get('tcg', [''])[0]; typ = q.get('typ', [''])[0]; sprache = q.get('sprache', [''])[0]
        liste = con.execute('SELECT * FROM karten WHERE nutzer=? AND tcg=? ORDER BY erstellt DESC', (s['nutzer'], tcg)).fetchall()
        if typ: liste = [k for k in liste if k['typ'] == typ and (not sprache or k['sprache'] == sprache)]
        kacheln = ''.join(f'<article class="karte"><img src="/bild?k=v-{k["id"]}" alt=""><b>{k["name"]}</b><span>{k["sprache"]} · {k["typ"]} {k["anbieter"]} {k["note"]}</span></article>' if k['foto_v'] else f'<article class="karte"><b>{k["name"]}</b><span>{k["sprache"]} · {k["typ"]} {k["anbieter"]} {k["note"]}</span></article>' for k in liste)
        self.html('Sammlung', self.kopf(con, s) + f'<main><h1>{e["frage_typ"]}</h1><p class="wahl">{e["raw"]} · {e["graded"]}</p><section class="galerie">{kacheln or e["leer"]}</section></main>')

    def dashboard(self, con, s):
        if not s: return self.weiter('/anmelden')
        k = con.execute('SELECT * FROM karten WHERE nutzer=?', (s['nutzer'],)).fetchall()
        bew = [x for x in k if x['markt'] is not None]
        wert = sum(x['markt'] for x in bew); ein = sum(x['einkauf'] or 0 for x in bew); unbew = len(k) - len(bew)
        self.html('Dashboard', self.kopf(con, s) + f'<main><h1>Dashboard</h1><div class="werte"><div>Karten<b>{len(k)}</b></div><div>Sammlungswert<b>{wert/100:.2f} €</b></div><div>Einkauf (bewertet)<b>{ein/100:.2f} €</b></div><div>Gewinn/Verlust<b>{(wert-ein)/100:+.2f} €</b></div><div>Unbewertet<b>{unbew}</b></div></div>' + ('<p class="hinweis">Wert unvollständig: '+str(unbew)+' Karte(n) ohne Marktpreis.</p>' if unbew else '') + '</main>')

    def wunsch(self, con, s):
        if not s: return self.weiter('/anmelden')
        w = con.execute('SELECT * FROM wunsch WHERE nutzer=? ORDER BY erstellt DESC', (s['nutzer'],)).fetchall()
        z = ''.join(f'<li><b>{x["name"]}</b> {x["set_name"]} {x["nummer"]} · {x["sprache"]} · {x["typ"]} {x["anbieter"]} {x["note"]} · Wunschpreis {(x["preis"] or 0)/100:.2f} €</li>' for x in w)
        self.html('Wunschliste', self.kopf(con, s) + f'<main><h1>Wunschliste</h1><ul>{z or "<li>Noch keine Wünsche.</li>"}</ul></main>')

    def marktplatz(self, con, s):
        k = con.execute("SELECT k.name, k.verkauf, k.angebot, b.name AS besitzer FROM karten k JOIN benutzer b ON b.id=k.nutzer WHERE k.angebot IN ('verkauf','tausch') AND k.oeffentlich=1").fetchall()
        z = ''.join(f'<li><b>{x["name"]}</b> von {x["besitzer"]} · {x["angebot"]} · {(x["verkauf"] or 0)/100:.2f} €</li>' for x in k)
        self.html('Marktplatz', self.kopf(con, s) + f'<main><h1>Marktplatz</h1><p class="hinweis">Nur ausdrücklich freigegebene Karten.</p><ul>{z or "<li>Keine Angebote.</li>"}</ul></main>')

    def oeffentlich(self, con, s, name):
        b = con.execute('SELECT * FROM benutzer WHERE name=? AND geloescht=0', (name,)).fetchone()
        if not b or not b['sammlung_oeffentlich']: return self.senden('Nicht gefunden', 404)
        k = con.execute('SELECT name, sprache, typ, anbieter, note, verkauf, angebot FROM karten WHERE nutzer=? AND oeffentlich=1 ORDER BY erstellt DESC', (b['id'],)).fetchall()
        z = ''.join(f'<li><b>{x["name"]}</b> · {x["sprache"]} · {x["typ"]} {x["anbieter"]} {x["note"]} · {x["angebot"] or ""} {(x["verkauf"] or 0)/100:.2f} €</li>' for x in k)
        self.html(b['name'], self.kopf(con, s) + f'<main><h1>{b["name"]}</h1><ul>{z or "<li>Keine freigegebenen Karten.</li>"}</ul></main>')

    def bild(self, con, s, q):
        schluessel = q.get('k', [''])[0]
        m = re.fullmatch(r'(v|r)-([A-Za-z0-9]+)', schluessel)
        if not m: raise Fehler(404, 'Nicht gefunden')
        k = con.execute('SELECT nutzer, oeffentlich FROM karten WHERE id=?', (m.group(2),)).fetchone()
        if not k: raise Fehler(404, 'Nicht gefunden')
        if not (s and s['nutzer'] == k['nutzer']): raise Fehler(403, 'Kein Zugriff')
        b = con.execute('SELECT daten, typ FROM bilder WHERE schluessel=?', (schluessel,)).fetchone()
        if not b: raise Fehler(404, 'Nicht gefunden')
        return self.senden(b['daten'], typ=b['typ'])

    def admin_get(self, con, s):
        if not s: return self.html('Admin', '<main class="box"><h1>Admin-Zugang</h1><form method="post" action="/admin/anmelden"><label>Name<input name="name" required></label><label>Passwort<input type="password" name="passwort" required></label><label>2FA-Code<input name="code" inputmode="numeric" required></label><button>Anmelden</button></form></main>')
        if s['rolle'] != 'admin': return self.senden('Kein Zugriff', 403)
        e = alle_eint(con); b = backups_pruefen(con); ver = con.execute('SELECT * FROM einstellung_verlauf ORDER BY id DESC LIMIT 25').fetchall()
        self.html('Admin', self.kopf(con, s) + f'<main><h1>Admin</h1><p><a class="knopf" href="/admin/design">✎ Bearbeitungsmodus / Design</a></p><h2>Website</h2><form method="post" action="/admin/einstellung" class="box"><label>Marke<input name="marke" value="{e["marke"]}"></label><label>Slogan<input name="slogan" value="{e["slogan"]}"></label><button>Speichern</button></form><h2>Versionen</h2><ul>' + ''.join(f'<li>{x["zeit"]} {x["schluessel"]} durch {x["wer"]}</li>' for x in ver) + '</ul><h2>Backups</h2><ul>' + ''.join(f'<li>{x["datei"]} {"ok" if x["ok"] else "FEHLER"}</li>' for x in b) + '</ul></main>')

    # ---------- Admin-Bearbeitungsmodus: Design ----------
    def darf_editor(self, s):
        return bool(s and s['rolle'] == 'admin' and not s['gesperrt'])

    def design_get(self, con, s):
        """Liefert Designwerte und Versionen als JSON (nur Admin)."""
        if not self.darf_editor(s): return self.json({'fehler': 'Kein Zugriff'}, 403)
        ver = [{'id': x['id'], 'zeit': x['zeit'], 'wer': x['wer'], 'beschreibung': x['beschreibung']}
               for x in con.execute('SELECT * FROM design_version ORDER BY id DESC LIMIT 40')]
        return self.json({'werte': design_werte(con), 'versionen': ver})

    def design_post(self, con, s, f):
        """Speichert geänderte Designwerte. Unbekannte Schlüssel oder ungültige Werte werden abgelehnt.
        Vorschau: mit 'vorschau'=1 wird nichts gespeichert, nur zurückgegeben."""
        if not self.darf_editor(s): return self.json({'fehler': 'Kein Zugriff'}, 403)
        werte = design_werte(con)
        neu = dict(werte)
        for k, v in f.items():
            if k not in DESIGN_SCHLUESSEL: continue
            v = str(v)
            if k.startswith('farbe_') and not FARB_RE.match(v): return self.json({'fehler': 'Ungültige Farbe: ' + k}, 400)
            if k in ('logo_groesse','titel_groesse','kachel_radius','abstand','kachel_zoom','kachel_textgroesse') and not ZAHL_RE.match(v):
                return self.json({'fehler': 'Ungültige Zahl: ' + k}, 400)
            if k == 'schrift' and len(v) > 200: return self.json({'fehler': 'Schriftangabe zu lang'}, 400)
            if k in ('marke','slogan') and len(v) > 200: return self.json({'fehler': 'Text zu lang'}, 400)
            neu[k] = v
        geaendert = {k: v for k, v in neu.items() if werte[k] != v}
        if f.get('vorschau'): return self.json({'ok': True, 'vorschau': True, 'werte': neu, 'geaendert': list(geaendert)})
        if not geaendert: return self.json({'ok': True, 'unveraendert': True, 'werte': neu})
        design_version(con, werte, s['name'], 'vor Änderung: ' + ', '.join(geaendert)[:200])
        for k, v in geaendert.items(): setze_eint(con, k, v, s['name'])
        protokoll(con, s['name'], 'Design geändert', ', '.join(geaendert)); con.commit()
        return self.json({'ok': True, 'werte': neu, 'geaendert': list(geaendert), 'css': design_css(neu)})

    def version_wiederherstellen(self, con, s, f):
        if not self.darf_editor(s): return self.json({'fehler': 'Kein Zugriff'}, 403)
        z = con.execute('SELECT * FROM design_version WHERE id=?', (str(f.get('id', '')),)).fetchone()
        if not z: return self.json({'fehler': 'Version nicht gefunden'}, 404)
        daten = json.loads(z['daten'])
        aktuell = design_werte(con)
        design_version(con, aktuell, s['name'], 'vor Wiederherstellung von Version %s' % z['id'])
        for k in DESIGN_SCHLUESSEL:
            if k in daten: setze_eint(con, k, str(daten[k]), s['name'])
        protokoll(con, s['name'], 'Design-Version wiederhergestellt', 'Version %s' % z['id']); con.commit()
        return self.json({'ok': True, 'werte': design_werte(con)})

    # ---------- Schreiben ----------
    def registrieren(self, con, f):
        name = str(f.get('name', '')).strip(); pw = str(f.get('passwort', '')); pw2 = str(f.get('passwort2', ''))
        if not NAME_RE.match(name): return self.json({'fehler': 'Benutzername: 3–32 Zeichen, nur Buchstaben, Ziffern, _ . -'}, 400)
        if len(pw) < 10 or pw != pw2: return self.json({'fehler': 'Passwort mindestens 10 Zeichen und in beiden Feldern gleich.'}, 400)
        try:
            con.execute('INSERT INTO benutzer(name, pw_hash, rolle, erstellt) VALUES(?,?,?,?)', (name, pw_hash(pw), 'nutzer', jetzt()))
        except sqlite3.IntegrityError:
            return self.json({'fehler': 'Benutzername ist schon vergeben.'}, 409)
        protokoll(con, name, 'Registrierung'); con.commit()
        return self.json({'ok': True})

    def anmelden_post(self, con, f):
        name = str(f.get('name', '')).strip(); pw = str(f.get('passwort', ''))
        if SPERRE.aktiv(name): return self.json({'fehler': 'Zu viele Versuche. Bitte eine Minute warten.'}, 429)
        z = con.execute('SELECT * FROM benutzer WHERE name=?', (name,)).fetchone()
        ok = bool(z) and not z['gesperrt'] and not z['geloescht'] and pw_pruefen(pw, z['pw_hash'])
        SPERRE.melden(name, ok)
        if not ok: return self.json({'fehler': 'Benutzername oder Passwort stimmt nicht.'}, 401)
        protokoll(con, name, 'Anmeldung'); con.commit()
        return self.anmelden(con, z['id'], z['rolle'])

    def admin_anmelden(self, con, f):
        name = str(f.get('name', '')).strip(); pw = str(f.get('passwort', '')); code = str(f.get('code', '')).strip()
        if SPERRE.aktiv('admin:' + name): return self.json({'fehler': 'Zu viele Versuche.'}, 429)
        z = con.execute("SELECT * FROM benutzer WHERE name=? AND rolle='admin' AND geloescht=0", (name,)).fetchone()
        ok = bool(z) and not z['gesperrt'] and pw_pruefen(pw, z['pw_hash']) and totp_pruefen(eint(con, 'admin_totp'), code)
        SPERRE.melden('admin:' + name, ok)
        if not ok: return self.json({'fehler': 'Zugang verweigert.'}, 401)
        protokoll(con, name, 'Admin-Anmeldung'); con.commit()
        return self.anmelden(con, z['id'], 'admin')

    def karte_post(self, con, s, f, kid=None):
        g = lambda k: str(f.get(k, '') or '')
        cent = lambda k: int(g(k)) if g(k).lstrip('-').isdigit() else None
        if not g('name') or not g('tcg'): return self.json({'fehler': 'Name und TCG sind Pflicht.'}, 400)
        if kid is None: kid = secrets.token_hex(6)
        elif not con.execute('SELECT 1 FROM karten WHERE id=? AND nutzer=?', (kid, s['nutzer'])).fetchone():
            return self.senden('Kein Zugriff', 403)
        con.execute('INSERT OR REPLACE INTO karten(id, nutzer, tcg, name, nummer, set_name, sprache, seltenheit, typ, anbieter, note, zustand, einkauf, markt, verkauf, notizen, favorit, oeffentlich, angebot, erstellt, geaendert) VALUES(?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?)',
                    (kid, s['nutzer'], g('tcg'), g('name'), g('nummer'), g('set_name'), g('sprache'), g('seltenheit'), g('typ') or 'RAW', g('anbieter'), g('note'), g('zustand'), cent('einkauf'), cent('markt'), cent('verkauf'), g('notizen'), 1 if g('favorit') else 0, 1 if g('oeffentlich') else 0, g('angebot'), jetzt(), jetzt()))
        for seite in ('v', 'r'):
            b = f.get('bild_' + seite)
            if isinstance(b, dict) and b.get('typ', '').startswith('image/') and len(b['daten']) <= 8_000_000:
                con.execute('INSERT OR REPLACE INTO bilder VALUES(?,?,?,?)', (f'{seite}-{kid}', b['daten'], b['typ'], jetzt()))
                con.execute(f'UPDATE karten SET foto_{seite}=1 WHERE id=?', (kid,))
        protokoll(con, s['name'], 'Karte gespeichert', kid); con.commit()
        return self.json({'ok': True, 'id': kid})

    def karte_loeschen(self, con, s, kid):
        z = con.execute('SELECT id FROM karten WHERE id=? AND nutzer=?', (kid, s['nutzer'])).fetchone()
        if not z: return self.senden('Kein Zugriff', 403)
        con.execute('DELETE FROM karten WHERE id=?', (kid,)); con.execute('DELETE FROM bilder WHERE schluessel IN (?,?)', ('v-' + kid, 'r-' + kid))
        protokoll(con, s['name'], 'Karte gelöscht', kid); con.commit()
        return self.json({'ok': True})

    def wunsch_post(self, con, s, f):
        if not f.get('name'): return self.json({'fehler': 'Name fehlt.'}, 400)
        con.execute('INSERT OR REPLACE INTO wunsch(id, nutzer, tcg, name, nummer, set_name, sprache, typ, anbieter, note, preis, notizen, erstellt) VALUES(?,?,?,?,?,?,?,?,?,?,?,?,?)',
                    (str(f.get('id') or secrets.token_hex(5)), s['nutzer'], str(f.get('tcg', 'divers')), str(f['name']), str(f.get('nummer', '')), str(f.get('set_name', '')), str(f.get('sprache', '')), str(f.get('typ', 'RAW')), str(f.get('anbieter', '')), str(f.get('note', '')), int(f.get('preis') or 0), str(f.get('notizen', '')), jetzt()))
        con.commit(); return self.json({'ok': True})

    def admin_post(self, con, s, pfad, f):
        if pfad == '/admin/einstellung':
            for k in ('marke', 'slogan'):
                if k in f: setze_eint(con, k, str(f[k]), s['name'])
            protokoll(con, s['name'], 'Einstellungen geändert'); con.commit()
            return self.weiter('/admin')
        if pfad == '/admin/design': return self.design_post(con, s, f)
        if pfad == '/admin/version/wiederherstellen': return self.version_wiederherstellen(con, s, f)
        if pfad == '/admin/backup':
            name, g = sicherung(con, 'manuell', s['name']); alte_backups_entfernen(con)
            return self.json({'ok': True, 'datei': name, 'groesse': g})
        return self.senden('Nicht gefunden', 404)


def main():
    DB.migrieren()
    BACKUP.mkdir(parents=True, exist_ok=True)
    if '--sicherung' in sys.argv:
        con = DB.verbinden(); name, g = sicherung(con, 'Kommandozeile'); alte_backups_entfernen(con); con.close()
        print('Sicherung:', name, g, 'Bytes'); return
    if '--admin-kuerzel' in sys.argv:
        g = totp_geheimnis()
        print('2FA-Geheimnis:', g); print('otpauth-URL:', otpauth_url('admin', g, 'localhost'))
        print('In der Datenbank speichern: INSERT OR REPLACE INTO einstellungen VALUES(\"admin_totp\", \"' + g + '\");')
        return
    server = ThreadingHTTPServer((HOST, PORT), App)
    print(f'STACHELINGO läuft auf http://{HOST}:{PORT}')
    try:
        server.serve_forever()
    except KeyboardInterrupt:
        print('Beendet.')


if __name__ == '__main__':
    main()
