Welcome to the SU-Auth wiki!

* Registration
* Login (validation)
* Change Password (manual) / Reset Password (automatic)
* Profile

```php
$user = new UserSession;
$user->login(123);

if ($user->isLogged())
{
   $user = UserSession::id($user->getUserId());
  
   echo sprintf('User %s is logged', $user->getUsername());
}

# Get log in session ID
echo Session::id();
```