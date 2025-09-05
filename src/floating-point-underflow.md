Try to locate the bug in the following program that extracts digits of a number and assigns it to a list

```python
digits=[]
i=0
while num!=0:
    num1=int(num%10)
    num=num/10
    digits=digits+[num1]
    i=i+1
```

Above gives no error however the loop runs for 326 iterations

C styled version for better bug catching,

```python
 digits=[None]*2
    i=0
    while num!=0:
        num1=int(num%10)
        num=num/10
        digits[i]=num1
        i=i+1
```

Above throws an "Index out of Range" error

> [!info]- Click to reveal answer
> Issue is we used '/ ' to divide , which returns a floating point value , hence on multiple divisions the floating points just keep on increasing but the value never becomes zero ( we need it to be zero as it is the base condition ) 
> we need to use '// ' floor division , as it returns an integer value so the value will make it's way  to being zero

**MY LEARNINGS::** 

* num1=int(num%10) 
-> this type of typecasting syntax is valid in python but not in C/C++

* digits=\[None\]\*2
-> in python creates a list with 2 none values and is invalid in C

* in this implementation the digits are entered in the reverse order so if we need to reconstruct the integer it will need a little tweaking
```python
digits=[]
i=0
while num!=0:
    num1=int(num%10)
    num=num//10
    digits=digits+[num1]
    i=i+1

# reconstructing the integer
num_again=0
for i in range (0,len[digits]) :
	num_again = digits[i] * math.pow(10,i)
```