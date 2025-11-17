# Recupera-o
import sqlite3 as sql
import flet as ft

def main(page: ft.Page):
    page.title = "Sistema de Cadastro"
    page.vertical_alignment = "center"

    banco = sql.connect("cadastro.db")
    cursor = banco.cursor()
    #cursor.execute("CREATE TABLE IF NOT EXISTS cadastro ( id INTEGER PRIMARY KEY AUTOINCREMENT,nome TEXT, email TEXT,cpf INTEGER,telefone INTEGER)")

    banco.commit()
    banco.close()

    def click(e):
        nome69 = nome.value
        email69 = email.value
        cpf69 = cpf.value
        telefone69 = telefone.value

        banco = sql.connect("cadastro.db")
        cursor = banco.cursor()

        cursor.execute(
            "INSERT INTO cadastro (nome, email, cpf, telefone) VALUES (?, ?, ?, ?)",
            (nome69, email69, cpf69, telefone69))

        cursor.execute("SELECT * FROM cadastro WHERE id = 1")
        resultado = cursor.fetchone()
        print("Resultado do SELECT:", resultado)

        cursor.execute("UPDATE cadastro SET id = 2 WHERE id = 1")

        cursor.execute("DELETE FROM cadastro WHERE id = 3")

        banco.commit()
        banco.close()

        page.snack_bar = ft.SnackBar(ft.Text("Cadastro realizado!"), open=True)
        page.update()

        nome.value = ""
        email.value = ""
        cpf.value = ""
        telefone.value = ""
        page.update()

    nome = ft.TextField(label="Nome", width=250)
    email = ft.TextField(label="Email", width=250)
    cpf = ft.TextField(label="CPF", width=250)
    telefone = ft.TextField(label="Telefone", width=250)

    confirmar = ft.ElevatedButton(text="Cadastrar", width=250, bgcolor="pink", color="black", on_click=click)
    page.add(nome, email, cpf, telefone, confirmar)

ft.app(target=main)
