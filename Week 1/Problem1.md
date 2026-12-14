# code
- 1281 - Subtract the Product and Sum of Digits of an Integer
- python
```python

class Solution(object):
    def subtractProductAndSum(self, n):
        sum_ = 0
        pdt = 1

        while n != 0:
            rem = n % 10
            sum_ = sum_ + rem
            pdt = pdt * rem
            n = n // 10

        rev = pdt - sum_
        return rev
 ```
- java
```java
class Solution {
    public int subtractProductAndSum(int n) {
       int sum=0,pdt=1;
       int rev,rem=0;
       while(n!=0){
        rem=n%10;
        sum=sum+rem;
        pdt=pdt*rem;
        n=n/10;
       }
       rev=pdt-sum;
       return rev
```
 
