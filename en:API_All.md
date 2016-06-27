[[Category:API]]
[[ru:API_All]]
[[en:API_All]]


== Files ==

=== Inbox ===

https://api.vide.me/file/inbox/


<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
https://api.vide.me/file/inbox/
</pre>


=== Sent: ===

https://api.vide.me/file/sent/


<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
https://api.vide.me/file/sent/
</pre>


=== My files ===

https://api.vide.me/file/my/

<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
https://api.vide.me/file/my/
</pre>

=== Show my Spring ===

https://api.vide.me/file/myspring/

<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
https://api.vide.me/file/myspring/
</pre>

=== File information ===

https://api.vide.me/file/info/?file=26ecba3b117ed974

<pre>
curl -i https://api.vide.me/file/info/?file=26ecba3b117ed974
</pre>


== Spring ==

=== Show Spring ===

https://api.vide.me/file/spring/?spring=JulianoFerreira

<pre>
curl -i https://api.vide.me/file/spring/?spring=JulianoFerreira
</pre>

=== Show property Spring (Beta) ===

https://api.vide.me/file/spring/info/?spring=JulianoFerreira

<pre>
curl -i https://api.vide.me/file/spring/info/?spring=JulianoFerreira
</pre>

=== Show property List of Spring ===


https://api.vide.me/file/spring/info/?spring=JulianoFerreira&list=beach%20volleyball

<pre>
curl -i \
"https://api.vide.me/file/spring/info/\
?spring=JulianoFerreira\
&list=beach%20volleyball"
</pre>

=== Make a shared user file ===

https://api.vide.me/file/share/?file=26ecba3b117ed974&list=beach%20volleyball

<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
"https://api.vide.me/file/share/\
?file=26ecba3b117ed974\
&list=beach%20volleyball"

</pre>

=== Make a no shared user file ===

https://api.vide.me/file/noshare/?file=26ecba3b117ed974

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
https://api.vide.me/file/noshare/?file=26ecba3b117ed974
</pre>


== Deleting files ==

=== Delete own file ===

https://api.vide.me/file/delfile/?file=26eсba3b117ed974

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
https://api.vide.me/file/delfile/?file=26eсba3b117ed974
</pre>

=== Delete the file from your inbox ===

https://api.vide.me/file/delinbox/?file=26eсba3b117ed974

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
https://api.vide.me/file/delinbox/?file=26eсba3b117ed974
</pre>

=== Deleting your sent file ===

https://api.vide.me/file/delsent/?file=26eсba3b117ed974

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
https://api.vide.me/file/delsent/?file=26eсba3b117ed974
</pre>


== Resend a file ==

https://api.vide.me/file/resend/

=== Show public files ===

=== Show new public files ===

https://api.vide.me/file/shownew/

<pre>
curl -i https://api.vide.me/file/shownew/\
?limit=4\
&skip=2
</pre>

=== Show related public files ===

https://api.vide.me/file/shownext/

<pre>
curl -i https://api.vide.me/file/shownext/\
?limit=4\
&skip=2\
&file=26eсba3b117ed974\
&prevfile=71ebfb578df915d1
</pre>

=== Show popular public files ===

https://api.vide.me/file/showpop/

<pre>
curl -i https://api.vide.me/file/showpop/\
?limit=4\
&skip=2
</pre>


== User ==

=== Authorization: ===

=== User login (POST) ===

https://api.vide.me/user/login/

for the browsers:

<pre>
curl -i -X POST \
-d 'username=juliano.ferreira.auto@gmail.com' \
-d 'password=Pilsner333' \
https://api.vide.me/user/login/
</pre>

or for mobile applications:

<pre>
curl -i -X POST \
-H "X-Videme-App-Token: XUafJTkPikD5XN5HxciweVuSe12gDgk2tzMltOhr" \
-d 'username=juliano.ferreira.auto@gmail.com' \
-d 'password=Pilsner333' \
https://api.vide.me/user/login/
</pre>

=== Logout: ===

https://api.vide.me/user/exit/

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
https://api.vide.me/user/exit/
</pre>

=== Show user profile ===

https://api.vide.me/user/info/

<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
https://api.vide.me/user/info/
</pre>


== Change the user ==

=== Change the user information ===

https://api.vide.me/user/update/info/

