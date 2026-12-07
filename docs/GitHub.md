# Git и GitHub

Команды создания репозитория и отправки файлов:

```bash
git init
git status
git add .
git commit -m "Add SRS, UML and prototype"
git branch -M main
git remote add origin https://github.com/terzivladislav-sys/personal-expenses.git
git push -u origin main
```

Для последующих изменений:

```bash
git status
git diff
git add .
git commit -m "Update project documentation"
git push
git log --oneline
```

Если удалённая ветка изменилась, получайте обновления командой `git pull --rebase origin main` и разрешайте возможные конфликты.

В данном репозитории материалы представлены в качестве документации учебного проекта.
