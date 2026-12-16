- Code
- Find Numbers with Even Number of Digits

python
```
class Solution(object):
    def findNumbers(self, nums):
        
        count2=0
        for i in nums:
            count=0
            while i!=0:
                rev=i%10
                count+=1
                i//=10
            if count%2==0:
                count2+=1
        return count2
                
        """
        :type nums: List[int]
        :rtype: int
        """

```
java
```
class Solution {
    public int findNumbers(int[] nums) {
        int count2=0;
        for(int i=0;i<nums.length;i++){
            int count=0;
            int rev=0;
            while (nums[i]!=0){
                rev=nums[i]%10;
                count+=1;
                nums[i]/=10;
            }
            if (count%2==0)
                count2+=1;
            
        }
        return count2;
       
        
    }
}
```
