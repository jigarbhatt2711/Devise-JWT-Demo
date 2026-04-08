Here is your **README.md in proper Markdown syntax** (ready to copy into a `README.md` file):

````markdown
# Devise JWT API Only Mode Authentication

This guide provides steps to implement authentication using Devise JWT in an API-only Rails application.

---

## 📺 Reference Videos

Follow these tutorials:

- https://www.youtube.com/watch?v=CaHMsTRqBDM  
- https://www.youtube.com/watch?v=68OgA3NdpO8  
- https://www.youtube.com/watch?v=1YR6-syZP-0  
- https://www.youtube.com/watch?v=syFvRJ-Cnis  

Follow these document:
https://dakotaleemartinez.com/tutorials/devise-jwt-api-only-mode-for-authentication/#further-reading-and-resources
---
````

## 🚀 Steps to Implement

### 1. Add Required Gems

Add to your `Gemfile`:

```ruby
gem 'devise'
gem 'devise-jwt'
````

Run:

```bash
bundle install
```

---

### 2. Install Devise

```bash
rails generate devise:install
```

---

### 3. Generate User Model

```bash
rails generate devise User
rails db:migrate
```

---

### 4. Configure JWT

Update `config/initializers/devise.rb`:

```ruby
config.jwt do |jwt|
  jwt.secret = Rails.application.credentials.devise_jwt_secret_key!
end
```

---

### 5. Update User Model

```ruby
class User < ApplicationRecord
  devise :database_authenticatable,
         :jwt_authenticatable,
         jwt_revocation_strategy: JwtDenylist
end
```

---

### 6. Create JWT Denylist

```bash
rails generate model JwtDenylist jti:string:index exp:datetime
rails db:migrate
```

Update model:

```ruby
class JwtDenylist < ApplicationRecord
  include Devise::JWT::RevocationStrategies::Denylist

  self.table_name = 'jwt_denylists'
end
```

---

### 7. Configure Routes

```ruby
devise_for :users,
  path: '',
  path_names: {
    sign_in: 'login',
    sign_out: 'logout'
  },
  controllers: {
    sessions: 'users/sessions'
  }
```

---

### 8. API Mode Setup

Ensure your application is API-only:

```ruby
# config/application.rb
config.api_only = true
```

Update controller:

```ruby
class ApplicationController < ActionController::API
end
```

---

### 9. Test Authentication

* Register a user
* Login → receive JWT token
* Use token in headers:

```bash
Authorization: Bearer <your_token>
```

---

## 📂 Project Folder

```
devise-jwt-api-only-mode-for-authentication/
```

---

## ✅ Outcome

* Stateless authentication using JWT
* Secure API endpoints
* Ready for frontend/mobile integration

---

```

If you want, I can also **add curl/Postman request examples or error handling section** to make it more interview/project ready.
```
