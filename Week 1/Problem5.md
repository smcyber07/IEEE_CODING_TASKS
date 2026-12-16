- code
- 344 Reverse String

java
```
class Solution {
    public void reverseString(char[] s) {
        char temp;
        for(int i=0,j=s.length-1;i<j;i++,j--){
            temp=s[i];
            s[i]=s[j];
            s[j]=temp;
        }

    }
}
```
python
1st approach
```
class Solution(object):
    def reverseString(self, s):
        for i in range(len(s) // 2):
            j = len(s) - 1 - i

            temp = s[i]
            s[i] = s[j]
            s[j] = temp
        

        """
        :type s: List[str]
        :rtype: None Do not return anything, modify s in-place instead.
        """
```
2nd approach
```
class Solution(object):
    def reverseString(self, s):
        s.reverse()
```
        
