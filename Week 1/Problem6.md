- Code
- Find Closest Person

python
```
class Solution(object):
    def findClosest(self, x, y, z):
        a=abs(z-x)
        b=abs(z-y)
        if a<b:
            return 1
        elif a>b:
            return 2
        else:
            return 0
        """
        :type x: int
        :type y: int
        :type z: int
        :rtype: int
        """

```
java
```
class Solution {
    public int findClosest(int x, int y,int z){
        int a=z-x;
        int b=z-y;
        if(Math.abs(a)<Math.abs(b))
            return 1;
        else if (Math.abs(a)>Math.abs(b))
            return 2;
        else
            return 0;
        
    }
}
```
