1. Выбранный подход

Проект использует Feature-Sliced Design (FSD)

Почему FSD

- Проект представляет собой SPA на React с несколькими независимыми сценариями:
  - просмотр залов,
  - бронирование,
  - отзывы,
  - личный кабинет,
  - авторизация / регистрация,
  - управление студиями.
- В классической layered-архитектуре (presentation / domain / data) логика разных сценариев быстро смешивается: один слой на всё приложение.
- FSD позволяет:
  - группировать код по фичам и сущностям, а не по техническим слоям;
  - ограничивать импорты между слоями;
  - масштабировать проект: добавление новой фичи не ломает остальное.

Основные принципы:

- Сверху вниз: `app → pages → widgets → features → entities → shared`.
- Фича — минимальная единица бизнес-функциональности** (например, `auth`, `booking`, `reviews`).
- Каждый слой решает только свою задачу и не знает деталей нижележащих слоёв.

---

 2. Структура проекта

```text
src/
  app/                # инициализация приложения
    App.js
    index.js
    providers/
      AuthContext.js
    router/
      routesConfig.js

  pages/              # экранные страницы
    PersonalAccountPage/
      ui/PersonalAccount.jsx
    BookingsPage/
      ui/BookingsPage.jsx
    CreateReviewPage/
      ui/CreateReviewPage.jsx
    StudiosPage/
      ui/StudiosPage.jsx

  widgets/            # крупные переиспользуемые блоки
    Header/
      ui/Header.jsx
      ui/Header.module.css
    AboutSection/
      ui/About.jsx
      ui/About.module.css
    RoomsSection/
      ui/RoomOne.jsx
      ui/RoomTwo.jsx
      ui/RoomSection.module.css

  features/           # бизнес-функции (feature-слой)
    auth/
      ui/Authorization.jsx
      ui/Registration.jsx
      model/useAuthForm.js
    booking/
      ui/BookingForm.jsx
      model/useBookingForm.js
    reviews/
      ui/FakeStoreReviews.jsx
      ui/AdminReviews.jsx
      model/useReviews.js
    studios/
      ui/StudiosControls.jsx
      model/useStudios.js

  entities/           # бизнес-сущности (domain-объекты)
    booking/
      model/booking.types.js
      model/bookingSelectors.js
    review/
      model/review.types.js
    studio/
      model/studio.types.js

  shared/             # переиспользуемый код, не привязанный к домену
    api/
      bookingsApi.js
      reviewsApi.js
      studiosApi.js
    ui/
      FormInput/
        FormInput.jsx
        FormInput.module.css
      Button/
        Button.jsx
    hooks/
      useBoolean.js
      usePagination.js
    types/
      common.types.js
    lib/
      formatDate.js
      formatPhone.js

  store/              # Redux store и слайсы
    store.js
    slices/
      cartSlice.js
      reviewsSlice.js