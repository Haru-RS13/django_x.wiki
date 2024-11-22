【インポート】<br>
from django.contrib.auth.mixins import LoginRequiredMixin<br>
【記載】<br>
例）class Home(LoginRequiredMixin, ListView):<br>
注意点：括弧内の最前列に記載すること、後ろに記載するとエラーになるため<br>
【役割】<br>
・ページへのアクセスをログインしたユーザに制限したい時にインポートする<br>
【どんな時に使用するのか】<br>
前提：ログインしたユーザのみ使用できる機能<br>
→CreateView など<br>
＜参考URLサイト＞<br>
https://itc.tokyo/django/loginrequiredmixin/<br>
※更新/削除でも利用できるものが動画の後半で解説されてる<br>
