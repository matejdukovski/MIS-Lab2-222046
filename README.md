# МИС - Лабораториска вежба 2 (222046)

Flutter апликација за прикажување на рецепти со користење на [TheMealDB API](https://www.themealdb.com/api.php).

## Функционалности

- **Категории** - листа од картички со име, слика и краток опис, со пребарување
- **Јадења по категорија** - grid приказ со слика и име, со пребарување во избраната категорија
- **Детален рецепт** - слика, име, состојки, инструкции и YouTube линк (ако постои)
- **Рандом рецепт на денот** - копче во AppBar

## Структура

```
lib/
  models/    - Category, Meal, Recipe
  screens/   - почетен екран, јадења по категорија, детален рецепт
  services/  - ApiService (повици кон TheMealDB)
  widgets/   - картички, поле за пребарување и други заеднички елементи
```

## Стартување

```
flutter pub get
flutter run
```

## Screenshots

| Категории | Пребарување на категории | Јадења по категорија |
|---|---|---|
| ![Категории](screenshots/01_categories.png) | ![Пребарување на категории](screenshots/02_category_search.png) | ![Јадења](screenshots/03_meals.png) |

| Пребарување на јадења | Детален рецепт | Инструкции и YouTube | Рандом рецепт |
|---|---|---|---|
| ![Пребарување на јадења](screenshots/04_meal_search.png) | ![Рецепт](screenshots/05_recipe.png) | ![YouTube линк](screenshots/06_recipe_youtube.png) | ![Рандом рецепт](screenshots/07_random_recipe.png) |
