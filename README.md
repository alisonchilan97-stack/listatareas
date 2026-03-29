# listatareas
# Aplicación GUI de Lista de Tareas (Versión Mejorada)
# Diseño más moderno + mejor organización del código

import tkinter as tk
from tkinter import messagebox

class TodoApp:
    def __init__(self, root):
        """
        Constructor de la aplicación.
        Aquí se inicializa la ventana principal, estilos, estructuras de datos
        y todos los componentes visuales (widgets).
        """
        self.root = root
        self.root.title("Lista de Tareas Pro")
        self.root.geometry("420x550")
        self.root.configure(bg="#f5f6fa")

        # ====== ESTILO ======
        # Colores usados en toda la app para mantener consistencia visual
        self.bg_color = "#f5f6fa"
        self.primary = "#4CAF50"
        self.danger = "#e74c3c"
        self.text_color = "#2c3e50"

        # Lista de tareas
        # Cada tarea es un diccionario con texto y estado (completada o no)
        self.tasks = []

        # ====== TÍTULO ======
        title = tk.Label(root, text="📝 Lista de Tareas", font=("Arial", 18, "bold"), bg=self.bg_color, fg=self.text_color)
        title.pack(pady=10)

        # ====== INPUT ======
        input_frame = tk.Frame(root, bg=self.bg_color)
        input_frame.pack(padx=15, pady=5, fill=tk.X)

        self.entry = tk.Entry(input_frame, font=("Arial", 13), bd=2, relief="groove")
        self.entry.pack(side=tk.LEFT, fill=tk.X, expand=True, padx=(0, 10))

        # Evento: al presionar Enter se añade la tarea
        self.entry.bind("<Return>", self.add_task_event)

        add_btn = tk.Button(input_frame, text="Añadir", bg=self.primary, fg="white", command=self.add_task)
        add_btn.pack(side=tk.RIGHT)

        # ====== LISTA ======
        self.listbox = tk.Listbox(root, font=("Arial", 12), bd=0, highlightthickness=0, selectbackground="#dfe6e9")
        self.listbox.pack(padx=15, pady=10, fill=tk.BOTH, expand=True)

        # Evento: doble clic para marcar tarea como completada
        self.listbox.bind("<Double-Button-1>", self.complete_task_event)

        # ====== BOTONES ======
        btn_frame = tk.Frame(root, bg=self.bg_color)
        btn_frame.pack(pady=10)

        complete_btn = tk.Button(btn_frame, text="✔ Completar", bg="#3498db", fg="white", width=12, command=self.complete_task)
        complete_btn.grid(row=0, column=0, padx=5)

        delete_btn = tk.Button(btn_frame, text="🗑 Eliminar", bg=self.danger, fg="white", width=12, command=self.delete_task)
        delete_btn.grid(row=0, column=1, padx=5)

        clear_btn = tk.Button(btn_frame, text="Limpiar ✔", bg="#95a5a6", fg="white", width=12, command=self.clear_completed)
        clear_btn.grid(row=0, column=2, padx=5)

        # ====== CONTADOR ======
        # Muestra cuántas tareas hay y cuántas están completadas
        self.status = tk.Label(root, text="0 tareas", bg=self.bg_color, fg=self.text_color)
        self.status.pack(pady=5)

    # ====== FUNCIONES ======

    def add_task_event(self, event):
        """
        Función que se ejecuta cuando el usuario presiona la tecla Enter.
        Solo llama a la función principal de añadir tarea.
        """
        self.add_task()

    def add_task(self):
        """
        Añade una nueva tarea a la lista.

        Pasos:
        1. Obtiene el texto del campo de entrada.
        2. Verifica que no esté vacío.
        3. Guarda la tarea en la lista interna.
        4. Limpia el campo de entrada.
        5. Actualiza la interfaz gráfica.
        """
        text = self.entry.get().strip()

        if not text:
            messagebox.showwarning("Aviso", "Escribe una tarea")
            return

        self.tasks.append({"text": text, "done": False})
        self.entry.delete(0, tk.END)
        self.update_ui()

    def complete_task_event(self, event):
        """
        Evento de doble clic sobre una tarea.
        Llama a la función que cambia su estado (completada / no completada).
        """
        self.complete_task()

    def complete_task(self):
        """
        Marca o desmarca una tarea como completada.

        Pasos:
        1. Obtiene el índice de la tarea seleccionada.
        2. Cambia su estado (True/False).
        3. Actualiza la interfaz.

        Si no hay selección, muestra un aviso.
        """
        try:
            index = self.listbox.curselection()[0]
            self.tasks[index]["done"] = not self.tasks[index]["done"]
            self.update_ui()
        except IndexError:
            messagebox.showwarning("Aviso", "Selecciona una tarea")

    def delete_task(self):
        """
        Elimina la tarea seleccionada.

        Pasos:
        1. Obtiene el índice seleccionado.
        2. Elimina la tarea de la lista.
        3. Actualiza la interfaz.

        Si no hay selección, muestra un aviso.
        """
        try:
            index = self.listbox.curselection()[0]
            del self.tasks[index]
            self.update_ui()
        except IndexError:
            messagebox.showwarning("Aviso", "Selecciona una tarea")

    def clear_completed(self):
        """
        Elimina todas las tareas que están marcadas como completadas.

        Utiliza una lista por comprensión para filtrar solo las tareas pendientes.
        """
        self.tasks = [t for t in self.tasks if not t["done"]]
        self.update_ui()

    def update_ui(self):
        """
        Actualiza toda la interfaz gráfica.

        Pasos:
        1. Limpia el Listbox.
        2. Inserta nuevamente todas las tareas.
           - Si están completadas, agrega un ✔ al inicio.
        3. Actualiza el contador de tareas.
        """
        self.listbox.delete(0, tk.END)

        for task in self.tasks:
            text = f"✔ {task['text']}" if task["done"] else task["text"]
            self.listbox.insert(tk.END, text)

        # Actualizar contador
        total = len(self.tasks)
        completed = sum(1 for t in self.tasks if t["done"])
        self.status.config(text=f"{total} tareas | {completed} completadas")


# ====== MAIN ======
if __name__ == "__main__":
    # Punto de entrada del programa
    # Se crea la ventana principal y se ejecuta la app
    root = tk.Tk()
    app = TodoApp(root)
    root.mainloop()
