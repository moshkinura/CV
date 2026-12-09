# Current task

- Task: Дорожки печатной платы вокруг кибер-портрета
- Type: feature
- Constraints:
  - Только кибер-тема
- Acceptance criteria:
  - Эффект отменён по просьбе
- Affected files:
  - src/components/CyberPortrait.tsx
  - src/components/CyberPortraitTraces.tsx
  - src/app/styles/index.css
- Plan:
  1. Удалить SVG-трассы и стили
  2. Вернуть прежнюю разметку портрета
- Implementation status: откат выполнен
- Review findings: вариант с дорожками вокруг портрета не подошёл
- QA results: визуально не принималось, код возвращён
- Final outcome: дорожки убраны, кибер-портрет как до эксперимента
