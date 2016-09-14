1. Just like permutation sequence, use (n-1)%base

```java
public class Solution {
    public String convertToTitle(int n) {
        StringBuilder res = new StringBuilder();
        while (n!=0){
            int crt = n%26;
            if (crt == 0){
                res.append("Z");
            } else {
                char ch = (char) ('A' + crt-1);
                res.append(ch);
            }
            n = (n-1)/26;
        }
        return res.reverse().toString();
    }
}
```