<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
-d 'userdisplayname=Juliano Ferreira' \
-d 'userfirstname=Juliano' \
-d 'userlastname=Ferreira' \
-d 'userlink=httpss://plus.google.com/u/0/110524031438486323383/posts' \
-d 'usergender=male' \
-d 'useremail=juliano.ferreira.auto@gmail.com' \
-d 'usertimezone=' \
-d 'userlocale=es' \
-d 'userpicture=httpss://lh4.googleusercontent.com
/-ibvhVBb9XaQ/AAAAAAAAAAI/AAAAAAAAABM/tMnw2qGs1i8/
s250-c-k-no/photo.jpg' \
https://api.vide.me/user/update/info/
</pre>

=== Change user Password ===

https://api.vide.me/user/update/pas/

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
-d 'username=juliano.ferreira.auto@gmail.com' \
-d 'password=OldPassword' \
-d 'newusername=juliano.ferreira.auto@gmail.com' \
-d 'newpassword=NewPassord' \
-d 'spring=julianoferreira' \
https://api.vide.me/user/update/pas/
</pre>


== Lists ==

=== Show user lists ===

https://api.vide.me/list/

<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
https://api.vide.me/list/
</pre>

=== Add User list ===

https://api.vide.me/list/create/?list=tornado

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
https://api.vide.me/list/create/?list=tornado
</pre>

=== Rename user list ===

https://api.vide.me/list/update/?list=beach%20volleyball&newlist=beach%20sport

<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
"https://api.vide.me/list/update/\
?list=beach%20volleyball\
&newlist=beach%20sport"
</pre>

=== Delete user list ===

https://api.vide.me/list/remove/?list=tornado

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
https://api.vide.me/list/remove/?list=tornado
</pre>

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
-d 'list=tornado' \
https://api.vide.me/list/remove/
</pre>


== Contacts ==

=== Show user's contacts ===

https://api.vide.me/contact/

<pre>
curl -i \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
https://api.vide.me/contact/
</pre>

=== Add user contact ===

https://api.vide.me/contact/create/

<pre>
curl -i \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
"https://api.vide.me/contact/create/\
?email=test4@test.com"
</pre>

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
-d 'email=test@test.com' \
https://api.vide.me/contact/create/
</pre>

Result: new contact Id.

=== Edit user contact ===

https://api.vide.me/contact/update/

<pre>
curl -i \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
"https://api.vide.me/contact/update/\
?email=test3@test.com\
&newemail=test@test.com"
</pre>

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
-d 'email=test3@test.com' \
-d 'newemail=test@test.com' \
https://api.vide.me/contact/update/[[Category:API]]
[[ru:API_All]]
[[en:API_All]]


== Files ==

=== Inbox ===

https://api.vide.me/file/inbox/


<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
https://api.vide.me/file/inbox/
</pre>


=== Sent: ===

https://api.vide.me/file/sent/


<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
https://api.vide.me/file/sent/
</pre>


=== My files ===

https://api.vide.me/file/my/

<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
https://api.vide.me/file/my/
</pre>

=== Show my Spring ===

https://api.vide.me/file/myspring/

<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
https://api.vide.me/file/myspring/
</pre>

=== File information ===

https://api.vide.me/file/info/?file=26ecba3b117ed974

<pre>
curl -i https://api.vide.me/file/info/?file=26ecba3b117ed974
</pre>


== Spring ==

=== Show Spring ===

https://api.vide.me/file/spring/?spring=JulianoFerreira

<pre>
curl -i https://api.vide.me/file/spring/?spring=JulianoFerreira
</pre>

=== Show property Spring (Beta) ===

https://api.vide.me/file/spring/info/?spring=JulianoFerreira

<pre>
curl -i https://api.vide.me/file/spring/info/?spring=JulianoFerreira
</pre>

=== Show property List of Spring ===


https://api.vide.me/file/spring/info/?spring=JulianoFerreira&list=beach%20volleyball

<pre>
curl -i \
"https://api.vide.me/file/spring/info/\
?spring=JulianoFerreira\
&list=beach%20volleyball"
</pre>

=== Make a shared user file ===

https://api.vide.me/file/share/?file=26ecba3b117ed974&list=beach%20volleyball

<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
"https://api.vide.me/file/share/\
?file=26ecba3b117ed974\
&list=beach%20volleyball"

</pre>

=== Make a no shared user file ===

