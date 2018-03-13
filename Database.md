## Login Database

username (primary key, varchar) | name (varchar)| password (varchar)
-------- | ---- | --------
ravinderj | Ravinder | 12345zxc
pranoyk | Pranoy | cxz54321
shubhamsc | Shubham | 67890qwe
rahulp | Rahul | 09876ewq


## Setup Database

index (primary key, numeric) | game-mode (char) | setup-name (varchar) | setup (varchar) | username (foreign key)
----- | ---- | ---- | ----- | --------
1 | full | sample-setup1 | {'2_2':'F','3_2':'3'} | ravinderj
2 | quick | sample-setup2 | {'1_1':'F','2_2':'2'} | pranoyk
3 | full | sample-setup3 | {'0_0':'F','0_3':'10'} | shubhamsc
4 | quick | sample-setup4 | {'9_8':'F','8_7':'S'} | rahulp
5 | full | sample-setup5 | {'9_6':'F','9_5':'9'} | rahulp
6 | quick | sample-setup6 | {'3_0':'F','3_1':'8'} | shubhamsc
7 | full | sample-setup7 | {'7_2':'F','7_5':'7'} | pranoyk
8 | quick | sample-setup8 | {'2_2':'F','2_1':'6'} | ravinderj
