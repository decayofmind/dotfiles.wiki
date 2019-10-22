# Problems

## pip is unavailable for Python2 on Catalina (10.15)

### Problem

`pip` for system Python is needed for `pyenv-virtualenvwarapper` to install virtualenvwrapper package.

### Solution

```
sudo easy_install pip
sudo pip install virtualenvwrapper
```