https://api.vide.me/file/noshare/?file=26ecba3b117ed974

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
https://api.vide.me/file/noshare/?file=26ecba3b117ed974
</pre>


== Deleting files ==

=== Delete own file ===

https://api.vide.me/file/delfile/?file=26eсba3b117ed974

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
https://api.vide.me/file/delfile/?file=26eсba3b117ed974
</pre>

=== Delete the file from your inbox ===

https://api.vide.me/file/delinbox/?file=26eсba3b117ed974

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
https://api.vide.me/file/delinbox/?file=26eсba3b117ed974
</pre>

=== Deleting your sent file ===

https://api.vide.me/file/delsent/?file=26eсba3b117ed974

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
https://api.vide.me/file/delsent/?file=26eсba3b117ed974
</pre>


== Resend a file ==

https://api.vide.me/file/resend/

=== Show public files ===

=== Show new public files ===

https://api.vide.me/file/shownew/

<pre>
curl -i https://api.vide.me/file/shownew/\
?limit=4\
&skip=2
</pre>

=== Show related public files ===

https://api.vide.me/file/shownext/

<pre>
curl -i https://api.vide.me/file/shownext/\
?limit=4\
&skip=2\
&file=26eсba3b117ed974\
&prevfile=71ebfb578df915d1
</pre>

=== Show popular public files ===

https://api.vide.me/file/showpop/

<pre>
curl -i https://api.vide.me/file/showpop/\
?limit=4\
&skip=2
</pre>


== User ==

=== Authorization: ===

=== User login (POST) ===

https://api.vide.me/user/login/

for the browsers:

<pre>
curl -i -X POST \
-d 'username=juliano.ferreira.auto@gmail.com' \
-d 'password=Pilsner333' \
https://api.vide.me/user/login/
</pre>

or for mobile applications:

<pre>
curl -i -X POST \
-H "X-Videme-App-Token: XUafJTkPikD5XN5HxciweVuSe12gDgk2tzMltOhr" \
-d 'username=juliano.ferreira.auto@gmail.com' \
-d 'password=Pilsner333' \
https://api.vide.me/user/login/
</pre>

=== Logout: ===

https://api.vide.me/user/exit/

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
https://api.vide.me/user/exit/
</pre>

=== Show user profile ===

https://api.vide.me/user/info/

<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
https://api.vide.me/user/info/
</pre>


== Change the user ==

=== Change the user information ===

https://api.vide.me/user/update/info/

<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
-d 'userdisplayname=Juliano Ferreira' \
-d 'userfirstname=Juliano' \
-d 'userlastname=Ferreira' \
-d 'userlink=httpss://plus.google.com/u/0/110524031438486323383/posts' \
-d 'usergender=male' \
-d 'useremail=juliano.ferreira.auto@gmail.com' \
-d 'usertimezone=' \
-d 'userlocale=es' \
-d 'userpicture=httpss://lh4.googleusercontent.com
/-ibvhVBb9XaQ/AAAAAAAAAAI/AAAAAAAAABM/tMnw2qGs1i8/
s250-c-k-no/photo.jpg' \
https://api.vide.me/user/update/info/
</pre>

=== Change user Password ===

https://api.vide.me/user/update/pas/

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
-d 'username=juliano.ferreira.auto@gmail.com' \
-d 'password=OldPassword' \
-d 'newusername=juliano.ferreira.auto@gmail.com' \
-d 'newpassword=NewPassord' \
-d 'spring=julianoferreira' \
https://api.vide.me/user/update/pas/
</pre>


== Lists ==

=== Show user lists ===

https://api.vide.me/list/

<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
https://api.vide.me/list/
</pre>

=== Add User list ===

https://api.vide.me/list/create/?list=tornado

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
https://api.vide.me/list/create/?list=tornado
</pre>

=== Rename user list ===

https://api.vide.me/list/update/?list=beach%20volleyball&newlist=beach%20sport

<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
"https://api.vide.me/list/update/\
?list=beach%20volleyball\
&newlist=beach%20sport"
</pre>

=== Delete user list ===

https://api.vide.me/list/remove/?list=tornado

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
https://api.vide.me/list/remove/?list=tornado
</pre>

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
-d 'list=tornado' \
https://api.vide.me/list/remove/
</pre>


== Contacts ==

=== Show user's contacts ===

https://api.vide.me/contact/

