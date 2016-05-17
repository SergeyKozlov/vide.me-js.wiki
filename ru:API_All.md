[[Category:API]]
[[en:API_All]]


== Файлы ==

=== Входящие ===

http://api.vide.me/file/inbox/


<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
http://api.vide.me/file/inbox/
</pre>


=== Отправленные: ===

http://api.vide.me/file/sent/


<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
http://api.vide.me/file/sent/
</pre>


=== Мои файлы ===

http://api.vide.me/file/my/

<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
http://api.vide.me/file/my/
</pre>

=== Вывести МОЙ Спринг ===

http://api.vide.me/file/myspring/

<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
http://api.vide.me/file/myspring/
</pre>

=== Информация о файле ===

http://api.vide.me/file/info/?file=26ecba3b117ed974

<pre>
curl -i http://api.vide.me/file/info/?file=26ecba3b117ed974
</pre>


== Спринг ==

=== Показать Спринг ===

http://api.vide.me/file/spring/?spring=JulianoFerreira

<pre>
curl -i http://api.vide.me/file/spring/?spring=JulianoFerreira
</pre>

=== Показать свойство Спринга (Beta) ===

http://api.vide.me/file/spring/info/?spring=JulianoFerreira

<pre>
curl -i http://api.vide.me/file/spring/info/?spring=JulianoFerreira
</pre>

=== Показать свойство Листа Спринга ===


http://api.vide.me/file/spring/info/?spring=JulianoFerreira&list=beach%20volleyball

<pre>
curl -i \
"http://api.vide.me/file/spring/info/\
?spring=JulianoFerreira\
&list=beach%20volleyball"
</pre>

=== Сделать файл пользователя общим ===

http://api.vide.me/file/share/?file=26ecba3b117ed974&list=beach%20volleyball

<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
"http://api.vide.me/file/share/\
?file=26ecba3b117ed974\
&list=beach%20volleyball"

</pre>

=== Сделать файл пользователя НЕ общим ===

http://api.vide.me/file/noshare/?file=26ecba3b117ed974

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
http://api.vide.me/file/noshare/?file=26ecba3b117ed974
</pre>


== Удаление файлов ==

=== Удалить свой файл ===

http://api.vide.me/file/delfile/?file=26eсba3b117ed974

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
http://api.vide.me/file/delfile/?file=26eсba3b117ed974
</pre>

=== Удалить файл из входящих ===

http://api.vide.me/file/delinbox/?file=26eсba3b117ed974

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
http://api.vide.me/file/delinbox/?file=26eсba3b117ed974
</pre>

=== Удалить файл из отправленных ===

http://api.vide.me/file/delsent/?file=26eсba3b117ed974

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
http://api.vide.me/file/delsent/?file=26eсba3b117ed974
</pre>


== Переслать файл ==

http://api.vide.me/file/resend/

=== Показать общедоступные файлы ===

=== Показать новые общедоступные файлы ===

http://api.vide.me/file/shownew/

<pre>
curl -i http://api.vide.me/file/shownew/\
?limit=4\
&skip=2
</pre>

=== Показать похожие общедоступные файлы ===

http://api.vide.me/file/shownext/

<pre>
curl -i http://api.vide.me/file/shownext/\
?limit=4\
&skip=2\
&file=26eсba3b117ed974\
&prevfile=71ebfb578df915d1
</pre>

=== Показать популярные общедоступные файлы ===

http://api.vide.me/file/showpop/

<pre>
curl -i http://api.vide.me/file/showpop/\
?limit=4\
&skip=2
</pre>


== Пользователь ==

=== Авторизация: ===

=== Логин пользователя (POST) ===

http://api.vide.me/user/login/

для браузеров:

<pre>
curl -i -X POST \
-d 'username=juliano.ferreira.auto@gmail.com' \
-d 'password=Pilsner333' \
http://api.vide.me/user/login/
</pre>

или для мобильного приложения:

<pre>
curl -i -X POST \
-H "X-Videme-App-Token: XUafJTkPikD5XN5HxciweVuSe12gDgk2tzMltOhr" \
-d 'username=juliano.ferreira.auto@gmail.com' \
-d 'password=Pilsner333' \
http://api.vide.me/user/login/
</pre>

=== Выйти: ===

http://api.vide.me/user/exit/

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
http://api.vide.me/user/exit/
</pre>

=== Показать профиль пользователя ===

http://api.vide.me/user/info/

<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
http://api.vide.me/user/info/
</pre>


== Изменить пользователя ==

=== Изменить информацию о пользователе ===

http://api.vide.me/user/update/info/

<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
-d 'userdisplayname=Juliano Ferreira' \
-d 'userfirstname=Juliano' \
-d 'userlastname=Ferreira' \
-d 'userlink=https://plus.google.com/u/0/110524031438486323383/posts' \
-d 'usergender=male' \
-d 'useremail=juliano.ferreira.auto@gmail.com' \
-d 'usertimezone=' \
-d 'userlocale=es' \
-d 'userpicture=https://lh4.googleusercontent.com
/-ibvhVBb9XaQ/AAAAAAAAAAI/AAAAAAAAABM/tMnw2qGs1i8/
s250-c-k-no/photo.jpg' \
http://api.vide.me/user/update/info/
</pre>

=== Изменить пароль пользователя ===

http://api.vide.me/user/update/pas/

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
-d 'username=juliano.ferreira.auto@gmail.com' \
-d 'password=OldPassword' \
-d 'newusername=juliano.ferreira.auto@gmail.com' \
-d 'newpassword=NewPassord' \
-d 'spring=julianoferreira' \
http://api.vide.me/user/update/pas/
</pre>


== Листы ==

=== Показать Листы пользователя ===

http://api.vide.me/list/

<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
http://api.vide.me/list/
</pre>

=== Добавить Лист пользователя ===

http://api.vide.me/list/create/?list=tornado

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
http://api.vide.me/list/create/?list=tornado
</pre>

=== Переименовать Лист пользователя ===

http://api.vide.me/list/update/?list=beach%20volleyball&newlist=beach%20sport

<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
"http://api.vide.me/list/update/\
?list=beach%20volleyball\
&newlist=beach%20sport"
</pre>

=== Удалить Лист пользователя ===

http://api.vide.me/list/remove/?list=tornado

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
http://api.vide.me/list/remove/?list=tornado
</pre>

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
-d 'list=tornado' \
http://api.vide.me/list/remove/
</pre>


== Контакты ==

=== Показать контакты пользователя ===

http://api.vide.me/contact/

<pre>
curl -i \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
http://api.vide.me/contact/
</pre>

=== Добавить контакт пользователя ===

http://api.vide.me/contact/create/

<pre>
curl -i \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
"http://api.vide.me/contact/create/\
?email=test4@test.com"
</pre>

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
-d 'email=test@test.com' \
http://api.vide.me/contact/create/
</pre>

Результат: Id нового контакта.

=== Редактировать контакт пользователя ===

http://api.vide.me/contact/update/

<pre>
curl -i \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
"http://api.vide.me/contact/update/\
?email=test3@test.com\
&newemail=test@test.com"
</pre>

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
-d 'email=test3@test.com' \
-d 'newemail=test@test.com' \
http://api.vide.me/contact/update/
</pre>

Результат: время выполнения операции.

=== Удалить контакт пользователя: ===

http://api.vide.me/contact/remove/

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
-d 'email=test@test.com' \
http://api.vide.me/contact/remove/
</pre>

<pre>
curl -i \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
"http://api.vide.me/contact/remove/\
?email=test3@test.com"
</pre>

Результат: 200.