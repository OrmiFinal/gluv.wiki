# Backend (Django)

```bash
├── books 
│   ├── admin.py 
│   ├── apps.py
│   ├── crawlers
│   │   └── crawlers.py 
│   ├── models.py
│   ├── serializers.py 
│   ├── tests.py 
│   ├── urls.py 
│   └── views.py 
├── chatroom_messages 
│   ├── admin.py 
│   ├── apps.py 
│   ├── models.py 
│   ├── tests.py 
│   ├── urls.py 
│   └── views.py 
├── chatrooms
│   ├── admin.py
│   ├── apps.py
│   ├── consumers.py
│   ├── models.py
│   ├── routing.py
│   ├── serializers.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── comments
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── permissions.py
│   ├── serializers.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── gluv
│   ├── asgi.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── likes
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── serializers.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── notifications
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── serializers.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── posts
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── serializers.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── recruits
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── serializers.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── reports
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── serializers.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── schedules
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── serializers.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── teams
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── permissions.py
│   ├── serializers.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├──  users
│   ├── admin.py
│   ├── apps.py
│   ├── forms.py
│   ├── models.py
│   ├── permissions.py
│   ├── serializers.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── requirements.txt
└──  manage.py
```

# Frontend (React)
```
.
├── public
│   └── vite.svg
├── src
│   ├── API                    api 호출을 위한 스크립트
│   │   ├── api.js
│   │   ├── applyRecruit.js
│   │   ├── comment.js
│   │   ├── interceptor.js
│   │   ├── likes.js
│   │   ├── notification.js
│   │   ├── post.js
│   │   ├── recruits.js
│   │   ├── report.js
│   │   └── team.js
│   ├── assets
│   ├── components
│   │   ├── Chatting
│   │   ├── CommunityPage
│   │   ├── Error
│   │   ├── Login
│   │   ├── MainPage
│   │   ├── PostListPage
│   │   ├── Recruit
│   │   ├── TeamDetailPage
│   │   ├── TeamManagement
│   │   ├── TeamPage
│   │   ├── UsersPage
│   │   ├── react-hook-form-Filed
│   │   └── ui                  공통적이게 사용하는 UI
│   ├── context                 UseContent Hook
│   │   ├── AuthContextProvider.jsx
│   │   ├── BottomMenu.jsx
│   │   ├── ModelContextProvider.jsx
│   │   └── OpenModalProvider.jsx
│   ├── index.css
│   ├── main.jsx
│   ├── pages                  main, postlist 등과 같은 페이지
│   ├── App.css
│   └── App.jsx
├── utils
│   └── Validation.js
├── ...
...
```
