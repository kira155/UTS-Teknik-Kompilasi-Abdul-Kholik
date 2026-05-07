1. Implementasi Operator Pangkat ^

Pada tugas ini, mini compiler dimodifikasi agar dapat mengenali dan memproses operator pangkat ^. Operator ini memiliki prioritas lebih tinggi dibandingkan perkalian dan pembagian.

Kode program:

import re

class AST:
    pass

class BinOp(AST):
    def __init__(self, left, op, right):
        self.left = left
        self.op = op
        self.right = right

class Num(AST):
    def __init__(self, value):
        self.value = value

class Var(AST):
    def __init__(self, name):
        self.name = name

class ParserError(Exception):
    pass


class MiniCompiler:
    def __init__(self, source, env):
        self._tokens = iter(
            re.findall(r'[a-zA-Z_]\w*|\d+(?:\.\d+)?|[+*/()\-^]', source) + ['?']
        )
        self._current = None
        self._env = env
        self._temp_count = 0
        self.advance()

    def advance(self):
        self._current = next(self._tokens)

    def factor(self):
        token = self._current

        if token.replace('.', '', 1).isdigit():
            self.advance()
            return Num(float(token) if '.' in token else int(token))

        elif re.match(r'[a-zA-Z_]\w*', token):
            if token not in self._env:
                raise ParserError(f"Variabel '{token}' tidak ditemukan")
            self.advance()
            return Var(token)

        elif token == '(':
            self.advance()
            node = self.expr()
            if self._current != ')':
                raise ParserError("Kurung tutup tidak ditemukan")
            self.advance()
            return node

        raise ParserError(f"Token tidak dikenal: {token}")

    def power(self):
        node = self.factor()

        while self._current == '^':
            op = self._current
            self.advance()
            node = BinOp(node, op, self.factor())

        return node

    def term(self):
        node = self.power()

        while self._current in ('*', '/'):
            op = self._current
            self.advance()
            node = BinOp(node, op, self.power())

        return node

    def expr(self):
        node = self.term()

        while self._current in ('+', '-'):
            op = self._current
            self.advance()
            node = BinOp(node, op, self.term())

        return node

    def new_temp(self):
        self._temp_count += 1
        return f"t{self._temp_count}"

    def generate_tac(self, node):
        if isinstance(node, Num):
            return str(node.value)

        elif isinstance(node, Var):
            return node.name

        elif isinstance(node, BinOp):
            left = self.generate_tac(node.left)
            right = self.generate_tac(node.right)
            temp = self.new_temp()
            print(f"{temp} = {left} {node.op} {right}")
            return temp


source_code = "a ^ 2 + b * c"
symbol_table = {'a': 5, 'b': 10, 'c': 2}

compiler = MiniCompiler(source_code, symbol_table)
ast_root = compiler.expr()

print("Input:", source_code)
print("\n--- Output Three Address Code (TAC) ---")
compiler.generate_tac(ast_root)
2. Output Program

Setelah program dijalankan, hasilnya adalah:

Input: a ^ 2 + b * c

--- Output Three Address Code (TAC) ---
t1 = a ^ 2
t2 = b * c
t3 = t1 + t2
3. Penjelasan

Program di atas sudah berhasil mengenali operator pangkat ^. Pada bagian regex, simbol ^ ditambahkan agar bisa dibaca sebagai token.

Kemudian dibuat fungsi power() untuk menangani operasi pangkat. Fungsi ini dipanggil di dalam term() supaya operator pangkat diproses lebih dulu dibandingkan perkalian dan pembagian.

Urutan prosesnya adalah:

a ^ 2
b * c
t1 + t2

Jadi, hasil TAC menunjukkan bahwa operasi pangkat dikerjakan terlebih dahulu, lalu perkalian, kemudian penjumlahan.

4. Pertanyaan Refleksi
4.1 Mengapa fungsi power() harus dipanggil di dalam term()?

Fungsi power() harus dipanggil di dalam term() karena operator pangkat memiliki prioritas lebih tinggi dibandingkan operator perkalian dan pembagian.

Kalau power() tidak dipanggil terlebih dahulu, maka urutan perhitungan bisa salah. Contohnya pada ekspresi:

a ^ 2 + b * c

Bagian a ^ 2 harus diproses lebih dulu sebelum penjumlahan dilakukan.

4.2 Apa yang terjadi jika variabel z tidak ada di symbol_table?

Jika variabel z digunakan tetapi tidak ada di symbol_table, maka program akan menghasilkan error.

Contohnya:

source_code = "z + 2"
symbol_table = {'a': 5, 'b': 10, 'c': 2}

Karena z tidak dikenali, maka compiler akan menampilkan pesan bahwa variabel z tidak ditemukan. Ini termasuk bagian dari analisis semantik, karena compiler harus memastikan semua variabel yang digunakan sudah tersedia.

4.3 Mengapa instruksi a ^ 2 harus muncul sebelum instruksi + pada TAC?

Instruksi a ^ 2 harus muncul lebih dulu karena operator pangkat memiliki prioritas lebih tinggi daripada penjumlahan.

Pada TAC, hasil operasi disimpan dulu ke variabel sementara:

t1 = a ^ 2
t2 = b * c
t3 = t1 + t2

Artinya, hasil a ^ 2 disimpan ke t1, lalu hasil b * c disimpan ke t2, setelah itu baru dilakukan penjumlahan antara t1 dan t2.