<pre>
curl -i \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
https://api.vide.me/contact/
</pre>
[[Category:API]]
[[ru:API_All]]
[[en:API_All]]


== Files ==

=== Inbox ===

https://api.vide.me/file/inbox/


<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
https://api.vide.me/file/inbox/
</pre>


=== Sent: ===

https://api.vide.me/file/sent/


<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
https://api.vide.me/file/sent/
</pre>


=== My files ===

https://api.vide.me/file/my/

<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
https://api.vide.me/file/my/
</pre>

=== Show my Spring ===

https://api.vide.me/file/myspring/

<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
https://api.vide.me/file/myspring/
</pre>

=== File information ===

https://api.vide.me/file/info/?file=26ecba3b117ed974

<pre>
curl -i https://api.vide.me/file/info/?file=26ecba3b117ed974
</pre>


== Spring ==

=== Show Spring ===

https://api.vide.me/file/spring/?spring=JulianoFerreira

<pre>
curl -i https://api.vide.me/file/spring/?spring=JulianoFerreira
</pre>

=== Show property Spring (Beta) ===

https://api.vide.me/file/spring/info/?spring=JulianoFerreira

<pre>
curl -i https://api.vide.me/file/spring/info/?spring=JulianoFerreira
</pre>

=== Show property List of Spring ===


https://api.vide.me/file/spring/info/?spring=JulianoFerreira&list=beach%20volleyball

<pre>
curl -i \
"https://api.vide.me/file/spring/info/\
?spring=JulianoFerreira\
&list=beach%20volleyball"
</pre>

=== Make a shared user file ===

https://api.vide.me/file/share/?file=26ecba3b117ed974&list=beach%20volleyball

<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
"https://api.vide.me/file/share/\
?file=26ecba3b117ed974\
&list=beach%20volleyball"

</pre>

=== Make a no shared user file ===

https://api.vide.me/file/noshare/?file=26ecba3b117ed974

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
https://api.vide.me/file/noshare/?file=26ecba3b117ed974
</pre>


== Deleting files ==

=== Delete own file ===

https://api.vide.me/file/delfile/?file=26eсba3b117ed974

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
https://api.vide.me/file/delfile/?file=26eсba3b117ed974
</pre>

=== Delete the file from your inbox ===

https://api.vide.me/file/delinbox/?file=26eсba3b117ed974

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
https://api.vide.me/file/delinbox/?file=26eсba3b117ed974
</pre>

=== Deleting your sent file ===

https://api.vide.me/file/delsent/?file=26eсba3b117ed974

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
https://api.vide.me/file/delsent/?file=26eсba3b117ed974
</pre>


== Resend a file ==

https://api.vide.me/file/resend/

=== Show public files ===

=== Show new public files ===

https://api.vide.me/file/shownew/

<pre>
curl -i https://api.vide.me/file/shownew/\
?limit=4\
&skip=2
</pre>

=== Show related public files ===

https://api.vide.me/file/shownext/

<pre>
curl -i https://api.vide.me/file/shownext/\
?limit=4\
&skip=2\
&file=26eсba3b117ed974\
&prevfile=71ebfb578df915d1
</pre>

=== Show popular public files ===

https://api.vide.me/file/showpop/

<pre>
curl -i https://api.vide.me/file/showpop/\
?limit=4\
&skip=2
</pre>


== User ==

=== Authorization: ===

=== User login (POST) ===

https://api.vide.me/user/login/

for the browsers:

<pre>
curl -i -X POST \
-d 'username=juliano.ferreira.auto@gmail.com' \
-d 'password=Pilsner333' \
https://api.vide.me/user/login/
</pre>

or for mobile applications:

<pre>
curl -i -X POST \
-H "X-Videme-App-Token: XUafJTkPikD5XN5HxciweVuSe12gDgk2tzMltOhr" \
-d 'username=juliano.ferreira.auto@gmail.com' \
-d 'password=Pilsner333' \
https://api.vide.me/user/login/
</pre>

=== Logout: ===

https://api.vide.me/user/exit/

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
https://api.vide.me/user/exit/
</pre>

=== Show user profile ===

https://api.vide.me/user/info/

<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
https://api.vide.me/user/info/
</pre>


== Change the user ==

=== Change the user information ===

https://api.vide.me/user/update/info/

