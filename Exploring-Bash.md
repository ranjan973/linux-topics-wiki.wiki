Bash is a program which is a command line or shell interpreter in Linux. It is a short form of Bourne Again shell and very popular and comes as default in major linux distros.

**Brace Expansion**

[root@mycentosVM ~]# echo h{e,a,u}llo

hello hallo hullo

[root@mycentosVM ~]# echo h{e..z}llo

hello hfllo hgllo hhllo hillo hjllo hkllo hlllo hmllo hnllo hollo hpllo hqllo hrllo hsllo htllo hullo hvllo hwllo hxllo hyllo hzllo

[root@mycentosVM ~]# echo {0..100..2}

0 2 4 6 8 10 12 14 16 18 20 22 24 26 28 30 32 34 36 38 40 42 44 46 48 50 52 54 56 58 60 62 64 66 68 70 72 74 76 78 80 82 84 86 88 90 92 94 96 98 100

[root@mycentosVM ~]# touch myfiles{0..10..2}

[root@mycentosVM ~]# ls -ltrh

total 101M

-rw-r--r--. 1 root root    0 Aug 16 11:48 myfiles8
-rw-r--r--. 1 root root    0 Aug 16 11:48 myfiles6
-rw-r--r--. 1 root root    0 Aug 16 11:48 myfiles4
-rw-r--r--. 1 root root    0 Aug 16 11:48 myfiles2
-rw-r--r--. 1 root root    0 Aug 16 11:48 myfiles10

Cntrl + R - Reverse Search of previous commands.

history command to look over the history of commands we have run. We can recall a particular command from history by using "! + the number of command".

Ex: !945

  945  echo {0..100..2}

  946  touch myfiles{0..10..2}

  947  ls -ltrh

  948  rm myfiles{0..10..2}

  949  ls -ltrh

  950  history

  951  clear

  952  history
[root@mycentosVM ~]# !945

echo {0..100..2}

0 2 4 6 8 10 12 14 16 18 20 22 24 26 28 30 32 34 36 38 40 42 44 46 48 50 52 54 56 58 60 62 64 66 68 70 72 74 76 78 80 82 84 86 88 90 92 94 96 98 100

!! - It recalls the previous command. 

Ex: sudo !! will run the previous command with sudo priveleges.
