# Range-3
s=input("Enter the string:")
n=len(s)
for i in range(0,n):
    for j in range(0,i):
        print(s[j],end='')
    print("")

OUTPUT:
Enter the string:abcde

a
ab
abc
abcd