<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
-d 'userdisplayname=Juliano Ferreira' \
-d 'userfirstname=Juliano' \
-d 'userlastname=Ferreira' \
-d 'userlink=httpss://plus.google.com/u/0/110524031438486323383/posts' \
-d 'usergender=male' \
-d 'useremail=juliano.ferreira.auto@gmail.com' \
-d 'usertimezone=' \
-d 'userlocale=es' \
-d 'userpicture=httpss://lh4.googleusercontent.com
/-ibvhVBb9XaQ/AAAAAAAAAAI/AAAAAAAAABM/tMnw2qGs1i8/
s250-c-k-no/photo.jpg' \
https://api.vide.me/user/update/info/
</pre>

=== Change user Password ===

https://api.vide.me/user/update/pas/

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
-d 'username=juliano.ferreira.auto@gmail.com' \
-d 'password=OldPassword' \
-d 'newusername=juliano.ferreira.auto@gmail.com' \
-d 'newpassword=NewPassord' \
-d 'spring=julianoferreira' \
https://api.vide.me/user/update/pas/
</pre>


== Lists ==

=== Show user lists ===

https://api.vide.me/list/

<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
https://api.vide.me/list/
</pre>

=== Add User list ===

https://api.vide.me/list/create/?list=tornado

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
https://api.vide.me/list/create/?list=tornado
</pre>

=== Rename user list ===

https://api.vide.me/list/update/?list=beach%20volleyball&newlist=beach%20sport

<pre>
curl -i -X POST \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
"https://api.vide.me/list/update/\
?list=beach%20volleyball\
&newlist=beach%20sport"
</pre>

=== Delete user list ===

https://api.vide.me/list/remove/?list=tornado

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
https://api.vide.me/list/remove/?list=tornado
</pre>

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
-d 'list=tornado' \
https://api.vide.me/list/remove/
</pre>


== Contacts ==

=== Show user's contacts ===

https://api.vide.me/contact/

<pre>
curl -i \
-b "vide_nad=d015f4c3e5565fea88e8a409183bcd41" \
https://api.vide.me/contact/
</pre>

=== Add user contact ===

https://api.vide.me/contact/create/

<pre>
curl -i \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
"https://api.vide.me/contact/create/\
?email=test4@test.com"
</pre>

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
-d 'email=test@test.com' \
https://api.vide.me/contact/create/
</pre>

Result: new contact Id.

=== Edit user contact ===

https://api.vide.me/contact/update/

<pre>
curl -i \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
"https://api.vide.me/contact/update/\
?email=test3@test.com\
&newemail=test@test.com"
</pre>

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
-d 'email=test3@test.com' \
-d 'newemail=test@test.com' \
https://api.vide.me/contact/update/
</pre>

Result: Runtime operation.

=== Remove user contact: ===

https://api.vide.me/contact/remove/

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
-d 'email=test@test.com' \
https://api.vide.me/contact/remove/
</pre>

<pre>
curl -i \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
"https://api.vide.me/contact/remove/\
?email=test3@test.com"
</pre>

Result: 200. 
=== Add user contact ===

https://api.vide.me/contact/create/

<pre>
curl -i \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
"https://api.vide.me/contact/create/\
?email=test4@test.com"
</pre>

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
-d 'email=test@test.com' \
https://api.vide.me/contact/create/
</pre>

Result: new contact Id.

=== Edit user contact ===

https://api.vide.me/contact/update/

<pre>
curl -i \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
"https://api.vide.me/contact/update/\
?email=test3@test.com\
&newemail=test@test.com"
</pre>

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
-d 'email=test3@test.com' \
-d 'newemail=test@test.com' \
https://api.vide.me/contact/update/
</pre>

Result: Runtime operation.

=== Remove user contact: ===

https://api.vide.me/contact/remove/

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
-d 'email=test@test.com' \
https://api.vide.me/contact/remove/
</pre>

<pre>
curl -i \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
"https://api.vide.me/contact/remove/\
?email=test3@test.com"
</pre>

Result: 200. 
</pre>

Result: Runtime operation.

=== Remove user contact: ===

https://api.vide.me/contact/remove/

<pre>
curl -i -X POST \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
-d 'email=test@test.com' \
https://api.vide.me/contact/remove/
</pre>

<pre>
curl -i \
-b "vide_nad=d015f4с3e5565fea88e8a409183bcd41" \
"https://api.vide.me/contact/remove/\
?email=test3@test.com"
</pre>

Result: 200. 