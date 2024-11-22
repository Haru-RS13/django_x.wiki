画面から遷移するボタンを配置する際は、そのタグ内にも差し込むID情報を入れる必要がある。<br>
`    <div>                                                              `<br>
`        <a href="{% url 'profiles:myprof' user.pk  %}">プロフィール</a> `<br>
`    </div>                                                             `<br>
下記エラーが表示される<br>
`Reverse for with no arguments not found. 1 pattern(s) tried`<br>
urls.pyで定義したパラメーターに正しく値が渡せていないときに発生するエラー<br>
〔解決策〕<br>
updateパスでは<int:user_id>と指定しているので、同様にuser_idを指定すればいい<br>
【例】<br>
下記のようにhtml上で表示させたいURLリンクを記載したい時に<br>
urls.pyでIDを指定しているけど、html上では指定されていない。<br>
この場合に上記エラー文が表示される。<br>
urls.py<br>
`urlpatterns = [                                                                     `<br>
`  path('<int:user_id>/my/update', views.ProfileUpdateView.as_view(), name="update"),`<br>
`      ]                                                                             `<br>
home.html<br>
`   <div>                                                          `<br>
`        <a href="{% url 'profiles:myprof' %}">プロフィール</a>     `<br>
`   </div>                                                         `<br>