# plus-one-in-array
digits=list(map(int,input().split()))
n=len(digits)
for i in range(n-1,-1,-1):
     if(digits[i]<9):
         digits[i]+=1
         return digits
     else:
         digits[i]=0
print([1]+digits)
