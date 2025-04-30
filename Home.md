# Wiki: Chess App

---

## 1. Архитектура приложения

### Компоненты
- **MainActivity**: Главная активность, управляющая фрагментами:
  - Переключение между `GameFragment`, `SettingsFragment`, `GameListFragment`.
  - Использует `FragmentManager` для транзакций фрагментов.
  ```kotlin
  supportFragmentManager.beginTransaction()
      .add(R.id.fragment_container, GameFragment())
      .addToBackStack(null)
      .commit()
  ```
- **GameFragment**: Основной игровой экран. Включает:
  - Отрисовку доски (`GridLayout`).
  - Логику ходов, подсветку, проверку условий завершения.
  - Взаимодействие с `ChessBoardManager` для управления состоянием фигур.
- **AppDatabase**: База данных Room для сохранения завершенных игр.
  - Сущность: `CompletedGame` (ID, история позиций, время окончания).
  - DAO: `CompletedGameDao` (вставка, получение списка игр).

### Взаимодействие компонентов
![Диаграмма](https://via.placeholder.com/600x300?text=Component+Interaction+Diagram)
1. Пользователь запускает игру → `MainActivity` создает `GameFragment`.
2. При завершении игры → `GameFragment` сохраняет данные в `AppDatabase`.
3. Запрос истории → `GameListFragment` загружает данные через `CompletedGameDao`.

---

## 2. Игровая механика

### Логика ходов
- Каждая фигура наследует абстрактный класс `Piece` и реализует метод `getMoves()`:
  ```kotlin
  // Пример для King.kt
  override fun getMoves(board: Array<Array<Piece?>>): Array<Array<Boolean>> {
      val moves = Array(8) { Array(8) { false } }
      // Проверка 8 направлений
      directions.forEach { (dr, dc) ->
          val newRow = row + dr
          val newCol = col + dc
          if (newRow in 0..7 && newCol in 0..7) {
              moves[newRow][newCol] = true
          }
      }
      return moves
  }
  ```

### Условия завершения игры
- **Мат/Пат**: Проверка наличия ходов для текущего игрока (`noMovesLeft()`).
- **Повтор позиций**: Анализ `positionHistory` в `GameFragment.checkGameStatus()`:
  ```kotlin
  if (positionHistory.groupBy { it }.any { it.value.size >= 3 }) {
      showGameOverDialog("Draw! Position repeated three times.")
  }
  ```
- **75 ходов без взятий**: Счетчик `noCaptureOrPawnMoveCount`.

---

## 3. Сохранение и загрузка игр

### Структура базы данных
- Таблица `completed_games`:
  - `id`: Автоинкрементный ключ.
  - `positionHistory`: Строка с последовательностью позиций (например, "k7/8/8..."). 
  - `endTime`: Время окончания игры в миллисекундах.

### Пример сохранения игры
```kotlin
// GameFragment.kt
private fun saveGameToDatabase() {
    val completedGame = CompletedGame(
        positionHistory = positionHistory.joinToString(","),
        endTime = System.currentTimeMillis()
    )
    lifecycleScope.launch {
        db.completedGameDao().insert(completedGame)
    }
}
```

### Загрузка списка игр
```kotlin
// GameListFragment.kt
private fun loadGames() {
    lifecycleScope.launch {
        val games = db.completedGameDao().getAllGames()
        gameAdapter.submitList(games)
    }
}
```

---

## 4. Темы оформления

### Реализация смены тем
- Настройки хранятся в `SharedPreferences`:
  ```kotlin
  // GameFragment.kt
  val sharedPreferences = requireContext().getSharedPreferences("ChessGamePrefs", Context.MODE_PRIVATE)
  selectedTheme = sharedPreferences.getString("theme", "classic") ?: "classic"
  ```
- Цвета задаются в ресурсах:
  ```xml
  <!-- res/values/colors.xml -->
  <color name="classic_primary">#FFCE9E</color>
  <color name="classic_secondary">#D18B47</color>
  ```

### Добавление новой темы
1. Добавить цвета в `colors.xml` (например, `modern_primary`, `modern_secondary`).
2. Обновить методы `getPrimaryColorRes()` и `getSecondaryColorRes()` в `GameFragment.kt`.

---

## 5. Возможные улучшения

### Приоритетные задачи
- **Сетевая игра**:
  - Реализация P2P через Bluetooth или WebSocket.
  - Синхронизация ходов в реальном времени.
- **ИИ-соперник**:
  - Алгоритм минимакс с альфа-бета отсечением.
  ```python
  # Псевдокод для минимакс
  def minimax(position, depth, alpha, beta, maximizing_player):
      if depth == 0 or game_over:
          return evaluate(position)
      # ...
  ```
- **Анимации**:
  - Плавное перемещение фигур с использованием `ObjectAnimator`.
- **Голосовые подсказки**:
  - Интеграция Text-to-Speech для озвучивания ходов.

### Дополнительные идеи
- Экспорт игр в PGN-формат.
- Рейтинговая система игроков.
- Интеграция с Firebase для облачного сохранения.

