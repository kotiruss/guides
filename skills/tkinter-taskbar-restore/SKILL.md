---
name: tkinter-taskbar-restore
description: Фикс бага Windows и Tkinter: окно не разворачивается и не появляется при клике на иконку в панели задач, если оно было свёрнуто (iconic) или скрыто (withdrawn), особенно при наличии модальных Toplevel. Содержит готовый миксин TaskbarFixMixin и минимальный пример подключения.
---

«Программное обеспечение предоставляется "как есть" (AS IS), без каких-либо гарантий».

## Проблема

На Windows встречается баг Tkinter: окно **не разворачивается и не появляется** при клике на его иконку в панели задач, если оно было:

- свёрнуто (`iconic`);
- скрыто (`withdrawn`).

Особенно неприятно это проявляется, когда в приложении есть модальные окна (`Toplevel`) — они могут перехватывать фокус, из-за чего главное окно так и остаётся невидимым.

## Идея решения

1. Подписываемся на событие `<FocusIn>` главного окна и всех модальных окон.
2. При получении фокуса — планируем восстановление через `after_idle`, чтобы не было гонки при множественных срабатываниях.
3. В обработчике восстановления проверяем состояние каждого окна (`state()`), и если оно `iconic` или `withdrawn` — вызываем `deiconify()`.
4. Поднимаем главное окно на передний план через `lift()` и `focus_force()`.

## Готовый миксин

```python
import tkinter as tk


class TaskbarFixMixin:
    """
    Фикс бага tkinter на Windows: окно не разворачивается/не появляется
    при клике на иконку в панели задач, если оно было скрыто или свёрнуто.

    Использование:
        class MyApp(TaskbarFixMixin, tk.Tk):  # Миксин ДО tk.Tk!
            def __init__(self):
                super().__init__()
                self.setup_taskbar_fix()
                # ... остальной код
    """

    def setup_taskbar_fix(self) -> None:
        """Вызвать один раз после создания корневого окна."""
        self._tb_modals: list[tk.Toplevel] = []
        self._tb_restore_scheduled = False
        # Привязываемся к активации главного окна
        self.bind("<FocusIn>", self._tb_on_activate, add="+")

    def register_modal(self, win: tk.Toplevel) -> None:
        """Регистрирует модальное окно, чтобы оно тоже восстанавливалось."""
        if win not in self._tb_modals:
            self._tb_modals.append(win)
            win.bind("<FocusIn>", self._tb_on_activate, add="+")
            win.bind(
                "<Destroy>",
                lambda _e, w=win: self._tb_release_modal(w),
                add="+",
            )

    def _tb_release_modal(self, win: tk.Toplevel) -> None:
        try:
            self._tb_modals.remove(win)
        except ValueError:
            pass

    def _tb_on_activate(self, _event=None) -> None:
        """Срабатывает при получении фокуса любым зарегистрированным окном."""
        if getattr(self, "_tb_restore_scheduled", False):
            return
        self._tb_restore_scheduled = True
        # after_idle гарантирует выполнение после завершения текущего события
        self.after_idle(self._tb_restore_windows)

    def _tb_restore_windows(self) -> None:
        """Восстанавливает все скрытые/свёрнутые окна и поднимает главное."""
        self._tb_restore_scheduled = False

        def is_hidden(w: tk.Misc) -> bool:
            try:
                return w.winfo_exists() and w.state() in ("iconic", "withdrawn")
            except tk.TclError:
                return False

        restored = False
        # Проверяем главное окно + все модальные
        for win in [self, *list(getattr(self, "_tb_modals", []))]:
            try:
                if is_hidden(win):
                    win.deiconify()
                    restored = True
            except tk.TclError:
                pass

        if restored:
            try:
                self.lift()
                self.focus_force()
            except tk.TclError:
                pass
```

## Минимальный пример подключения

```python
import tkinter as tk


class App(TaskbarFixMixin, tk.Tk):
    def __init__(self):
        super().__init__()
        self.setup_taskbar_fix()       # ← обязательно вызвать

        self.title("Тест фикса")
        self.geometry("400x300")

        # Если есть модальные окна — регистрируйте их:
        # dialog = tk.Toplevel(self)
        # self.register_modal(dialog)


if __name__ == "__main__":
    app = App()
    app.mainloop()
```

## Как использовать с модальными окнами

Если в приложении создаются диалоговые окна через `Toplevel` с `grab_set()` / `transient()`, их обязательно нужно регистрировать:

```python
def open_dialog(self):
    dialog = tk.Toplevel(self)
    dialog.title("Диалог")
    dialog.transient(self)
    dialog.grab_set()

    self.register_modal(dialog)  # ← важно!
```

Без этого при клике на иконку в панели задач восстановится только главное окно, а диалог так и останется невидимым (хотя формально будет "держать" фокус).

## Почему это работает

| Проблема | Решение в коде |
|---|---|
| Окно в состоянии `withdrawn` или `iconic`, клик по таскбару не вызывает `deiconify` | `<FocusIn>` срабатывает даже для скрытых окон при попытке активации |
| Несколько вызовов подряд создают гонку | Флаг `_tb_restore_scheduled` + `after_idle` схлопывают вызовы в один |
| Модальные `Toplevel` перехватывают фокус, главное окно остаётся скрытым | Все модальные окна регистрируются через `register_modal()` и проверяются в цикле |
| После восстановления окно остаётся за другими | `lift()` + `focus_force()` принудительно поднимают главное окно |

## Важные нюансы

- **Порядок наследования.** `TaskbarFixMixin` должен идти **до** `tk.Tk` в списке базовых классов (MRO), иначе `bind` может сработать некорректно:
  ```python
  class MyApp(TaskbarFixMixin, tk.Tk):  # правильно
      ...
  ```
- **Модальные окна.** Если создаёте `Toplevel` с `grab_set()` / `transient()` — обязательно вызывайте `self.register_modal(win)`, иначе диалог не будет восстанавливаться вместе с главным окном.
- **Безопасность.** Все операции обёрнуты в `try/except TclError` — если окно уничтожено между проверкой и действием, исключение просто проглатывается, приложение не падает.
- **Не влияет на нормальную работу.** Если окно уже видимо (`state() == "normal"`), `is_hidden()` вернёт `False`, и миксин ничего не делает — накладных расходов на обычную работу приложения нет.

## Чек-лист внедрения

1. Добавить `TaskbarFixMixin` в список базовых классов **перед** `tk.Tk` (или `tk.Toplevel`, если нужно для отдельного окна).
2. Вызвать `self.setup_taskbar_fix()` сразу после `super().__init__()`.
3. Для каждого модального окна вызывать `self.register_modal(win)` сразу после его создания.
4. Проверить сценарии: сворачивание через таскбар, закрытие в трей (`withdraw()`), открытие с активными модальными окнами.
