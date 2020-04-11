# Django のダウンロード
## python のダウンロード
このサイトを見ながら、GCP の instance に python をダウンロードした。  
https://www.python.jp/install/ubuntu/index.html

こちらでソースコード（python 3.7.7）のダウンロード。  
```
$ wget https://www.python.org/ftp/python/3.7.7/Python-3.7.7.tgz
```

## Pipのダウンロード
https://pip.pypa.io/en/stable/installing/  
代わりにこちらを利用。  
```
$python3 get-pip.py
```

## Django のダウンロード
https://docs.djangoproject.com/ja/3.0/topics/install/  

```
$ python3 -m pip install Django
```

インストール完了  
```
$ python3 -m django --version
3.0.5
```

# Django を使う
https://docs.djangoproject.com/ja/3.0/intro/tutorial01/  

これが動かない  
```
$ django-admin startproject mysite
```

しかし、きちんとインストールされているようだ。  
```
$ python3
Python 3.7.7 (default, Apr 11 2020, 08:41:59)
[GCC 7.5.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import django
>>> print(django.get_version())
3.0.5
```

一度sshを切って、再度入り直したら利用できた。。。  

## アプリの作成
```
$ django-admin startproject mysite
$ cd mysite
$ python3 manage.py runserver
Watching for file changes with StatReloader
Performing system checks...
System check identified no issues (0 silenced).
You have 17 unapplied migration(s). Your project may not work properly until you apply the migrations for app(s): admin, auth, contenttypes, sessions.
Run 'python manage.py migrate' to apply them.
April 11, 2020 - 09:22:36
Django version 3.0.5, using settings 'mysite.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CONTROL-C.
```
ブラウザでこうなった
```
Error: Could not connect to Cloud Shell on port 8000.
Ensure your server is listening on port 8000 and try again.
```

一旦、[このサイト](https://qiita.com/KENOSIN/items/566b23ccc84432c52d9c)を見ながら、ファイヤーウォールの設定をする。  

```
$ gsudo vi /etc/ssh/sshd_config
```

port 番号を 22 から変えたら、 cloud shell から接続できなくなって、Clientから gcloud を使った接続が必要になった。
