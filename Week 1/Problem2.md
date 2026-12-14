- code
- 2520 - Count the Digits That Divide a Number

java

```
class Solution {
    public int countDigits(int num) {
      int rem=0;
      int num_=num;
      int count=0;

      while(num!=0){
        rem=num%10;
        if(num_%rem==0){
            count++;
        }
        num=num/10;
    
      }
      return count;
    }
}
```
python

```
class Solution(object):
    def countDigits(self, num):
      
        num_=num
        count=0

        while num!=0 :
            rem=num % 10
            if rem!=0 and num_%rem==0 :
                count+=1

            num=num//10
    
      
        return count
    
        """
        :type num: int
        :rtype: int
        """
```

